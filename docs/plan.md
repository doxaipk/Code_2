# Plan

1. Agree on the project goal and pick a layout variant.
2. Set up the repo skeleton, a starter CLAUDE.md and .claude/settings.json. (this PR)
3. Add a first small piece of real work in `src/`, with one test.
4. Optionally add a CI workflow that runs the tests on every PR.

## Layout variants

- Python tool: add `pyproject.toml`, code in `src/<package_name>/`.
- Web app (JS/TS): add `package.json`, keep `src/`, add `public/`.
- Data/notebooks: use `notebooks/` and `data/` (raw data gitignored).
- Learning sandbox: one folder per experiment, e.g. `experiments/01-first-pr/`.
