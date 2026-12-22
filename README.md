# Chandler Walker Gayton Foundation

The website for the Chandler Walker Gayton Foundation, a Seattle 501(c)(3) nonprofit, and for its annual fundraiser, Boots on the Ground.

**Live site:** https://gaytonfoundation.org

## Pages

| Path | What it is |
|---|---|
| `/` | Foundation homepage |
| `/about/` | Board, officers, advisors and organization details |
| `/mission/` | The four focus areas and how funds are directed |
| `/event/` | Boots on the Ground: photos, agenda and the 2027 waitlist |
| `/event/guests/` | Guest name form for ticket holders. Not indexed |
| `/event/feedback/` | Guest survey. Not indexed |
| `/contact/` | Sponsorships, donations, press and document requests |
| `/brand/` | Logos, colors, typefaces and downloads for press and partners |

## How it is built

Plain HTML. Each page carries its own CSS and JavaScript inline. There is no framework, no package manager and no build step, so please ask before adding one.

| File | What it does |
|---|---|
| `DESIGN_TOKENS.md` | Colors, type and spacing. Read it before changing any visual value |
| `_headers` | Cloudflare cache and security headers |
| `_redirects` | Sends `/docs/*` back to the homepage. The IRS letter is not published on purpose |
| `llms.txt` | Plain summary of the site for AI tools |
| `sitemap.xml`, `robots.txt` | Search engine files |

## Run it locally

```bash
npx serve .
```

Use a server rather than opening the file directly, because pages link to each other from the site root.

## Deploy

Cloudflare Pages publishes `main` to the live domain on every push. There is no staging step between a merge and the public site.

1. Branch off `main`. Do not commit to `main` directly.
2. Check the page at 375, 768 and 1440 pixels wide.
3. Open a pull request and merge it when it is approved.
4. Load https://gaytonfoundation.org and confirm the change.

## Images and caching

Files in `/images/` are cached for a year. To replace one, upload it under a **new file name** and update the page. Reusing the old name leaves returning visitors with the old picture. Files in `/brand/assets/` can keep their names.

## Maintainer

Built and maintained by [Joshua Jackai](https://github.com/joshuajackai) of [Demand Designer](https://demanddesigner.com).
