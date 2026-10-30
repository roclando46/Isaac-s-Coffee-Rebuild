# Threat Model

## Project Overview

"Isaac's Coffee preview" is a **static, single-page marketing website** for a coffee
brand. It consists of a hand-written HTML/CSS/JavaScript template (`src/template.html`)
plus embedded base64 image assets (`src/assets.json`), compiled into a single
`index.html` by a small Python build script (`src/build.py`). In development and
preview it is served with Python's standard-library static file server
(`python3 -m http.server 5000`). There is **no backend application code, no database,
no authentication, no API, and no server-side request handling** beyond static file
serving.

## Assets

- **Brand/marketing content** -- product copy, imagery, pricing text. Public by design.
- **Client-side cart state** -- stored in the browser's `localStorage` (`ic_cart`).
  Purely local to the visitor; contains no credentials or PII.

There are no server-side secrets, credentials, API keys, or personal data stored or
processed by this project. `src/assets.json` contains only `data:` image URIs.

## Trust Boundaries

- **Browser to static file server** -- the only boundary. The server (`http.server`)
  serves static files and performs no dynamic processing, so there is no server-side
  input-handling trust boundary.
- There is **no client/API, API/DB, or user/admin boundary** because no such tiers exist.

## Scan Anchors

- Production/preview entry point: static `index.html` served by `python3 -m http.server`.
- Only logic is client-side JS inside `src/template.html` (compiled into `index.html`).
- User-influenced inputs in the client JS:
  - `location.hash` -> router (`route()`, line ~792). Used only for exact-match lookups
    (`views[h]`, `P.find(x=>x.h===h)`); never interpolated unescaped into the DOM.
  - `localStorage` cart (`ic_cart`) -> rendered via `innerHTML`, but every user-derived
    field is passed through `esc()` (HTML-entity encoder, line ~391).
  - Contact form -> handled entirely client-side (validation + fake success message);
    nothing is transmitted.
- No secrets in client bundle (verified). No `eval`/`document.write`/`fetch` of
  attacker-controlled URLs. External links use `rel="noopener"`.
- Build/ops scripts: `src/build.py`, `scripts/post-merge.sh` -- operate only on
  repo-local trusted files; no external or user input.

## Threat Categories

### Information Disclosure
All content is intentionally public marketing material. No PII or secrets exist in the
repo or are processed at runtime. No disclosure risk beyond published content.

### Tampering / Elevation of Privilege
Not applicable: there is no server-side state, no accounts, and no privileged
operations. The cart lives only in the visitor's own browser.

### Cross-Site Scripting (Tampering)
The client renders dynamic HTML via `innerHTML`. All user-influenceable values
(cart entries, custom item names/details) are HTML-encoded through `esc()` before
insertion, and `location.hash` is used only for strict equality lookups, not
reflected into markup. No DOM-XSS sink with attacker-controlled, unescaped input was
found.

### Notes on Deployment
Python's `http.server` is not hardened for high-traffic production use (no rate
limiting, single-threaded), but it serves only static files and its path handling
normalizes traversal attempts. For a static brand site behind Replit's platform this
is a hardening/operational consideration, not an exploitable vulnerability.
