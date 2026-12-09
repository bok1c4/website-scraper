# website-scraper

Go WebSocket service behind Insightify: headless Chrome screenshots a page as it scrolls and returns the image URLs.

`backend` · `Go` `chromedp` `WebSocket` · [bok1c4.com](https://bok1c4.com/#work)

## What it is

website-scraper is a Go backend (the Go module is named `Insightify-backend`) that takes a web page URL over a WebSocket, opens it in headless Chrome, scrolls down the page taking screenshots, uploads each screenshot to Firebase Storage, and sends the public image URLs back to the client. While it works it streams status and progress messages over the same WebSocket. Callers must present a JWT issued by Kinde. The repository also holds code that is not yet wired in: an OpenAI chat-completions client, OAuth login helpers, a Postgres user model and a function that extracts the page's visible HTML.

It is one of the three repositories of Insightify: the [Insightify](https://github.com/bok1c4/Insightify) web app opens this service's `/analysis/ws` WebSocket from the browser, and [Message-Queue](https://github.com/bok1c4/Message-Queue) runs scheduled jobs on the web app's PostgreSQL database.

## How it works

### Components

| Package | Role |
| --- | --- |
| `cmd/api` | Entry point. Builds the server with `server.NewServer()` and calls `ListenAndServe`. |
| `internal/server` | Reads `PORT`, opens the database, builds the chi router (`RegisterRoutes`), sets CORS and request logging. |
| `internal/validateToken` (package `tokenvalidation`) | `TokenAuthMiddleware`: reads a JWT from the `Authorization: Bearer` header or the `token` query parameter, and checks it against the Kinde JWKS (RS256, issuer must equal `KINDE_ENVIRONMENT_DOMAIN`). |
| `internal/analyze` | `AnalysisRoutes` mounts `GET /analysis/ws`. `WebSocketHandler` upgrades the connection and runs one scrape per incoming message. |
| `internal/analyze/scraper` | `Scraper`: drives Chrome through `chromedp`, measures the page, takes screenshots, uploads them. |
| `internal/utils` | `NewFirebaseClient`: builds a Firebase Storage client from base64-encoded service account JSON. |
| `internal/database` | Opens Postgres through GORM; `Health()` pings it. |
| `internal/analyze/openai` | `SendPromptToGPT`: posts a chat-completions request (text and image URL parts) to the OpenAI API. Not called anywhere. |
| `internal/auth`, `internal/middleware`, `internal/services`, `internal/database/models`, `internal/websockets` | Login with Google/GitHub through `goth`, an older audience-checking JWT middleware, a user upsert service, the `User` model, and a connection registry. None of these is reached from a route. |

### Routes

| Route | Auth | What it does |
| --- | --- | --- |
| `GET /` | none | Returns `{"message":"Hello World"}`. |
| `GET /health` | JWT | Pings Postgres and returns `{"message":"It's healthy"}`. |
| `GET /analysis/ws` | JWT | WebSocket. Each text message `{"url": "..."}` starts a scrape. |

### Flow of one scrape

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server (chi)
    participant A as tokenvalidation
    participant H as analyze.WebSocketHandler
    participant X as scraper.Scraper
    participant B as Headless Chrome (chromedp)
    participant F as Firebase Storage

    C->>S: GET /analysis/ws?token=JWT
    S->>A: TokenAuthMiddleware
    A->>A: fetch Kinde JWKS, verify RS256 + issuer
    A->>H: upgrade to WebSocket
    C->>H: {"url": "https://..."}
    H->>X: NewScraper (new Firebase client)
    X-->>C: status "Your request has been received"
    X->>B: start Chrome, navigate, wait for networkIdle, press Escape
    X-->>C: status "Navigation to the provided url completed"
    X->>B: End/PageDown, read window.scrollY (page height), back to top
    X-->>C: status "Content Capturing has started"
    loop every 750 px
        X->>B: set 1920x1080 viewport, screenshot, scroll 750 px
        X->>F: upload object, set public-read ACL
        X-->>C: progress (percent)
    end
    X-->>C: status "Analysis completed"
    X-->>C: images [public URLs]
    H-->>C: same URL list again, as a bare JSON array
```

Step by step, as the code does it:

1. **Navigate** (`navigateAndSetup` in `navigation_helpers.go`). A new Chrome process is started for every URL, headless, with a fixed desktop user agent, notifications off and new windows blocked. The whole scrape runs under a 300-second timeout. It enables page lifecycle events, navigates, waits for the `networkIdle` event, sleeps one second and presses Escape to close modal popups. Navigation is tried up to three times.
2. **Measure** (`determineHeight` in `helper_funcs.go`). It presses End and PageDown and reads `window.scrollY`, up to five tries, until the value is above zero. That value is the scroll height. It then presses Home and PageUp until `scrollY` is 0 (up to five retries).
3. **Capture** (`captureScreenshots` in `images_helpers.go`). In a loop it sets a 1920×1080 viewport, waits 500 ms, takes a screenshot, scrolls by 750 px and reads the new `scrollY`. Each screenshot is uploaded before the next one is taken. After each upload it sends a `progress` message with the percent done.
4. **Upload** (`uploadScreenshot`). The object name is `YYYY-MM-DD/screenshot-<index>-<uuid>.webp` in the bucket named by `FIREBASE_STORAGE_BUCKET`. The object gets a public-read ACL, and the returned URL is `https://storage.googleapis.com/<bucket>/<name>`.
5. **Reply**. The scraper sends an `images` message with all URLs, or an `error` message if there are none. The handler then also writes the URL list as a plain JSON array.

Every message from the scraper has the shape `{"type": "...", "content": ...}`, where `type` is `status`, `progress`, `images` or `error`.

### Data stores and external services

- **Firebase Storage** (a Google Cloud Storage bucket): the only store a scrape writes to.
- **Postgres** via GORM: connected at startup and pinged by `/health`. No route reads or writes tables, and there are no migrations in the repository.
- **Kinde**: issues the JWTs; its JWKS endpoint is fetched to verify them.
- **OpenAI**: client code only (`SendPromptToGPT`); nothing calls it.
- **Redis**: `Scraper` has a `RedisClient` field, but it is never set or used.

## Design decisions

- **WebSocket instead of a plain HTTP request.** A scrape can run for minutes (300 s timeout) and the HTTP server's `WriteTimeout` is 30 s. The WebSocket lets the server stream status and progress while it works. *Inferred:* the timeout gap and the need for live progress are why a WebSocket was chosen; the code does not say so.
- **Token in the query string as well as the header.** `TokenAuthMiddleware` accepts `?token=` when there is no `Authorization` header. *Inferred:* this is because browser WebSocket clients cannot set custom headers.
- **Kinde JWT, issuer checked, audience not checked.** The comment on `validateToken` says it verifies the token "without checking the audience". The older `internal/middleware` version also checked `MY_API_AUDIENCE`; the route uses the newer one.
- **A real browser, not an HTTP fetch.** `chromedp` renders JavaScript, so the screenshots show the page as a user sees it. Waiting for `networkIdle` and pressing Escape are attempts to get a settled page without cookie or signup modals (the commit history says the Escape press is for modal popups).
- **Keyboard scrolling with retries.** Height is found with End/PageDown and the reset uses Home/PageUp, each with retries and 1.5 s sleeps. *Inferred:* keyboard events were used because they also trigger lazy-loaded content and scroll handlers that a direct `scrollTo` might skip.
- **Overlapping tiles.** The step is 750 px and the viewport is 1080 px high, so tiles overlap by about 330 px. *Inferred:* the overlap keeps content at tile edges from being cut in half.
- **Return URLs, not image bytes.** Screenshots go to Firebase Storage with public-read ACLs, and only URLs travel over the WebSocket. This keeps messages small and lets the frontend (or a later model call) load images directly.
- **Postgres through GORM, migrations removed.** A commit removed auto-migrations; the `User` model and `UserService` remain for a login flow that is not wired in. *Inferred:* user accounts moved to Kinde, which left this code unused.
- **Caching removed.** One commit message mentions saved data in Redis and a later one says "Removed caching from here"; the unused `RedisClient` field on `Scraper` is what remains. *Inferred:* the removed cache was the Redis one.
- **Analysis by a vision model (planned).** The `openai` package can send image URLs to the chat-completions endpoint, the route is called `/analysis`, and `extractCode` collects visible HTML with a note about splitting it per screenshot. *Inferred:* the plan was to send screenshots and matching HTML to a model for analysis. None of this runs today.

## Running it

### Requirements

- Go (go.mod says 1.22.1; build, vet and tests also pass on 1.24).
- Chrome or Chromium installed where the server runs (`chromedp` starts it).
- A reachable Postgres database: the server exits at startup if it cannot connect.
- A Firebase project with a Storage bucket and a service account.
- A Kinde environment that issues the client's JWTs.

### Configuration

Values are read from the environment; a `.env` file in the working directory is loaded automatically (`godotenv/autoload`) and is ignored by git.

| Variable | Used by | Meaning |
| --- | --- | --- |
| `PORT` | `server` | Listen port. Must be a number. |
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PW`, `DB_NAME` | `database` | Postgres connection (`sslmode=disable`). |
| `KINDE_ENVIRONMENT_DOMAIN` | `tokenvalidation` | Token issuer, used as-is, so include `https://`. The JWKS is fetched from `<value>/.well-known/jwks`. |
| `FIREBASE_CREDENTIALS_BASE64` | `utils` | Service account JSON, base64-encoded. |
| `FIREBASE_STORAGE_BUCKET` | `scraper` | Bucket name for screenshots. |
| `OPENAI_API_KEY` | `openai` | Only needed if `SendPromptToGPT` is wired in. |

The code that is not wired in also reads `SESSION_SECRET`, `GOOGLE_KEY`, `GOOGLE_SECRET`, `GITHUB_KEY`, `GITHUB_SECRET` and `MY_API_AUDIENCE`.

### Make targets

From the `Makefile`:

```bash
make build        # go build -o main cmd/api/main.go
make run          # go run cmd/api/main.go
make test         # go test ./tests -v
make clean        # remove the main binary
make watch        # live reload with air (offers to install it if missing)
make docker-run   # docker compose up: starts Postgres
make docker-down  # docker compose down
```

`make all` is the same as `make build`.

Note: `docker-compose.yml` reads `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` and `DB_PORT`, while the Go code reads `DB_NAME`, `DB_USER`, `DB_PW` and `DB_PORT`. Set both sets (with the same values) in `.env` when using the compose file.

### Tests

There is one test, `tests/handler_test.go`, which checks that `GET /` returns `{"message":"Hello World"}`. It needs no database or credentials.

### Trying a scrape

Connect a WebSocket client to `ws://localhost:$PORT/analysis/ws?token=<Kinde JWT>` and send:

```json
{"url": "https://example.com"}
```

Allowed CORS origins are listed in `internal/server/routes.go`: a local frontend on port 3000 and two hosted origins.

## Scaling and next steps

These are proposals. None of them is implemented.

### Bottlenecks visible in the code

| Bottleneck | Where | Proposed step |
| --- | --- | --- |
| A new Chrome process per URL, started inside the request goroutine, with no limit on how many run at once. Memory and CPU grow with every open scrape. | `navigateAndSetup` | Keep one browser per instance and open a tab per job, behind a fixed-size worker pool or semaphore. Reject or queue jobs above the limit. |
| The scrape runs inside the WebSocket handler. If the socket drops or the instance restarts, the job is lost, and the work cannot be shared across instances. | `WebSocketHandler` | Put jobs on a queue (Redis is already a dependency) and run them in separate workers. Give each job an ID, store its status, and let the WebSocket only subscribe to updates. |
| The Kinde JWKS is downloaded on every authenticated request. | `validateToken` | Fetch the JWKS once at startup with `keyfunc`'s refresh options and reuse it. |
| A new Firebase app and Storage client per message, and a failure calls `log.Fatalf`, which stops the whole server. | `NewScraper`, `NewFirebaseClient` | Create the client once at startup and return errors instead of exiting. |
| Fixed sleeps (1 s after load, 1.5 s per scroll try, 500 ms per tile) and serial uploads make run time grow in step with page height. | `helper_funcs.go`, `images_helpers.go` | Take one full-page screenshot (`chromedp.FullScreenshot`) and cut tiles from it, or wait on page events instead of sleeps. Upload tiles concurrently. |
| One extra API call per object to set a public ACL. | `uploadScreenshot` | Use a bucket with uniform public read, or return signed URLs. |
| No cache: the same URL is rendered again on every request. | scrape path | Cache results by URL for a short window. |
| Uploaded screenshots are kept forever. | Firebase bucket | Add a bucket lifecycle rule that deletes old objects. |
| `/health` calls `log.Fatalf` when the ping fails, so one failed check ends every scrape in progress. | `database.Health` | Return HTTP 503 instead of exiting. |

### Known limits

- **Any URL is accepted**, including internal addresses, and the WebSocket upgrader accepts any origin (`CheckOrigin` returns true). Validate the URL (scheme, resolved host, no private ranges) and check origins before exposing this widely.
- **Screenshots are PNG but labelled WebP.** `chromedp.CaptureScreenshot` returns PNG bytes; the file is named `.webp` with content type `image/webp`.
- **Tile coverage at the bottom of the page is unreliable.** From reading the code (not checked by a run): the height is measured at the browser's default window size, because the 1920×1080 viewport is set only inside `scrollAndCapture`, after `determineHeight` runs. The loop then ends in one of two ways. If `scrollY` reaches the measured height, it exits before uploading the tile it just took, so that tile is lost. Otherwise it runs for a step count computed from the measured height, and once the taller viewport hits the bottom the remaining tiles can repeat the same view. Measuring and capturing at the same viewport, and uploading the tile before the exit check, would fix both.
- **A page that cannot scroll fails** with "Failed to determine page height", because a height of 0 is treated as an error.
- **Results are sent twice**: once as an `images` message and once as a bare JSON array.
- **Two CORS origins end in `/`.** Browsers send `Origin` without a trailing slash, so those entries likely never match.
- **An invalid `PORT`** makes `NewServer` return nil, and `main` then panics.
- **Test coverage is one handler.** The scraper, auth middleware and upload code have no tests.
- **Unused code** (auth, middleware, services, models, websockets, openai, `extractCode`, `RedisClient`) adds dependencies and configuration that the running service does not need. Either wire it in or remove it.
