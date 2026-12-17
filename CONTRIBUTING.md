# needo — website

Source of [getneedo.com](https://getneedo.com), the website of **needo**: a Rome-based service that connects families of older adults with university students for occasional visits (company, errands and shopping, help with phones and technology, small tasks around the house).

The site is plain static HTML, CSS and JavaScript. There is no framework, no build step and no dependencies: what is in this folder is exactly what gets served.

> The brand name is always written in lowercase: **needo**.

## Pages

| File | URL | What it is |
|---|---|---|
| `index.html` | `/` | Home page for families: what needo does, how it works, prices, FAQ |
| `prenota.html` | `/prenota` | Booking request form ("La prima ora è gratis"); families leave their contact details and the team calls them back |
| `studenti.html` | `/studenti` | Page for students: what the role involves, pay, how to apply |
| `unisciti.html` | `/unisciti` | Student application form |
| `aziende.html` | `/aziende` | Page for companies (corporate welfare for employees caring for a parent) |
| `chi-siamo.html` | `/chi-siamo` | About us: mission and team |
| `404.html` | — | Not-found page |

Other files:

- `fonts/` — self-hosted fonts (Plus Jakarta Sans and Figtree, with their licences) and `fonts.css`
- `team/` — team photos used on *Chi siamo*
- `video/` — explainer videos for families and companies, with their poster images
- `needo-aziende.pdf` — downloadable one-pager for companies
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `og-image.png` — icons and social preview image
- `sitemap.xml`, `robots.txt`, `.well-known/security.txt` — SEO and security metadata

## Forms

The forms on the site (booking requests, student applications, company contacts, waiting list) send their data with `fetch` to a **Google Apps Script** web app linked to the team's Google Sheet. The script saves each submission as a row and emails an alert to the team.

- The endpoint URL is the `ENDPOINT` constant in each page's script.
- If the Apps Script is redeployed with a new URL, update `ENDPOINT` in **every** page that uses it (`grep -l ENDPOINT *.html`).
- `/prenota` accepts a `?da=` query parameter (e.g. `?da=farmacie`, `?da=video`) to record where the visitor came from, so each flyer or video can have its own QR code.

The Apps Script code itself lives in the Google Sheet, not in this repository.

## Running locally

No installation needed. From the repository folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Pages are also reachable without `.html` (e.g. `/prenota`) once deployed; locally use the full file name (`/prenota.html`).

## Deployment

The site is hosted on **Cloudflare** (Workers with static assets) and deploys automatically from the `main` branch of this repository. Every push to `main` goes live within a minute or two, so test changes locally first.

Configuration files:

- `wrangler.jsonc` — Cloudflare config: serves this folder as static assets, uses `404.html` for missing pages and handles clean URLs
- `_headers` — security headers (HSTS, no framing, CSP `frame-ancestors`, etc.) and cache rules for fonts, photos and videos
- `.assetsignore` — files Cloudflare must not publish (git data, config files)
- `CNAME`, `.nojekyll` — leftovers from the earlier GitHub Pages hosting; harmless

The domain `getneedo.com` is registered with IONOS and its DNS points to Cloudflare.

## Editing guidelines

- **Lowercase brand:** always "needo", never "Needo" or "NEEDO".
- **Language:** the site is in Italian; keep the tone warm, simple and professional.
- **Students:** don't describe what students do as "lavoro" (job/work); needo is a marketplace and students choose their visits freely.
- **No personal phone numbers** anywhere on the site. Contact goes through the forms and team@getneedo.com.
- **No secrets** in this repository: treat it as public. API keys, credentials and `.env` files never get committed.
- **Prices and offers** (family prices, student pay, welcome offers) appear in several pages and in the FAQ. When one changes, search all pages so they stay consistent.
- After adding or removing a page, update `sitemap.xml`.

## Contact

team@getneedo.com
