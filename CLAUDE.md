# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

This repo generates the Hubverse documentation site at https://docs.hubverse.io/. It uses [Sphinx](https://www.sphinx-doc.org/) with the [Sphinx Book Theme](https://sphinx-book-theme.readthedocs.io/) and is built/hosted by [Read the Docs](https://readthedocs.org/). The site is rebuilt automatically on every push to `main`.

## Commands

```bash
# Create the virtual environment (uv picks Python 3.13 from requires-python in pyproject.toml)
uv venv --seed

# Install dependencies
uv pip install -r requirements/requirements.txt

# Live preview (rebuilds on file save, served at http://127.0.0.1:8000)
uv run sphinx-autobuild docs/source docs/_build/html

# Install pre-commit hooks (one-time setup)
uv run pre-commit install
```

### Managing dependencies

`requirements/requirements.txt` is generated from `pyproject.toml` with `uv pip compile`. Regenerate it inside the Python 3.13 environment instead of changing pinned versions by hand. `uv pip compile` keeps the versions already in the output file; add `--upgrade-package <name>` to move a specific package.

```bash
# Add a dependency
uv add <package>
uv pip compile pyproject.toml -o requirements/requirements.txt
uv pip install -r requirements/requirements.txt

# Remove a dependency
uv remove <package>
uv pip compile pyproject.toml -o requirements/requirements.txt
uv pip install -r requirements/requirements.txt
```

After any recompile, restore two deliberate hand-edits. Dependabot bumps pinned lines one at a time without checking upstream caps, and these keep its grouped `py-updates` PRs installable:
- `pydata-sphinx-theme` stays **unpinned**. `sphinx-book-theme` pins it exactly, so pip takes the version from the theme.
- `docutils` stays a **range** up to the cap set by Sphinx and myst-parser (currently `>=0.23.1,<0.24`).

## Architecture

All documentation source lives in `docs/source/` as MyST Markdown files. The Sphinx config is at `docs/source/conf.py`.

**Key `conf.py` variables for versioning:**
- `schema_version` — the Hub schema version this doc release tracks (e.g. `v6.0.0`). Controls URLs in docson schema widgets throughout the docs.
- `schema_branch` — overridden automatically by Read the Docs on `main`; set manually when developing against an unreleased schema branch.

**Build pipeline:** Read the Docs installs `requirements/requirements.txt` (not `pyproject.toml`) with Python 3.13, as specified in `.readthedocs.yaml`. Change the Python version in `.readthedocs.yaml` and `requires-python` in `pyproject.toml` together.

**Known dependency constraints:** Sphinx and myst-parser cap `docutils` (currently `<0.24`). Dependabot still proposes bumps past such caps; those PRs fail at install time on Read the Docs and should be closed.

## Versioning and releases

Documentation versions track Hub schema releases in the [`schemas` repo](https://github.com/hubverse-org/schemas). Release tags on this repo should match the `schemas` version number but without the `v` (e.g. schemas `v0.0.1` → hubDocs release `0.0.1`).

When preparing a release for a new schema version:
1. Branch from `main` using the convention `br-<version-number>`.
2. Update `schema_version` in `docs/source/conf.py`.
3. Optionally set `schema_branch` if the schema hasn't merged to `main` yet.
4. PR → merge → create GitHub release with the matching version tag.

## Style conventions

- New pages must be added to `docs/source/index.md` to appear in the table of contents.
- File names and directories: lowercase, hyphens (not underscores).
- Section/subsection titles: sentence case.
- Prefer native Markdown → HTML → custom CSS (`docs/_static/css/custom.css`) in that order.
- Images: `docs/source/images/`; non-Markdown assets: `docs/source/files/`.
- Use explicit anchors for cross-reference targets: `(my-target)=` above the heading.
