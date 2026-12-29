# Academic Jobs India — Personal Feed

A static, single-page launchpad for finding **professor / assistant professor / teaching** vacancies in India. Set a candidate profile once (subject, qualifications, experience, position type, location) and open filtered searches across ~20 Indian job sources and 50+ institution recruitment pages in one click.

No backend, no database. The profile is stored in the viewer's browser (`localStorage`). Everything runs client-side as one HTML file.

## Run locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Files

- `index.html` — the whole portal (HTML + CSS + JS, no build step)
- `_headers` — security headers
- `.gitignore`
