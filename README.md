# Concord Voice Gitar configuration

Organization-wide configuration for the Gitar review agent. Every Concord Voice repository inherits it.

| Path | Purpose |
|---|---|
| `.gitar/instructions/00-org-baseline.md` | Review baseline for every repository |
| `.gitar/rules/` | Organization rules. A repository overrides one with a same-named file in its own `.gitar/rules/` |
| `.gitar/skills/` | Skills that run only when named: `gitar run the <name> skill on this` |
| `.gitar/config/approve.md` | Auto-approve criteria. Repositories may add stricter criteria |
| `.gitar/config/risk.md` | Risk levels |

The organization's instruction budget is 32 KB across all layers, so keep these files short. Repository-specific guidance lives in each repository's `.gitar/review/`.

## Scoping a rule to some repositories

Gitar has no front-matter key that limits a rule to certain repositories, and it reads `when:` as plain English, so a scope written there is advisory. To skip an organization rule in one repository, add a file with the same name to that repository's `.gitar/rules/`: Gitar then skips the shared rule there ([Gitar docs](https://docs.gitar.ai/features/rules)).

Every private repository carries `.gitar/rules/public-hygiene.md`, an override that always passes, because the public-hygiene rule applies only to public repositories. A new private repository gets the strict rule until it adds that file. Delete the override if the repository becomes public.

Changes need security code-owner review.
