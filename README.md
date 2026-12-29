# Academic Jobs India — Personal Feed

A static, single-page launchpad for finding **professor / assistant professor / teaching** vacancies in India. Set a candidate profile once (subject, qualifications, experience, position type, location) and open filtered searches across ~20 Indian job sources and 50+ institution recruitment pages in one click.

No backend, no database — the profile is stored in the viewer's browser (`localStorage`). Everything runs client-side as one HTML file.

---

## Sources covered

- **Government / Official** — UGC, Employment News, Sarkari Result (Professor), NCTE, AICTE
- **Academic job boards** — IndianFaculty, TimesAscent, FreshersWorld Teaching, Chegg
- **General job portals** — Naukri, Shine, TimesJobs, Foundit, LinkedIn, Indeed, Glassdoor
- **News & social** — Google News India, Google Jobs panel, X/Twitter live, PIB
- **Direct institution pages** — all IITs, IIMs, IISc, central universities, major private universities, research councils (opened via a Google `site:` search)

---

## Local preview

It's just one HTML file — open it directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

---

## Deploy to Cloudflare Pages (free)

Cloudflare Pages gives free hosting with **unlimited bandwidth**, automatic HTTPS, and global CDN. You connect a GitHub repo once, and every push deploys automatically.

### Step 1 — Push this folder to GitHub

Create an empty public (or private) repository on your GitHub account, then from this folder:

```bash
git remote add origin git@github.com:<your-username>/<repo-name>.git
git branch -M main
git push -u origin main
```

If you use HTTPS instead of SSH:

```bash
git remote add origin https://github.com/<your-username>/<repo-name>.git
git branch -M main
git push -u origin main
```

### Step 2 — Connect the repo to Cloudflare Pages

1. Sign in to **[dash.cloudflare.com](https://dash.cloudflare.com)** on the account where you want to deploy (the Cloudflare and GitHub accounts don't need to be the same email — they just need to be linked in Step 3).
2. In the sidebar, open **Workers & Pages → Create → Pages → Connect to Git**.
3. Click **Connect GitHub**. GitHub will ask you to authorize Cloudflare. If this repo lives under a GitHub user different from your main one, make sure you're signed in to *that* GitHub user before clicking — or use **Only select repositories** and pick this repo.
4. Select the repository, then click **Begin setup**.

### Step 3 — Build settings

On the setup screen, fill in:

| Field | Value |
|---|---|
| **Project name** | anything, e.g. `academic-jobs-india` (this becomes `<name>.pages.dev`) |
| **Production branch** | `main` |
| **Framework preset** | **None** |
| **Build command** | *(leave empty)* |
| **Build output directory** | `/` |
| **Root directory** | *(leave empty)* |
| **Environment variables** | *(none needed)* |

Click **Save and Deploy**. First deploy takes ~30 seconds. The site goes live at `https://<project-name>.pages.dev`.

Any later `git push` to `main` auto-deploys. Push to any other branch gets a **preview URL** on every build.

### Step 4 (optional) — Custom domain

In the Pages project, go to **Custom domains → Set up a custom domain** and follow the prompts. If the domain is already on Cloudflare, DNS is one click. If it's on another registrar, Cloudflare gives you the CNAME to add.

---

## Project layout

```
.
├── index.html     # the entire portal (HTML + CSS + JS, no build step)
├── _headers       # security headers applied by Cloudflare Pages
├── .gitignore
└── README.md
```

### `_headers`

Cloudflare Pages reads this file at the project root and applies the headers to every response. It's configured with sensible defaults:

- `X-Frame-Options: SAMEORIGIN` — prevents the page being embedded as a hostile iframe
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy` — disables unused device APIs

Edit this file to add or remove headers. See the [Cloudflare Pages headers docs](https://developers.cloudflare.com/pages/configuration/headers/).

---

## Editing the portal

Everything lives in `index.html`. The parts you may want to tweak:

- **`SOURCES` array** — list of job portals. Each entry has a `build(profile) → url` function that constructs the filtered search URL. Add a new source by appending an object with `id`, `cat`, `name`, `host`, `desc`, `build`.
- **`IITS`, `IIMS`, `UNIV`, `PRIV`, `RES` arrays** — institution lists. Each is `['Display Name', 'domain.ac.in']`. Add rows to include more institutions.
- **Subject dropdown** — the `<select id="subject">` block, around line 170. Add `<option>` tags for subjects you want.
- **"Open top 6 sources" priority** — the `priority` array inside the `$('openAll').onclick` handler, near the bottom. Reorder or replace IDs with any from `SOURCES`.

Because there's no build step, any text editor works: edit the file, commit, push, and Cloudflare Pages rebuilds in seconds.

---

## Why no RSS feed in the page itself

Indian government and university sites generally don't publish public RSS feeds, and browsers block cross-site `fetch()` calls from a static page anyway. A true always-on aggregator would need a small server to scrape and cache the sources on a schedule, then expose a JSON/RSS feed the page reads from.

If you want that next, see the **Future work** section.

---

## Future work

- **Scraper backend** — a small Cloudflare Worker (free tier: 100 K requests/day) that runs on cron, scrapes a handful of sources, stores results in Cloudflare KV, and serves them as JSON to this same page. Would turn the launchpad into a true aggregator with search, filters and email alerts.
- **Email alerts** — a scheduled Worker that sends a daily digest via a service like Resend (free tier 100 emails/day).
- **Multiple candidate profiles** — currently one profile per browser; could extend `localStorage` keys to switch between profiles.

---

## License

Personal use. No restrictions.
