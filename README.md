# Abdullah Shahid — Portfolio Website (draft)

SEO Specialist & MERN Stack Developer — Abdullah Shahid, GitHub: Abdullah-2125.

Static, no-build portfolio, following the structure of the sample profile
BasitMirza0 (About, Skills, Tech Stack, Selected Work, Focus). Fast,
responsive, accessible, SEO-ready (semantic HTML, meta + Open Graph,
JSON-LD Person schema, sitemap, robots).

## Run locally
```bash
python3 -m http.server 8000
# open http://localhost:8000/
```

## Deploy (GitHub Pages)
Push these files to `Abdullah-2125.github.io` (main branch), then
Settings → Pages → Deploy from branch → `main` / `/ (root)`.
Live site: https://abdullah-2125.github.io/

## Before publishing — fill from CV
Search for `TODO: CV` in `index.html` / `script.js`:
- Full name, role / dates, education
- Email and phone in Contact
- Any real results / clients / projects, only with evidence — no invented metrics
- Update the canonical URL in `index.html` and `sitemap.xml` if the live domain differs

## Featured projects (real, from Abdullah-2125)
- Delta Roblox Web — Next.js 14 / TypeScript / Tailwind, live on Vercel
- Nekopoi APK — Next.js 14 / React / Tailwind, live on Vercel
- PVZ Fusion — Go fingerprint utility

## Files
- `index.html` — Hero, About, Skills, Services, Projects, Contact
- `style.css` — responsive, dark theme, reduced-motion support
- `script.js` — mobile nav, active section, scroll reveal, contact validation
- `sitemap.xml`, `robots.txt`, `PLAN.md`
