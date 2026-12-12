# Rules for this repo

This repo is **public**. It only hosts the 3D walkthrough on GitHub Pages
(https://tandarra.github.io/Bird-Road-Walkthrough/).

- Keep it to `index.html`, `plan.json`, `build.json` (Build mode), `services.json` (X-ray routes, no CCTV),
  `README.md`, `.nojekyll` and this file.
- The source of truth is the owner's private project repo (its `walkthrough/` folder and `CLAUDE.md`).
  Make changes there, regenerate, test, then copy `index.html`, `plan.json`, `build.json` and `services.json` here.
- Never add: the street address, people's or company names, costs, budgets, quotes, PDFs, drawings, site or
  geotech reports, or a `source` field in `plan.json`. The page title stays "House walkthrough".
- Before every push, run the name / address check listed in the private repo's `CLAUDE.md` (section 7); it must find nothing.
