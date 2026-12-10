# Mt. Zion Capital LLC — website

Multi-page marketing site for Mt. Zion Capital LLC, plus a secure client document upload
portal. The site is plain HTML + CSS with no build step. The portal is a small Cloudflare
Worker (`src/worker.js`).

**All public site files live in `public/`.** That folder is the only thing Cloudflare
serves; server code, scripts, and config sit outside it on purpose.

## Pages (in `public/`)

| File | Purpose |
|------|---------|
| `index.html` | Home: the Government contracting content (in-line initiators, competencies, UEI/CAGE/NAICS/PSC, founder's background, point of contact). The site speaks as "we" and does not state the head count (Matthew, 2026-12-10). Until 2026-12-10 this was the business-acquisition home page and this content was `gov.html`; see Restore points below |
| `about.html` | About: the company and why we do this, the name (Psalm 125:1), our founder. Rewritten 2026-12-10 for the defense work (the business-acquisition version is in the tags below) |
| `careers.html` | Careers: no openings yet, and the roles we expect to fill next (energetics process lead, quality and test lead) |
| `contact.html` | Contact — email, phone (spam-protected), in-person |
| `privacy.html` | Privacy notice (linked in every footer): what the site, the QR scan links, the upload portal and email collect, and for how long |
| `404.html` | Not-found page |
| `upload.html` / `upload.js` / `upload.css` | **Secure client document upload** (unlisted; see section below) |
| `_redirects` | Sends /gov (the address printed on the capability statement), the older /government address and the retired /portfolio page to the home page, with a 302 so the moves can be undone |
| `_headers` | Security headers (CSP, HSTS, noindex for the upload page) |
| `site.css` | Shared stylesheet — pine + brass + cream palette |
| `favicon.svg` | Browser-tab icon (mountain mark) |
| `robots.txt` / `sitemap.xml` | SEO plumbing (archive/ is excluded from crawling) |
| `archive/` | The previous one-page site, kept for reference |

Outside `public/` (never served): `src/worker.js` (the Worker), `scripts/` (operator
commands: setup, set password, manage client links, QR scan report), `wrangler.toml`, `package.json`.

## Hosting — how the live site actually works

The **live site at www.mtzioncapital.com is served by Cloudflare** (Workers static
assets, configured by `wrangler.toml`), NOT by GitHub Pages. GitHub hosts the code,
and a copy also renders at https://mattgrubbs.github.io/mtzioncapital-site/, but the
custom domain points at Cloudflare.

**To publish: just `git push` to `main`.** The Cloudflare project is connected to
this GitHub repo and auto-deploys in about 2–3 minutes (verified 2026-08-25).

Cloudflare serves clean extensionless URLs — `mtzioncapital.com/careers.html`
redirects to `mtzioncapital.com/careers`. Share the extensionless form.

## Editing content

- **Job postings** — `careers.html`. It currently shows a coming-soon panel; to
  publish a role, replace that panel with an `<article class="job-card">` block
  (the format is in git history) and update the page's `meta description`.
- **Founder bio** — `about.html`, the `founder` section.
- **Contact email** — search all pages for `matthew.grubbs@mtzioncapital.com`.
- **Phone number** — `contact.html` only. It's stored base64-encoded so bots can't
  harvest it. To change it:
  ```bash
  python3 -c "import base64; print(base64.b64encode('+18595551234'.encode()).decode())"
  ```
  then replace the `enc = '...'` value in the script at the bottom of `contact.html`.

## Preview locally

The full site including the upload portal runs locally with simulated storage:

```bash
npm install          # once
cp .dev.vars.example .dev.vars   # once, then fill in a local password hash (see file)
npm run dev          # http://localhost:8787
```

For a quick static-only look (upload page will not function): `cd public && python3 -m http.server 8000`.

## Restore points

Each big change to the live site has an annotated git tag on the commit that was live just before it:

| Tag | What it holds |
|-----|---------------|
| `site-before-gov-2026-11-04` | The site before the Government contracting tab was added |
| `site-before-home-gov-2026-12-10` | The business-acquisition home page, with the Government contracting content at `/gov` (`gov.html`) |
| `site-before-about-rewrite-2026-12-10` | The Government contracting content on the home page, with the business-acquisition About, Portfolio (GG LLC, Psalm 23 Realty), Careers and Contact pages |

To look at one without changing anything: `git switch --detach <tag>`, then `npm run dev`; `git switch main` comes back.

To put one back live: `git restore --source=<tag> --staged --worktree public src wrangler.toml`, commit, and push to main.

---

## QR scan links on printed pieces (`/c`, `/cs`), added 2026-11-07

Each printed piece has its own short link in its QR code, so scans can be counted and told apart:

| Link | Printed on |
|------|------------|
| https://www.mtzioncapital.com/c  | Business card (back) |
| https://www.mtzioncapital.com/cs | Capability statement |

The Worker handles these paths (they are listed in `wrangler.toml` `run_worker_first`, upper and lower case, with and
without a trailing slash), logs the scan, and answers with a 302 redirect to the home page (`/`; it was `/gov` until 2026-12-10). Nothing slows the visitor down; a
logging error never blocks the redirect. To add a link for a new printed piece, add it to `SCAN_LINKS` in
`src/worker.js`, to `run_worker_first`, and to `SOURCES` in `scripts/scans.mjs`.

What one scan records (KV key `scan:<time>:<random>`, all fields in the key's metadata, kept 400 days): time, which
piece, country / region / city / ZIP / metro code / approximate latitude and longitude / time zone (all from
Cloudflare's IP data, so city-level and often a few miles off), ASN and network owner name (a company or agency on
office Wi-Fi, a mobile carrier on cellular), a cellular vs Wi-Fi-or-wired guess from that owner, the TCP round-trip
time, the Cloudflare data center and HTTP version, a device/browser summary, OS version, browser version, the phone
model when the browser shares it, browser language, referring site (usually none for a QR scan), the user agent, and
`vid` = a keyed one-way hash of the IP (counts repeat visitors; the IP itself is never stored).

Phone model: iPhones never send it (Apple freezes the user agent to "iPhone"). Chromium browsers (Chrome, Edge,
Samsung Internet) send it when asked, so the redirect carries `Accept-CH` and `Critical-CH` for Sec-CH-UA-Model and
Sec-CH-UA-Platform-Version; the browser then repeats the request once with the hints. The first pass is parked in the
edge cache for 4 seconds; if the hinted repeat arrives it takes over (keeping the first pass's time) and one scan is
stored with the model, otherwise the first pass is stored as is. This merges the browser's automatic repeat of one
scan only; separate scans are all stored and counted. Common Samsung model codes are turned into names (`phoneName`).
On iOS 26 and later Safari freezes the OS token at 18.x, so the iOS version is read from Safari's own version.
No cookies. Every scan is stored and counted, repeats included (no dedupe, Matthew 2026-11-07); the report's
"Different visitors" line uses `vid` to tell people apart. Bots and link previews are stored with `bot: true`;
`?test` marks a test scan.
Each scan is also written to Workers Logs as event `qr_scan`. Names and emails are never known; the privacy page
explains all of this.

**See the scans** (needs `npx wrangler login` once on this Mac):

```bash
npm run scans                      # summary by piece, network owner, place, device, day + the 25 most recent
npm run scans -- --csv scans.csv   # also write every scan to a CSV for Excel
npm run scans -- --days 30         # last 30 days only; --all includes bots and ?test scans
```

**See the scans in a web browser** (no token or Cloudflare sign-in needed to view): the private page
`https://www.mtzioncapital.com/scans?k=KEY`. The key in the link is the password, so bookmark it and do not share it.
It shows totals, scans by piece, network owner, place, device and day (Eastern time), every scan, a bots/tests
toggle, 7/30/90-day ranges and a CSV download (`/scans.csv?k=KEY`). Only a SHA-256 hash of each key is stored (KV key
`scanview:<hash>`); without a valid key the page answers with the normal 404, so it does not reveal that it exists.
All scan text is HTML-escaped, and the page sends no-store, noindex, no-referrer, frame-deny and a no-script CSP.
Manage links (these need Cloudflare access):

```bash
npm run scanview:create -- --label "Matthew laptop"   # prints a new link once
npm run scanview:list
npm run scanview:revoke -- <first 8+ characters of the hash from list>
```

The raw entries are also visible in the Cloudflare dashboard: Workers & Pages > KV > the PORTAL_KV namespace, keys
starting `scan:`. Free-plan KV allows 1,000 writes a day, shared with the upload portal (each scan is one write).

---

## Secure client upload portal (`/upload`)

An unlisted page where clients send financial documents instead of emailing them:
**https://www.mtzioncapital.com/upload**. It is not in the menu, not in the sitemap,
and marked `noindex`. Each client gets a **personal link**; the link itself is the key, so
there is nothing for them to type and no shared password to leak.

### How it protects documents

| Layer | What happens |
|-------|--------------|
| In transit | HTTPS with modern TLS, terminated at Cloudflare's edge. |
| Access | Default `link` mode: a personal URL per client (`/upload?c=<token>`, a 256-bit random token that cannot be guessed) checked **on the server**, revocable one at a time, with optional expiry. Password modes (optional) use a PBKDF2-SHA256 hash held in a Cloudflare secret with constant-time comparison. |
| Bots | Cloudflare Turnstile (managed mode) on the Continue step before any upload. |
| Brute force | 10 login attempts per IP per 10 minutes, then a 429. |
| Session | 30-minute signed (HMAC-SHA256) cookie, HttpOnly, Secure, SameSite=Strict, scoped to `/api/upload`. |
| Cross-site abuse | Every POST must come from our own origin and carry a custom header browsers never add cross-site. |
| Files | Extension allowlist **and** file-signature check (a renamed .exe is refused), 50 MB cap, filenames sanitized, stored under random unguessable keys. |
| At rest | Private R2 bucket `mtzion-client-uploads`, encrypted at rest, no public access, never served back by the site. |
| Retention | Lifecycle rule deletes uploads after 90 days. |
| Privacy in logs | Only a keyed hash of the uploader's IP is logged or stored, never the IP itself. No file contents in logs. |

What it does **not** do: end-to-end encryption in the browser. Cloudflare (as the storage
provider) and anyone with your Cloudflare login can read the files. That makes **your
Cloudflare account the crown jewels**: turn on two-factor authentication there.

### One-time setup

```bash
cd "~/Desktop/Jesus is Lord/mtzioncapital-site"
npm install
npx wrangler login        # opens your browser; approve once
npm run setup             # creates bucket, KV, retention rule, secrets (asks for a password only in password modes)
```

`npm run setup` edits `wrangler.toml` (fills in the KV namespace id). Commit and push it:

```bash
git add wrangler.toml && git commit -m "Portal: KV namespace id" && git push
```

Cloudflare auto-deploys in a few minutes. Then create a link (`npm run link:create`), open it, and
send yourself a test PDF. Find it under **Cloudflare dashboard -> R2 -> mtzion-client-uploads**.

Recommended follow-ups:

- **Turnstile** (bot protection) is enabled (widget `0x4AAAAAAEmLpf81Ou2O-Ydu`, managed mode). To recreate it:
  `npx wrangler turnstile widget create <name> --domain mtzioncapital.com --domain www.mtzioncapital.com --mode managed`,
  then `npm run set-turnstile` with the keys it prints, then commit and push `wrangler.toml`.
- **Two-factor auth on your Cloudflare account** (My Profile -> Authentication).
- **Workers Paid plan ($5/month)** if you expect steady use. The free plan is fine to start,
  but Paid removes the tight CPU budget and raises the request body limit.

### Day-to-day

**Give a client access.** Create a personal link per client or deal and send it to them.
The link is the key: nothing to type, and you can shut off any one link without affecting
anyone else.

```bash
npm run link:create -- --label "Acme HVAC (Bob Smith)"
npm run link:create -- --label "Acme HVAC" --days 30        # expires in 30 days
```

It prints a link like `https://www.mtzioncapital.com/upload?c=<token>`. Files uploaded
through it land in a folder named after the label, so you can tell who sent what. Send
links by text or a separate message when you can: a link forwarded to the wrong person can
upload (never read) until you revoke it.

```bash
npm run link:list
npm run link:update -- <first 8+ characters> --days 90    # change expiry (or --never)
npm run link:revoke -- <first 8+ characters of the token>
npm run link:delete -- <token>
```

**Access modes** (`ACCESS_MODE` in `wrangler.toml`; change it, commit, push):

| Mode | Who gets in |
|------|-------------|
| `link` (default) | Anyone who opens a valid personal link. No password. |
| `password` | Anyone with the shared password at `/upload`. Links are optional and only label who sent what. |
| `link+password` | Both a valid personal link and the shared password. `--no-password` on a link exempts that one client. |

Password modes need a password set first: `npm run set-password`.

**Get the files.** Dashboard -> R2 -> `mtzion-client-uploads` -> `uploads/YYYY-MM-DD/<client>/`.
Click a file to download. Its **custom metadata** shows the uploader's name, company, note,
and which link they used. Download what you need and delete what you don't; the 90-day rule
handles the rest.

**Change the password** (password modes only). `npm run set-password` (or
`npm run set-password -- --generate` to have a strong one made for you). Takes effect immediately.

**Watch activity.** Dashboard -> Workers & Pages -> mtzioncapital-site -> Logs, or live:
`npm run tail`. Events: `auth_ok`, `auth_failed`, `auth_ratelimited`, `link_rejected`,
`upload_ok`, `content_mismatch`, `turnstile_failed`.

### Settings (`wrangler.toml` -> `[vars]`)

| Var | Default | Meaning |
|-----|---------|---------|
| `MAX_FILE_MB` | 50 | Per-file size cap (keep under 95). |
| `SESSION_TTL_MIN` | 30 | Minutes a login lasts. |
| `ACCESS_MODE` | link | `link` (personal URL is the key), `password` (shared password), or `link+password` (both). |
| `RETENTION_DAYS` | 90 | Shown on the page. The actual deletion is the R2 lifecycle rule created by setup (change both). |
| `TURNSTILE_SITE_KEY` | empty | Public Turnstile key; empty = Turnstile off. |

Secrets (never in the repo): `UPLOAD_PASSWORD_HASH`, `SESSION_SECRET`, `TURNSTILE_SECRET_KEY`.

### Troubleshooting

- Page says **"Almost ready"**: a secret is missing (`SESSION_SECRET`, or `UPLOAD_PASSWORD_HASH` in a password mode). Run `npm run setup` (or `npm run set-password`).
- Page says **"A personal upload link is required"**: the visitor opened `/upload` without their `?c=` link. Send them their link (`npm run link:list` shows all of them).
- Deploy fails mentioning **KV namespace** or `00000000…`: `npm run setup` has not been run, or its `wrangler.toml` change was not pushed.
- Logins fail with **CPU limit** errors in the logs (free plan): `npm run set-password -- --iterations 50000`, or move to Workers Paid.
- Turnstile shows an error locally: expected. Keep `TURNSTILE_SITE_KEY=''` in `.dev.vars` so the
  widget stays off in local dev (the production site key only works on the real domain).
- Turnstile is enforced only when both the site key (in `wrangler.toml`) and the secret
  (`TURNSTILE_SECRET_KEY`) are in place, so setting one before the other never locks anyone out.
- Never commit `.dev.vars`. It is gitignored and excluded from the deployed assets.
- The `name` in `wrangler.toml` must be the Worker that actually serves the site
  (`mtzioncapital-site`). The scripts refuse to store secrets if that Worker does not exist,
  because wrangler would otherwise create a new, unused Worker and the live site would never
  see the secrets.
