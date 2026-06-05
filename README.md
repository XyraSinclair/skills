# Skills

Clean, shareable agent skills maintained under the XyraSinclair namespace.

This repository is intended to be public. It should contain only skills and
supporting files that are safe to publish, reuse, and install on other machines.
Private planning notes, local inventories, scratch work, private infrastructure
details, and candidate-review catalogs do not belong in the tracked repository.

## Layout

| Path | Purpose |
| --- | --- |
| `skills/` | Published skills, one directory per skill. |
| `docs/` | Public contribution and quality guidance. |
| `AGENTS.md` | Maintainer instructions for agents working in this repo. |

## Skill Structure

Each skill should follow:

```text
skills/<skill-name>/
  SKILL.md
  agents/openai.yaml       # optional
  references/              # optional
  scripts/                 # optional
  assets/                  # optional
```

Every `SKILL.md` must include valid YAML frontmatter with `name` and
`description`.

## Publication Standard

Before adding or updating a skill, confirm that it:

- Contains no secrets, tokens, personal account identifiers, or private hostnames.
- Does not depend on absolute local paths or private machine state.
- Has known authorship and redistribution rights.
- Has a clear trigger description and concise agent-facing instructions.
- Includes only scripts, references, and assets that are necessary for the skill.

See `docs/quality-rubric.md` for the review checklist.

## License

MIT.
