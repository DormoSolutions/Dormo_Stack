---
name: dormo-data-science
description: Use uv to build reproducible Python analyses, notebooks, data pipelines and model experiments. Use when selecting libraries, managing Python environments, auditing dependencies, upgrading packages or replacing deprecated data science APIs.
---

# Dormo Data Science

## Reproduce the environment

Use `uv` for Python versions, project environments, dependency resolution and
execution. Check the project's Python range, indexes, dependency groups and
lockfile first. Preserve the existing environment until a migration is in scope.

- For a new project, start with `uv init` and choose a Python version supported
  by the required libraries. Record it with `uv python pin` when appropriate.
- Declare runtime libraries with `uv add` and development tools with
  `uv add --dev`. Use maintained packages that fit the data size, hardware
  and existing stack. For example, consider Polars for lazy tabular queries,
  PyArrow for columnar interchange or NumPy for numerical arrays. Add only
  what the analysis uses. Check the installed release's docs before adopting
  an API.
- Keep `pyproject.toml` and `uv.lock` together in version control. Reproduce
  an existing lock with `uv sync --locked`. Run scripts via `uv run --locked`
  and point notebook kernels at the same project environment. Avoid ad hoc
  package installs in notebook cells.

## Review dependencies routinely

Check during dependency changes, before releases and on the team's regular
maintenance cycle. If no cadence exists, suggest a weekly review. Prioritize
security fixes, then useful features, performance and upcoming removals.

For a locked project, run these checks from its root. Use approved package
indexes and auditing services, especially for private dependencies. Check
`uv audit --help` for support. If unavailable, use the project's approved
scanner or report the audit as pending.

```sh
uv lock --check
uv tree --locked --outdated
uv lock --upgrade --dry-run
uv audit --locked
```

The tree shows newer releases. The dry run shows what current constraints
allow. Review release notes, security advisories and migration guides for
the versions in between. Track outdated and vulnerable packages separately.

## Upgrade and verify

1. Keep routine checks read-only. When upgrades are in scope, capture a
   baseline on a small representative dataset with fixed seeds and a recorded
   dataset version. Choose the latest compatible stable release.
2. Update one package or related group at a time. For example, use
   `uv lock --upgrade-package numpy` if NumPy is already a dependency. If a
   bound blocks a needed fix, review compatibility before changing it.
   Inspect the lockfile diff for transitive changes.
3. Run `uv sync --locked` and repeat the audit. Run the project tests with
   warnings visible, for example `uv run --locked pytest -W default`. Replace
   deprecated calls using the library's migration guide. Investigate warnings
   from dependencies separately and avoid blanket suppression.
4. Restart the kernel and rerun affected notebooks in order. Compare row
   counts, data types, missing values, numerical tolerances and relevant
   model metrics against the baseline. Investigate differences before
   accepting an upgrade.
5. Report versions changed, useful new features, resolved advisories,
   remaining risks and any checks that could not run.
