# Soft‑Tech UI (no-code content editing)

This tiny static UI is designed for participants who prefer editing content instead of code.

How to use
- Run a small local server and open the preview in your browser (recommended). Fetching local files using `file://` may be blocked by some browsers.

Run this from the repository root:
```bash
python3 -m http.server 8000 --directory frontend/soft-ui
# then open http://localhost:8000/index.html
```

- Edit the markdown files in `frontend/soft-ui/content/` (e.g., `hero.md`, `product-1.md`).
- Refresh the browser to see changes. No build step required.

Workshop tips
- When practising skills/agents, have participants write prompts that target the markdown files (for example: "Rewrite `hero.md` to be more welcoming and under 10 words.").
- Collect outputs in `docs/site-content/reviewed/` (or the workshop folder) instead of committing directly to `master`.
