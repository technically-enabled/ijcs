# IJCS storefront and back office mockup

A clickable mockup for It's Just Common Scents (Hartford, CT), built by Technically Enabled.
Sample data only: no real orders, payments or accounts. Card payments in the live build would go through Square.

- Live address (once DNS and GitHub Pages are set): https://ijcs.thebiggercanvas.com
- The page opens behind one Google sign-in on Technically Enabled's Firebase project. Only the approved account gets in.
  The approved account is stored as a SHA-256 fingerprint of the email, so no address is written in the page.
- Search engines are asked not to list it (robots.txt and a noindex tag).

## What is here

| Path | What it is |
| --- | --- |
| `index.html` | The whole mockup in one file: storefront, order calculator, event and business builders, Ask IJCS chat, back office. |
| `img/f/` | 521 fragrance flyers (480 px wide), one per flyer number. |
| `img/t/` | The same flyers as small thumbnails (150 px wide) for lists. |
| `img/p/` | 29 photos from the current IJCS site (cover, label mockup, collection, products, gifts, sprays, events, about). |
| `CNAME` | The custom address for GitHub Pages. |

## How it is built

The source, data and build scripts live in the job folder (`/mnt/project-files/ijcs-mockup/` during the build,
saved to Drive as "IJCS mockup data and build"). Steps:

1. `python3 scripts/build_payload.py` makes the data file from the job folder.
2. `python3 scripts/make_images.py` makes `img/` from the job folder's flyer pictures plus pictures captured
   from the current IJCS site (the 42 flyers the job folder didn't have, and the site's photos).
3. `python3 scripts/build_site.py <this repo>` makes the page, adds the sign-in, and copies `img/` here.
4. Tests (jsdom): `smoke.js`, `shop.js`, `chat.js`, `pics.js`, `gate.js`.

Pictures fall back to the current IJCS site's addresses if a file is missing.

## Setup steps (done once)

1. GitHub: Settings → Pages → Deploy from a branch → `main`, `/ (root)` → Save. Custom domain `ijcs.thebiggercanvas.com`.
2. DNS for thebiggercanvas.com: CNAME record, host `ijcs`, value `technically-enabled.github.io`.
3. Firebase (project technically-enabled): Authentication → Settings → Authorized domains → add `ijcs.thebiggercanvas.com`.
4. Back in GitHub Pages, tick Enforce HTTPS once it's offered.

Never commit passwords, keys other than the public Firebase web config, or client files that aren't on the public site.
