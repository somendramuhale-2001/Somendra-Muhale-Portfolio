# Somendra Muhale — Portfolio (Folio I)

Page-turning book of the 2024–2026 portfolio. Static site: no build step.

- `index.html` — the viewer (settings at the top: `FOLIO2_URL` = the working-drawing folio, now https://soumendra-working-folio.vercel.app/)
- `p/` — page images (`-m` normal, `-x` sharper zoom), `p/thumbs.webp` contents thumbnails
- `js/page-flip.browser.js` — StPageFlip 2.0.7 (MIT, licence beside it)
- `vercel.json` — caching for the images

## Put it live
1. GitHub → New repository → name `Somendra-Muhale-Portfolio` → Public → Create.
2. Upload every file and folder in this folder (index.html, thumb.png, vercel.json, README.md, js/, p/) to the repository root.
   GitHub's web upload takes 100 files at a time, so either use GitHub Desktop (clone → copy files in → Commit → Push),
   or upload in batches (the root files + js/ first, then p/ in four goes).
3. Vercel → Add New → Project → Import `Somendra-Muhale-Portfolio`.
   Project name: `somendra-muhale-portfolio` (Vercel needs lower case). Framework preset: Other. No build command, no output directory. Deploy.
4. Live at https://somendra-muhale-portfolio.vercel.app — every later push to GitHub redeploys it automatically.

Deep links: `#page-N`, or a project: `#modi-villa`, `#gandhi-residence`, `#902-eco-center-office`, `#jupiter-wagons`, `#seleqtions-digha`, `#ctc-the-sanctuary`.
