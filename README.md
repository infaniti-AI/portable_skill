# portable_skill

A catalog of reusable technical modules, plus two skills for using them at the right moments.

## What this is

- **`modules/`** — Distilled patterns from past projects (auth, billing, storage, queues, search, analytics, email, deploy, and more). Each file is a focused capability write-up with YAML frontmatter.
- **`skills/search-modules/`** — Find and read relevant modules **during planning**, before coding. Follow each match's `requires` closure.
- **`skills/write-modules/`** — After a project wraps up, distill hard-won lessons into `modules/` (update an existing module when possible; otherwise create a focused new one).

There is no agent runtime install step and no `AGENTS.md`. Coding agents do not load this catalog inside autonomous execution loops. People (and assistants) use it for planning and retrospective capture only.

## Quick start

Clone (or set `PORTABLE_SKILL_DIR` to an existing checkout):

```bash
git clone https://github.com/infaniti-AI/portable_skill ~/portable_skill
```

**Planning — search modules:**

```bash
python3 ~/portable_skill/skills/search-modules/scripts/search.py auth billing
```

Then open the top hits under `modules/` and transitively read every name listed in `requires`.

**Wrap-up — write modules:** follow `skills/write-modules/SKILL.md`. Search first, keep modules product-agnostic, and match the frontmatter schema used by existing files.

## Module frontmatter

Every module includes: `name`, `title`, `summary`, `stack`, `tags`, `requires`, `related_skills`, `status` (`stable` | `draft`), and `updated` (`YYYY-MM-DD`).
