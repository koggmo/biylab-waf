# Contributing

Thank you for your interest in contributing to biylab-waf\!

## Workflow

This project uses [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow).

### Branch Strategy

1. Create a feature branch from `main`
2. Make your changes
3. Open a pull request to `main`
4. CI must pass and a review is required
5. PRs are merged via **squash merge**

### Branch Naming

Use the Conventional Commits type as a prefix:

```text
feat/add-sqli-detection
fix/xss-pattern-false-positive
docs/update-architecture-diagram
refactor/simplify-rule-engine
```

### Pull Requests

- **1 PR = 1 logical change.** Don't mix unrelated changes in a single PR.
- PR title follows [Conventional Commits](https://www.conventionalcommits.org/) format (it becomes the squash merge commit message).
- When in doubt, split. Smaller PRs are easier to review.

### Setup

```bash
# Clone and install pre-commit hooks
git clone https://github.com/koggmo/biylab-waf.git
cd biylab-waf
pre-commit install
pre-commit install --hook-type commit-msg
```

## How to Contribute

### Adding an Alternative Language Implementation

The primary implementation language is Python, but we welcome implementations in any language. This repository uses a language-based directory structure:

```text
biylab-waf/
  python/      # primary implementation
  go/          # alternative
  rust/        # alternative
  README.md    # unit overview (language-agnostic)
```

To add an implementation in a new language:

1. Fork this repository
2. Create a directory named after the language (e.g., `go/`, `rust/`, `typescript/`)
3. Include a `README.md` in your language directory with setup and run instructions
4. Ensure your implementation is independently runnable
5. Open a pull request

### Commit Messages

This project uses [Conventional Commits](https://www.conventionalcommits.org/).

```text
feat(python): add SQL injection detection rules
fix(python): reduce false positives in XSS pattern matching
docs: update architecture diagram
```

### Guidelines

- Each implementation should be **self-contained** -- a reader should be able to understand and run it without looking at other language implementations
- Focus on **clarity over cleverness** -- this is an educational project
- Include comments explaining **why**, not just what
