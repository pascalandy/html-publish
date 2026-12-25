# Agent map

- Add each page to [docs/INDEX.md](docs/INDEX.md) and file it by page type under `docs/tutorial/`, `docs/how-to/`, `docs/reference/`, or `docs/explanation/`. Keep dated records in `docs/evidence/`
- Treat [docs/reference/contract.md](docs/reference/contract.md) as the behavior contract; a behavior change starts there
- Read [docs/explanation/architecture.md](docs/explanation/architecture.md) before changing ownership or state transitions
- Run `just check` before handing off code changes; the full verdict takes about 3 minutes, so give its shell call a 15-minute timeout
- Read [docs/reference/testing.md](docs/reference/testing.md) before adding or changing a test; `just check` enforces its rules, and `just check --list` names each check in order
- Run `lefthook install` once per clone. The pre-commit hook runs `just check --fast`. The pre-push hook runs `just check` unless the push only deletes refs
- Treat `html_publish/cli.py` as the JSON and command-line boundary
- Treat `html_publish/store.py` as the only mutation owner
- Keep controlled HTTP evidence separate from Tailscale, browser, and production evidence
- Do not describe this MVP as production-ready
- Prove CLI and HTTP behavior with the [verify-html-publish skill](.agents/skills/verify-html-publish/SKILL.md) before claiming a fix or feature works
- Keep every GitHub workflow on a manual dispatch trigger only; follow the [candidate checks and stable promotion procedure](docs/how-to/deploy-om1.md#candidate-checks-and-stable-promotion)
- Use [docs/how-to/deploy-om1.md](docs/how-to/deploy-om1.md) for the controlled `om1` deployment workflow, the [installed verification handoff](docs/evidence/deployment/2026-09-22-om1-installed.md) for the reviewed wheel and startup evidence, and the [installed skills record](docs/evidence/skills/2026-09-22-installed-skills-and-authoring.md) for receipts and the authoring cutover
