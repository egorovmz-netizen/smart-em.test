# AGENTS.md

Guidance for AI agents working in this repository.

## Repository status

This repository (`smart-em.test`) is currently a **stub**: it contains only `README.md` with the title `# smart-em.test`. There is no application source code, package manifests, Docker configuration, CI workflows, or test suites.

Until application code is added, there are **no services to start**, **no lint commands**, **no test commands**, and **no build/run scripts**.

## Cursor Cloud specific instructions

### What exists today

| Item | Status |
|------|--------|
| Tracked files | `README.md` only (plus agent docs once merged) |
| Branches | `main` only |
| Package manager | None declared |
| Services / ports | None |
| Databases / external deps | None |

### Environment verification

When validating the dev environment for this repo, confirm:

1. **Git** — `git status` and `git pull origin main` succeed.
2. **Repo contents** — expect only markdown files until code is added.

No dependency installation or service startup is required for the current tree.

### When application code is added

Update this section with concrete commands once manifests appear (for example `package.json`, `pyproject.toml`, `docker-compose.yml`, or a `Makefile`). Typical additions will include:

- Dependency install command (e.g. `npm install`, `pip install -r requirements.txt`)
- Lint command (e.g. `npm run lint`)
- Test command (e.g. `npm test`, `pytest`)
- Dev server command and port (e.g. `npm run dev` on port 3000)

### Related projects (not in this repo)

The name "smart-em" may refer to external projects such as:

- [cfpark00/SmartEM](https://github.com/cfpark00/SmartEM) — ML-guided electron microscopy (Python)
- [DiamondLightSource/smartem-devtools](https://github.com/DiamondLightSource/smartem-devtools) — SmartEM multi-repo dev tooling

Those codebases are **not** vendored or linked here; clone or submodule them separately if needed.
