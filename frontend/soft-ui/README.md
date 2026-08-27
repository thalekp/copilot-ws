# Soft‑Tech UI (no-code content editing)

This tiny static UI is designed for participants who prefer editing content instead of code.

How to use

- Why a server: modern browsers prevent `fetch()` from `file://` pages for security. Serving the folder over HTTP lets the preview load markdown files reliably.

Quick start (recommended)

1. From the repository root, run a local server and open the preview:
```bash
# serves the soft UI at http://localhost:8000/
python3 -m http.server 8000 --directory frontend
open http://localhost:8000/soft-ui/index.html
```

2. Edit the markdown files in `frontend/soft-ui/content/` (for example `hero.md`).
3. Refresh the browser to see your changes.

Alternate: serve the `soft-ui` folder directly:
```bash
python3 -m http.server 8000 --directory frontend/soft-ui
open http://localhost:8000/index.html
```

If port 8000 is already in use, start on a different port:
```bash
python3 -m http.server 8001 --directory frontend
open http://localhost:8001/soft-ui/index.html
```

Notes
- If you prefer not to run Python, `npx http-server frontend -p 8000` works similarly.
- The preview reads files from `frontend/soft-ui/content/` so participants can edit content without touching any code.

Workshop tips
- When practising skills/agents, have participants write prompts that target the markdown files (for example: "Rewrite `hero.md` to be more welcoming and under 10 words.").
- Collect outputs in `docs/site-content/reviewed/` (or the workshop folder) instead of committing directly to `master`.
