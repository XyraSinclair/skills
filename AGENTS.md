# AGENTS.md

## Repository Purpose

This repository is intended to be a public, clean, shareable skills repo for the
XyraSinclair namespace.

Treat all tracked content as publishable. Do not commit private planning,
candidate catalogs, local inventories, scratch notes, unpublished roadmap notes,
personal workflows, private infrastructure references, account identifiers,
tokens, secrets, absolute local paths, or machine-specific assumptions.

## What Belongs Here

- Public skill directories under `skills/<name>/`.
- Public documentation needed to install, maintain, or review those skills.
- Minimal support files such as `.gitignore`, `README.md`, `CONTRIBUTING.md`,
  and this `AGENTS.md`.

## What Does Not Belong Here

- `catalog/`, `.private/`, `.planning/`, `planning/`, `notes/`, or `scratch/`
  content.
- Lists of local private skills or private candidate rankings.
- Files containing absolute home-directory paths, private hostnames, internal
  server names, credentials, auth recovery flows, or account-specific operational
  procedures.
- Private work notes hidden in public docs.

Keep private planning in ignored paths only, and never use `git add -f` to force
ignored planning files into the repository.

## Before Committing

Run:

```bash
git status --short
git diff --cached
```

Also scan changed files for obvious private strings before committing:

```bash
rg -n "/Users/|TOKEN|SECRET|API_KEY|PRIVATE|password|gho_|sk-" .
```

If a skill needs local or private context to work, rewrite it into a generic
public skill before adding it here.
