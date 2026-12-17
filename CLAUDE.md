# Portfolio repo

- `sitio/` is the live Spanish portfolio (static HTML), deployed by Vercel from `main` (Root Directory `sitio`) to porfolio.llstudios.app.
- `portfolio/` is an older Next.js site and is not deployed.
- Site content stays in Spanish.
- Before finishing any UI or animation change in `sitio/`, review the changed files with the `web-design-guidelines` skill in `.claude/skills/` (Vercel's Web Interface Guidelines) and fix what applies. For animation: honor `prefers-reduced-motion`, animate only `transform`/`opacity`, prefer CSS, never `transition: all`.
