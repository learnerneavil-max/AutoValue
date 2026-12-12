# AutoValue — build specification (for the AI agent)

You are building **AutoValue**, a US used-car marketplace, on **Catalyst by Zoho** for the person you are working with. Read `agent-context.md` first (Catalyst facts and traps) and follow `api-contract.yaml` exactly. This document says *what* to build and *in what order*. Everything here has been built and verified once on a real Catalyst project, so follow it closely; where it is silent, choose the simplest thing that works.

Tagline: **Buy smarter. Sell with confidence.** Market: US, USD, miles, model years 2012–2023.

## 1. Product
- **Sellers** sign up / sign in, enter a car, upload up to 5 photos, receive an **estimated value** from a model, set an asking price, see how it compares, publish, and manage listings (change price, unpublish/republish, mark sold, delete).
- **Buyers** (no account needed) browse, filter and sort listings and see each listing's asking price next to the estimate with a **deal rating**.
- **Two kinds of logic — keep them apart in code:**
  1. the **estimate** (a valuation *provider*; a mock today, an ML model later). It only returns a number and a range.
  2. the **deal rating** — a tiny pure function with unit tests that compares asking price with the estimate. It is arithmetic, never ML.

## 2. Repository layout (create in the current folder; `assets/` stays as given)
```
api/        Express API for Catalyst AppSail     (api/index.js, api/src/..., api/data/, api/test/)
web/        React + Vite site for Catalyst Slate (web/src/...)
```
Copy `assets/catalog.json` and `assets/seed.json` to `api/data/`. Plain JavaScript, Node 22, no TypeScript. Dependencies — api: `express`, `@zcatalyst/auth`, `@zcatalyst/datastore`, `@zcatalyst/stratus`, `@zcatalyst/quickml`; web: `react`, `react-dom`, `react-router-dom`, `@zcatalyst/auth`, `vite`, `@vitejs/plugin-react`. Nothing else.

## 3. Data files you are given
**`catalog.json`** — what the model knows about. Structure:
```
{ "fields": ["drivetrain","fuelType","transmission","engine","entertainment","safety","seating"],
  "pools":  { "<field>": [ "raw string", ... ] },                       // unique strings, referenced by index
  "brands": { "<RawBrand>": { "label": "Pretty Name",
                              "models": { "<Model>": { "years": [2012,...],
                                                       "d": [ index per field, in `fields` order ],
                                                       "p": { "<year>": [medianPrice, medianMileage] } } } } } }
```
Raw brand keys are things like `Bmw`, `Gmc`, `Land_Rover`, `Mercedes_Benz`; show `label` to people, use the raw key everywhere in code and data. **Never trim or "clean" the pooled strings** — the model was trained on text with padding spaces (e.g. `"  Leather Seats  "`).
**`seed.json`** — 200 real listings: `{ brand, model, year, mileage, drivetrain, fuelType, transmission, engine, askingPrice, accidentHistory, oneOwner, personalUseOnly, exteriorColor, interiorColor }`.

## 4. Data model — Catalyst Data Store table `listings` (scope Global)
| Column | Type | Max length | Required |
|---|---|---|---|
| seller_user_id | varchar | 50 | yes |
| seller_name | varchar | 100 | |
| status | varchar | 20 | yes (default `active`; `active`/`unpublished`/`sold`) |
| brand | varchar | 50 | yes |
| model | varchar | 150 | yes |
| year, mileage | int | | yes |
| drivetrain | varchar | 20 | |
| fuel_type | varchar | 30 | |
| transmission, engine | varchar | 100 | |
| accident_history, one_owner, personal_use_only | varchar | 20 | |
| exterior_color, interior_color | varchar | 80 | |
| description | text | | |
| asking_price | int | | yes |
| predicted_price, range_low, range_high | int | | |
| valuation_provider | varchar | 20 | |
| valuation_model_version | varchar | 50 | |
| photo_keys | text | | (JSON array of Stratus keys) |

Size rules: Data Store **silently truncates** longer values, so these sizes matter (longest real transmission is 34 characters). Every value comes back as a **string** — convert numbers in a repository module. ZCQL rows come back nested: `[{ "listings": {...} }]`. `LIMIT offset, count` is **1-based** (`LIMIT 1, 24` is the first page). **No `LIKE`.** Timestamps (`CREATEDTIME`) are in the project's time zone (`YYYY-MM-DD HH:MM:SS:mmm`).

## 5. API (follow `api-contract.yaml`)
Routes: `GET /api/health`, `/api/config`, `/api/me`, `/api/catalog/brands`, `/api/catalog/models`; `POST /api/valuations`; `GET|POST /api/listings`, `GET|PATCH|DELETE /api/listings/:id`, `GET /api/me/listings`; `POST /api/photos`; plus an instructor-only `POST /api/admin/seed`.

Rules that must hold:
- **Errors** always `{ "error": { "code", "message" } }` (400/401/403/404/413/422/502). Unknown routes → 404 in that shape. Async handlers must forward `next` to the error middleware. If env `DEBUG_ERRORS=true`, 500 responses also include `error.detail` (never in production).
- **Auth.** The AppSail URL is public and the platform injects admin-looking `x-zc-*` headers on every request — never trust them. Protected routes use a **user-scope** init (`zcAuth.init(req, {scope:'user'})` + `UserManagement.getCurrentUser()`); any failure → 401. Use admin scope only for data/storage operations **after** that check. `sellerName` = first name + last initial (never expose email).
- **Ownership.** Only the owner may `PATCH`/`DELETE` their listing (403 `forbidden` otherwise). Listings that are not `active` are returned only to their owner; everyone else gets 404.
- **Validation.** brand/model/year must exist in the catalog (also makes them safe in queries); year 2012–2023; mileage 0–400000; asking price 500–2,000,000; enums for history fields (`none|reported|unknown`, `yes|no|unknown`); description ≤ 2000; ≤ 5 photos; every photo key must start with `photos/<currentUserId>/`. Browse filters are whitelisted the same way (invalid brand → 422).
- **Listings.** On create the **server** computes the estimate (never trusts the client); if valuation fails, the listing is still created without an estimate. Specs (drivetrain, fuel type, transmission, engine) come from the catalog's typical values for that model. Store `predicted_price`, `range_low`, `range_high`, `valuation_provider`. The **deal rating is computed on every read** from estimate + asking price (not stored).
- **Browse** (`GET /api/listings`): filters brand, model, yearMin/Max, priceMin/Max, maxMileage, `deal` (comma list), sort `newest|priceAsc|priceDesc|dealBest|mileageAsc`, `limit` (default 24, max 60) and `offset`, response `{ items, total }`. Use ZCQL for filters/sort/count; for `deal` filtering or `dealBest` sorting, load the matches and finish in JavaScript. Paging must never repeat or skip rows (check by paging through everything under every sort).
- **Time**: return `createdAt` as ISO 8601 with the project's offset.

## 6. Deal rating (pure function, unit-tested)
`diffPercent = (estimate − asking) / estimate × 100`, **rounded to one decimal**; classify using the rounded value (positive = asking *below* the estimate). First matching band wins:

| diffPercent ≥ | label | title |
|---|---|---|
| 20 | `great` | Great deal |
| 10 | `good` | Good deal |
| −10 | `fair` | Fair price |
| −20 | `above` | Above market |
| (anything lower) | `over` | Overpriced |

Tests must cover estimate 20000 with asking 16000→great, 16100→good, 18000→good, 18100→fair, 20000→fair, 22000→fair, 22100→above, 24000→above, 24100→over, and "no rating" when either number is missing/zero. `/api/config` returns these bands so the UI shows the same ones.

**Who sees the badge.** The deal badge and wording are buyer language, so show them only to buyers: Browse cards, and the Detail page when the viewer is *not* the owner. For sellers (Sell step 3 live preview, My listings, and the Detail page of your own listing) do not show the badge; show a plain seller sentence from the same band instead: great → "Priced well below market. Likely to sell fast, but you may be leaving money on the table."; good → "Priced below market. Should sell quickly."; fair → "Priced in line with market."; above → "Priced above market. May take longer to sell."; over → "Priced well above market. Expect few enquiries unless you lower it." Same rules and same bands, only the wording changes.

## 7. Valuation providers
Interface: `estimate(app, vehicle, input) → { predictedPrice, rangeLow, rangeHigh, currency, provider, specs }`. Range = estimate × 0.85 … × 1.15 (a constant — the model's typical error is large, so always present the value as an *estimate with a range*, never a verdict). A `VALUATION_PROVIDER` environment variable (`mock` default, `quickml`) picks the provider.
**Mock provider (this phase):** `medianPrice` of that model-year from the catalog × a mileage factor `clamp(1 − 0.45·(miles − medianMileage)/(medianMileage + 30000), 0.6, 1.25)`, × 0.92 if accident reported, × 1.02 if none, × 1.02 if one owner. Deterministic. A later prompt adds the real ML provider — design the module boundary so that is one new file plus one line.
`POST /api/valuations` (signed-in) returns the estimate, the range and the specs used; it never returns a deal rating.

## 8. Photos
The browser downsizes each image (long side ≤ 1600 px, JPEG ~0.85) and sends the **raw bytes** to `POST /api/photos` with `Content-Type: image/jpeg` and the Bearer token. The API (`express.raw`, limit 4 MB) verifies the first bytes are really JPEG, PNG or WebP, stores it with `bucket.putObject(key, buffer, { contentType })` using key `photos/<userId>/<timestamp>-<random>.<ext>`, and returns `{ key, publicUrl }` (`publicUrl = PHOTO_BASE_URL + "/" + key`). Bucket objects are public and shown with plain `<img>`; the bucket needs **no CORS entry** in this design. Deleting a listing also deletes its photo objects (best effort).

## 9. Frontend (`web/`)
React + Vite, hash routing (`HashRouter`), plain CSS with colour tokens on `:root`, light theme only (no dark mode), responsive to 360 px, accessible (labels, focus rings, `aria-live` for async status), no external images. Small readable files: `src/api.js` (fetch wrapper; attaches the Bearer token to protected calls; one function per endpoint), `src/auth.js`, `src/context.jsx`, `src/lib/deal.js`, pages, components.
- **Auth (`auth.js`):** `zcAuth.init()` once. Sign in **and** sign up: `zcAuth.hostedSignIn('/index.html')` (relative path!). Signed-in check: `zcAuth.isUserAuthenticated()` inside try/catch (it throws when signed out). Token: `zcAuth.generateAuthToken('functions')`, cached ~55 minutes, sent as `Authorization: Bearer`. Sign out: `zcAuth.signOut('/index.html')`.
- **Stale sessions:** a stale Catalyst session can make the SDK fail with "Failed to parse response data". On load, prove a "signed-in" user by fetching a token; any token failure = signed out. Show a banner **"Your sign-in session looks out of date — Reset session"** when Catalyst says signed-in but the token fails, and keep a footer link "Trouble signing in? Reset session" (calls `signOut`). Treat any 401 from the API as session expired.
- **Pages:** (1) **Browse** `#/` — hero, filter bar (brand → model, year range, price range, max mileage, deal chips using the titles from `/api/config`, sort), card grid (photo, or a placeholder tile: a simple white car silhouette drawn as inline SVG, with a darker window and two dark wheels, on a diagonal gradient chosen from the brand name, plus the brand name in small capitals at the bottom left. Vary the silhouette by body style — sedan, SUV (tall, boxy), pickup (cab plus open bed), van (tall, long roof), coupe (low, sleek), hatchback (short, steep rear) — guessed from keywords in the model name (e.g. F-150, Silverado, Tacoma → pickup; Civic, Camry → sedan; Mustang, Corvette, Z4 → coupe; Golf, Fit → hatchback), defaulting to sedan since the data has no body type; gradients: `#5b0fa0→#2e054e`, `#7a3bd1→#3d0a73`, `#0f7b8a→#0a3f52`, `#c2306b→#5e0f3a`, `#3b4fd1→#1b2470`, `#8a4b12→#3d1f05`; seeded listings have no photos on purpose, title, mileage, price, deal badge and "Est. $X"), "Load more", empty/loading/error states, filters kept in the URL. (2) **Detail** `#/listings/:id` — gallery, price, seller, a **Price check** panel: estimate + range + a bar marking the asking price, the deal badge with a plain sentence ("Asking 11.8% below the estimate"), the line *"Estimate: machine-learning model · Deal rating: simple rules comparing asking price to the estimate"* and the disclaimer *"Estimate from a machine-learning model trained on 2012–2023 US listings. It is guidance, not an appraisal."*; spec table; description; owner controls if it is yours (edit price, mark sold, unpublish/republish, delete with confirm). (3) **Sell** `#/sell` (signed-in only) — 3 steps: **Details** (brand → year → model from `/api/catalog/models`, mileage, accident history, one owner, personal use, optional colours; after the model is chosen show the read-only "Specs we filled in (typical for this model)"), **Photos** (≤ 5, thumbnails, upload on Continue, retry-safe, accept images by type *or* extension and report skipped files), **Price** ("Get estimate" → estimate + range, then asking price with a **live price comparison** (seller wording, no badge) using the same rules as the server, description, "Publish listing"; if valuation fails still allow publishing). (4) **My listings** `#/mine` — status, price, estimate, badge and the same actions.
- **Look and feel** (a clean marketplace style; use these values as CSS tokens): page background `#f6f6f6`, white cards and panels with radius 14–16 px and a soft purple-tinted shadow, no heavy borders. Text and headings `#2e054e`, muted text `#6b5a7e`, borders `#e3dcee`, light panels `#f3eefa`. **Header and footer:** background `#2e054e`, white logo text (a small `#ed264f` rounded square with a white "A" beside "AutoValue"), nav links `#e9dcf7` with the active link white and underlined in `#ed264f`. **Primary buttons:** background `#ed264f`, white bold text, radius 12 px (hover `#d61d44`). **Selected chips, wizard step and links:** `#5b0fa0`. Focus ring `#ed264f`. Font: install `@fontsource/jost` and import weights 400, 500 and 700 in `main.jsx`; `font-family: 'Jost', system-ui, sans-serif`.
- Deal badge colours (radius 8 px, always with the text label): great `#0f7b4b` with white text, good `#d5f3e3` with `#0b5a37` text, fair `#ece6f5` with `#2e054e` text, above `#ffe9c7` with `#7a4a00` text, over `#ed264f` with white text. Money via `Intl.NumberFormat('en-US', { style:'currency', currency:'USD', maximumFractionDigits:0 })`; mileage with separators + " mi".
- `VITE_API_BASE` (no trailing slash) is the API URL; set it in `web/.env.production` **after** the API is deployed.

## 10. Order of work
1. **Check the environment** (details in the prompt): Node ≥ 22, `catalyst` logged in, find the project/org ids.
2. **Create Catalyst resources** (prefer the Catalyst MCP tools; if one fails or is unavailable, tell the user exactly what to click):
   - Data Store table `listings` + columns (§4). With the MCP, `Create_Column` needs `column_name`, `data_type`, `max_length`. A call may report `mcp-remote: terminated` **and still succeed** — list the columns before retrying.
   - Authentication: enable **hosted** authentication and turn **public signup** on.
   - Stratus: a **public** bucket with a globally unique name, e.g. `autovalue-<5 random letters>`; note its URL (`https://<bucket>-development.zohostratus.<dc>`).
3. **Write the API** (`api/`) with unit tests (`node --test`): deal rating, catalog lookups, validation (including photo key and injection cases), photo magic-byte detection, the async handler wrapper forwarding `next`, and a test that every catalog/seed string fits its column's max length.
4. **Link and deploy the API:** `catalyst init --project <PROJECT_ID> --org <ORG_ID>` (if it shows a feature picker, skip it) → `catalyst appsail:add --name autovalue-api --stack node22 --source <absolute path of api> --build ./ --command "node index.js"` → set the non-secret env vars in `api/app-config.json` → `catalyst deploy --only appsail:autovalue-api`. Note the printed AppSail URL. Environment variables: `PHOTO_BUCKET`, `PHOTO_BASE_URL`, `VALUATION_PROVIDER=mock`, `SEED_SECRET=<random string you generate>`, `DEBUG_ERRORS=true`. (`api/app-config.json` holds the seed secret: add it to `.gitignore` if the project is ever pushed.)
5. **Write the website** (`web/`), set `web/.env.production`, build it, then `catalyst slate:link --name autovalue-web --framework react-vite --source <absolute path of web> --default` and `catalyst deploy --only slate:autovalue-web` (the framework id is `react-vite`). The build takes ~20 s; get the site's address with the MCP (Slate app → deployment → `domain`, looks like `autovalue-web-xxxx.onslate.<dc>`) or from the console.
6. **Authorize the site:** add its domain **without `https://`** to the project's *authorized domains* (MCP `Create_CORS_Domain`). Do **not** add CORS middleware to the API.
7. **Seed the marketplace** with `POST /api/admin/seed?reset=1&offset=0&limit=40` (header `x-seed-secret`), repeating with the returned `next` offset until it is `null` (batches of ≤ 40 keep each request under AppSail's 30 s limit). The endpoint creates listings for the demo seller `"seed"` / `"AutoValue demo"` from `seed.json`, valued by the current provider.
8. **Verify** everything in §11, fix what fails, then report.

## 11. Definition of done (check each one yourself where you can)
- `npm test` passes in `api/`.
- `GET <api>/api/health` → `{"ok":true,"provider":"mock"}`; `/api/catalog/brands` lists 29 brands; an unauthenticated `POST /api/valuations` → 401; `GET /api/listings?brand=x'%20OR%201=1` → 422.
- Paging through **all** seeded listings under each sort returns each listing exactly once (200 unique).
- A seeded listing's transmission/colour strings are complete (no truncation).
- The deployed site loads and shows the marketplace.
- You cannot sign in for the user — **ask them** to open the site, sign up and sign in, then check with them: selling a car with a photo works end to end, the listing shows an estimate and a deal badge, editing the price changes the badge, unpublish hides it from a signed-out window, mark sold/delete work.

## 12. Stop and ask the user when
- the project or organization is ambiguous, a Catalyst resource with the same name already exists, a command would delete data, or a step needs a console action you cannot do. Otherwise keep going without asking for permission to continue.

## 13. Final report (short)
Give: the API URL, the site URL, the Catalyst resources created (table, bucket, services), the environment variables set (names only — never print secrets), what you verified and how, anything not done, and one line on what the user should do next: *"Wait for the QuickML endpoint, then paste Prompt 2."*
