# Instructions for Claude

This repo is Chad's durable engineering notebook. Treat it as the source of truth for past findings and decisions.

- Before answering questions about prior work, read `index.md`, then the relevant doc, `decisions.md`, and `open-questions.md`. Cite as `docs/NN §N`, `D-###`, `Q-###`.
- When new durable findings or decisions come up, update the relevant doc (or create the next-numbered doc), add entries to `decisions.md` / `open-questions.md`, update `index.md`, then commit and push to `main`.
- Never renumber docs, decisions, or questions. Close questions by recording the answer and where it's documented; supersede decisions with a new ID.
- Record facts with sources. Mark estimates as estimates.
- Commit messages: short, describing what changed (e.g. "docs/01: add Gen3 PTS results").
