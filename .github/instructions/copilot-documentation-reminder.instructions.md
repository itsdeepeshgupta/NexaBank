---
applyTo: "**"
---

# Documentation reminder

This repository has an MkDocs documentation site in `docs/` that must match the code.

After you finish a **substantial** change, meaning one that affects a feature, a route or API, configuration or environment variables, the data model or migrations, a GitHub workflow, deployment, or the architecture, ask the user:

> Would you like me to update the documentation for this change?

- If they say **yes**, follow `.github/skills/keep-documentation-current/SKILL.md`. Update only the affected pages, then run `python -m mkdocs build --strict --site-dir _site`, fix any warnings, and delete `_site/`.
- If they say **no**, do nothing more.

Do **not** ask after formatting-only changes, lock-file or dependency-pin-only changes, test-only changes, or refactors that do not change behaviour.
