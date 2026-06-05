# Quality And Provenance Rubric

Use this rubric before adding or updating a skill in this repository.

## Tiers

### A/public-ready

- General enough to help people outside the original author environment.
- Clear trigger metadata with no accidental overmatching.
- No secrets, private paths, private servers, personal account details, or hidden local state.
- Instructions are concise and agent-actionable.
- Scripts or assets have a clear purpose and are safe to run.
- Validation has at least one realistic receipt: transcript, test run, example output, or diff.
- License and authorship are known.

### B/review-needed

- Valuable and probably publishable.
- Has one or more unresolved review items: portability, external service assumptions, tool availability, policy sensitivity, stale docs, licensing, or validation gaps.
- Should not be copied into `skills/` until review notes are resolved.

### C/incubating

- Promising idea, but currently too experimental, local, long, brittle, or underspecified.
- May be useful as source material for a smaller public skill.

### private

- Contains personal workflows, private infrastructure, recovery flows, operational credentials, private server names, or account-specific assumptions.
- Can become public only through a generic rewrite.

## Provenance Fields

Track these in the skill body or public maintenance notes when relevant:

| Field | Meaning |
| --- | --- |
| `name` | Skill directory or intended public name. |
| `tier` | `A/public-ready`, `B/review-needed`, `C/incubating`, or `private`. |
| `provenance` | Origin summary: authored, adapted, bundled, third-party, unknown. |
| `local_coupling` | None, low, medium, high. |
| `risk_notes` | Secrets, private infra, stale APIs, legal/licensing, or safety concerns. |
| `review_needed` | Specific work before publishing. |
| `validation` | What has been tested or observed. |

## Promotion Workflow

1. Read the full source skill, references, scripts, and assets.
2. Remove or rewrite local-only content.
3. Validate frontmatter with a YAML parser.
4. Run a secret scan over the skill directory.
5. Exercise the skill on a small realistic task when practical.
6. Move the skill to `skills/<name>/`.
7. Add public validation or provenance notes only when they are useful to future maintainers.
