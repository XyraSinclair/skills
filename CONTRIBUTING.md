# Contributing

This is a public, shareable skills repository. Keep the tracked tree clean:
published skills, public docs, and small support files only.

Do not commit private planning notes, local skill inventories, candidate catalogs,
machine-specific paths, unpublished roadmap notes, account details, or private
infrastructure references.

## Skill Checklist

Before adding a skill to `skills/`:

1. Confirm authorship and redistribution rights.
2. Remove private hostnames, API keys, account identifiers, absolute local paths, and personal-only assumptions.
3. Verify the trigger description is accurate and not overbroad.
4. Check that bundled scripts are deterministic, executable, and documented only where needed.
5. Keep `SKILL.md` concise. Move large variant-specific material into `references/`.
6. Run a secret scan and basic YAML/frontmatter validation.
7. Validate the skill on a realistic task when practical.

## Skill Shape

Each published skill should follow:

```text
skills/<skill-name>/
  SKILL.md
  agents/openai.yaml       # optional
  references/              # optional
  scripts/                 # optional
  assets/                  # optional
```

Do not add per-skill README files unless there is a specific publishing need.
The skill itself should be the agent-facing artifact.

## Provenance

Every promoted skill should have enough public provenance to understand:

- Author or maintainer.
- Review date.
- Validation method.
- Known local dependencies.
- License status.
