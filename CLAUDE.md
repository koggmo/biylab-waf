# CLAUDE.md

## Project Overview

biylab-waf is a unit of the [biylab](https://github.com/koggmo/biylab) (Build It Yourself Lab) series. Students build a Web Application Firewall from scratch in Python to learn request inspection, attack pattern detection, and rule engine design.

## Important: Scope of This Repo

- This repo covers only the WAF unit.
- Module name: `waf_engine`
- Primary language: Python

## Setup

```bash
cd python
uv sync            # install dependencies
```

## Run

```bash
cd python
uv run python -m waf_engine
```

## Test

```bash
cd python
uv run pytest
```

## Lint

```bash
cd python
uv run ruff check .
uv run ruff format --check .
```

## Conventions

- README and documentation: English
- Commit messages: [Conventional Commits](https://www.conventionalcommits.org/)
- Primary implementation language: Python
- Branch strategy: GitHub Flow -- feature branches from `main`, squash merge via PR
- Branch naming: `feat/`, `fix/`, `docs/`, `refactor/` prefixes
- `main` is protected: PR required, CI must pass, review required

## Repository Structure

```text
python/
  src/waf_engine/    # main module
  tests/             # test suite
  pyproject.toml     # project metadata and dependencies
```
