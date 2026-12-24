# IJCS storefront and back office mockup

A clickable mockup for It's Just Common Scents (Hartford, CT), built by Technically Enabled.
Sample data only: no real orders, payments or accounts. Card payments in the live build would go through Square.

- Live address: https://ijcs.thebiggercanvas.com, on Technically Enabled's Firebase Hosting (project `technically-enabled`, site `te-ijcs`).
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

## How it is built

The source, data and build scripts live in the job folder (`/mnt/project-files/ijcs-mockup/` during the build,
saved to Drive as "IJCS mockup data and build"). Steps:

1. `python3 scripts/build_payload.py` makes the data file from the job folder.
2. `python3 scripts/make_images.py` makes `img/` from the job folder's flyer pictures plus pictures captured
   from the current IJCS site (the 42 flyers the job folder didn't have, and the site's photos).
3. `python3 scripts/build_site.py <this repo>` makes the page, adds the sign-in, and copies `img/` here.
4. Tests (jsdom): `smoke.js`, `shop.js`, `chat.js`, `pics.js`, `gate.js`.

Pictures fall back to the current IJCS site's addresses if a file is missing.

## Hosting

Technically Enabled hosts all its builds on its own Firebase project, `technically-enabled`. This site is the Hosting site `te-ijcs`.
It is published by the "Mission hub" workflow in technically-enabled/kaggle-hackathon, the same workflow that publishes te.thebiggercanvas.com. That workflow copies this repo's `main` branch and deploys it. To publish a change here, run that workflow (Actions → Mission hub → Run workflow).

Set up once:
1. Firebase Hosting site `te-ijcs` in project `technically-enabled`, custom domain `ijcs.thebiggercanvas.com`, with the DNS records Firebase gives entered where thebiggercanvas.com's DNS lives.
2. Firebase Authentication → Settings → Authorized domains holds `ijcs.thebiggercanvas.com` so Google sign-in works there.

Never commit passwords, keys other than the public Firebase web config, or client files that aren't on the public site.
