Soft‑Tech solution overview — alternative UI and workflow

Goal
- Provide a separate, content-driven UI that participants with no programming background can edit directly.

How this fits the workshop
- Participants start on `master` and follow the normal exercises. If they get stuck or prefer a non-technical route, they may check out the `soft-tech` branch (or work in the `frontend/soft-ui` folder) to use the simplified UI.
- The simplified UI reads plain markdown files in `frontend/soft-ui/content/`. Editing those files changes the site immediately — no build step required.

What we added
- A tiny static site in `frontend/soft-ui/` that loads human-editable markdown files. This is intended as a sandbox so participants can focus on prompts, skills and content edits rather than code changes.

Recommended workflow for participants
1. Start on `master` and attempt the original tasks. Learn what agents/skills are and how they could update content programmatically.
2. If you prefer content-only edits or need a clearer mapping of prompt→result, switch to the `soft-tech` branch or open `frontend/soft-ui/index.html` in your browser.
3. Edit files in `frontend/soft-ui/content/` and refresh the browser to see edits instantly.
4. When practicing skills/agents, write prompts that target the markdown files (e.g., "Rewrite `hero.md` to be friendly and under 10 words"). Save outputs into the appropriate content file and record the review in `docs/site-content/reviewed/`.

Facilitator tips
- Encourage participants to copy prompt outputs into the markdown files and iterate.
- Use `docs/workshop/soft-tech/01-tasks.md` and `02-skills-agents.md` as the exercise plan but accept markdown edits as the deliverable.
