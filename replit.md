# Isaac's Coffee preview

## Running on Replit

The Run button starts the new website (Next.js, in `site/`) on port 5000:

```sh
cd site && npm install && npm run dev -- -p 5000 -H 0.0.0.0
```

Publish builds and runs the same site (`npm ci && npm run build`, then `next start`).
Shop pages work without any keys. Checkout, sign-up, emails and the admin area need
the values in `site/.env.example`, added under Replit Secrets. See `site/README.md`.

The old black and white preview (`index.html`) is still in the repository for reference.

## Editing and rebuilding

Keep the imported static HTML/Python structure. Edit `src/template.html` for
page content and behavior and `src/assets.json` for embedded images, then run:

```sh
python3 src/build.py
```

This regenerates `index.html`; refresh the Preview after rebuilding.

## Post-merge setup

Replit runs `scripts/post-merge.sh` after task merges to rebuild `index.html`
from the merged sources. The script uses only Python's standard library and
can safely run repeatedly. Replit then reconciles the running workflow.

## Scope

This is a clickable preview, not a connected Shopify storefront. Checkout,
subscriptions, contact submissions, and email signup are not live services.
See `README.md` and the site's launch checklist for Shopify setup requirements
and draft business details that still need confirmation.
