Skills & agents for Soft‑Tech participants

Goal
- Teach participants how to design skills and agent prompts that perform content changes without editing code.

Concepts to cover
- Skill: a small, repeatable piece of logic expressed as a prompt and a simple input schema (e.g., "rewrite_description(productId, tone)").
- Agent: orchestrates skills, calls reviewers, and writes the resulting content to a target file or PR.
- Acceptance criteria: what the skill must return (text, metadata, suggested filename, short rationale).

Example skill templates (non-code)
- `rewrite_hero(tone, maxWords)`
  - Input: `tone` (friendly, formal), `maxWords` (integer)
  - Output: `headline`, `subheading`, `alternatives[2]`, `rationale`

- `improve_product_description(name, focus)`
  - Input: `name` (product name), `focus` (benefit, use-case)
  - Output: `shortDescription`, `exampleUse`, `readabilityScore`

Agent workflows (exercise)
1. Prompt composition: write the top-level prompt that explains context (site purpose, audience), the skill to call, and review rules.
2. Dry-run: run the skill locally (or with a hosted LLM) and collect candidate outputs.
3. Peer review: swap outputs with another group and use a short checklist for feedback.
4. Finalize: produce a small commit/PR with the reviewed content or append a `reviewed/` markdown file containing the new content.

Assessment rubric
- Clarity: Is the content easy to understand for a non-technical reader? (0–3)
- Tone: Does the tone match the target audience? (0–3)
- Acceptance: Does the output meet the length and accessibility constraints? (0–2)
- Prompt quality: Is the prompt reproducible and parameterized? (0–2)

Mentor notes
- Keep the focus on iteration: encourage multiple short alternatives rather than one perfect answer.
- Use review files instead of requiring code changes: e.g., `docs/site-content/hero-reviewed.md`.
