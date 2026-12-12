# Context for your AI agent — paste this at the start of every session

You are helping me build **AutoValue**, a used-car marketplace, on **Catalyst by Zoho** (Slate for the React frontend, AppSail for a Node.js/Express API, Data Store, Stratus, Authentication, QuickML). The market is the **US** (USD, miles, model years 2012–2023). Official docs (use these as the source of truth; do **not** invent Catalyst APIs, CLI commands or SDK methods — if unsure, say so and check the docs): https://docs.catalyst.zoho.com/ — LLM-friendly index: https://docs.catalyst.zoho.com/llms.txt

## Rules for this project
- Node.js 22+, plain JavaScript, Express on the backend, React + Vite on the frontend. Keep it simple and readable — a workshop audience will read this code.
- Follow the API contract in `api-contract.yaml` exactly.
- Keep **machine-learning inference** (the price estimate) separate from **business rules** (the deal rating). The deal rating is a small pure function with unit tests, never an ML call.
- Never put secrets in code or in files that are committed. Secrets are environment variables set in the Catalyst console.

## Catalyst facts that are easy to get wrong (all verified on a real project)
**SDKs — use the current JavaScript SDK v1 packages only:** `@zcatalyst/auth`, `@zcatalyst/datastore`, `@zcatalyst/stratus`, `@zcatalyst/quickml`. Do **not** use `zcatalyst-sdk-node`, `catalyst.initialize(req)` or the old Web SDK v4 (`catalyst.auth...`), and **never hand-write** `.catalyst/slate-config.toml`: the Catalyst CLI generates and manages that file itself when you link a Slate app.

**Backend (AppSail, Express):**
- Listen on `process.env.X_ZOHO_CATALYST_LISTEN_PORT` (default 9000). Start command `node index.js`. Requests time out after **30 seconds**.
- The AppSail URL is **public**, and the platform adds admin-looking `x-zc-*` headers to **every** request, even anonymous ones. **Never read `x-zc-user-id` yourself to decide who is calling.**
- Authenticate with a **user-scope** init: `const app = await zcAuth.init(req, { scope: 'user' })` (it throws unless the Bearer token is valid), then `new UserManagement(app).getCurrentUser()`. Use `zcAuth.init(req, { scope: 'admin' })` for data operations only **after** you have checked the user. Admin scope works with no credentials at all.
- **Do not add CORS middleware.** Add the Slate site's domain (without `https://`) to the project's *authorized domains* and the platform adds CORS headers itself. Adding your own too produces duplicate `Access-Control-Allow-Origin` headers and browsers reject every response.
- Call QuickML with `new QuickML(app).runInference(endpointKey, record)` (admin scope; **no OAuth needed**). The record is an object of **strings**. The response is `{ "result": [number], "status": "success", ... }`.

**Data Store:**
- Every value comes back as a **string** (`"year":"2019"`) — convert numbers yourself.
- ZCQL rows come back nested by table name: `[{ "listings": { ... } }]`.
- **`LIKE` does not work** on these columns; use exact and range filters.
- `LIMIT offset, count` is **1-based**: `LIMIT 1, 24` is the first page.
- Values longer than a `varchar` column's max length are **silently truncated** — size columns for the real data.
- No decimal/JSON type: store prices as whole-dollar integers, lists as JSON in a `text` column.

**Photos (Stratus):** the browser resizes the image (max ~1600 px JPEG) and sends the **raw bytes** to `POST /api/photos` (`Content-Type: image/jpeg`, body = the file, Bearer token). The API checks the first bytes (JPEG/PNG/WebP), then `bucket.putObject(key, buffer, { contentType })` with keys like `photos/<userId>/<time>-<random>.jpg` (use `express.raw({ type: [...], limit: '4mb' })`). AppSail accepted bodies of at least 20 MB in testing. Public-bucket objects are served at `https://<bucket>-development.zohostratus.<dc>/<key>` and displayed with plain `<img>` tags — **no bucket CORS setting is needed** with this design.

**Frontend (Slate):**
- Hosted by Slate as static files; Slate injects `window.__catalyst`, so `import { zcAuth } from '@zcatalyst/auth'` works with `await zcAuth.init()` and no config.
- Sign in **and** sign up use Catalyst's hosted pages: `zcAuth.hostedSignIn('/index.html')`. The redirect must be a **relative path** like `/index.html` — an absolute URL or `/` returns HTTP 400. The hosted page has its own Sign Up link.
- `await zcAuth.isUserAuthenticated()` returns the user when signed in and **throws** (HTTP 401) when signed out — wrap in try/catch.
- Token for API calls: `const { access_token } = await zcAuth.generateAuthToken('functions')`, sent as `Authorization: Bearer <token>`; valid 1 hour.
- Use **hash routing** (`#/listings/123`); the static host has no SPA fallback.
- Localhost is not an authorized origin, so test against the deployed site (Slate builds in about 20 seconds).

**CLI:** `catalyst appsail:add --name <n> --stack node22 --source <dir> --build ./ --command "node index.js"`; `catalyst deploy --only appsail:<n>`; `catalyst slate:link --name <n> --framework react-vite --source <dir> --default` (the framework id is `react-vite`); `catalyst deploy --only slate:<n>`. `slate:link` stores an absolute path in `catalyst.json` — each person links their own.

## When something fails
Show me the exact error. Explain the likely cause **before** changing code. Prefer one small fix over a rewrite.
