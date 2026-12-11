# portable_skill

This is a distilled summary of lessons from many past projects: https://github.com/infaniti-AI/portable_skill

The catalog holds reusable capability modules and agent skills. Each module documents one capability (architecture, env names, schema, setup, failure prevention, tests, checklist). Skills are workflows that combine several modules.

## Repository structure

- `modules/<name>.md` — small reusable capability docs with frontmatter
- `skills/<name>/` — workflows that combine several modules
- `skills/search-modules/` — **start here**: search the catalog, then read the best modules and everything they `requires`

Requirements: Python 3 standard library. `rg` is optional and recommended. No other packages.

## Install

Before using the catalog, get a clone on disk and make its skills available to your agent.

### 1. Clone or update the catalog

```bash
# If PORTABLE_SKILL_DIR is set and exists, use it
DIR="${PORTABLE_SKILL_DIR:-$HOME/portable_skill}"

# Clone if missing
if [ ! -d "$DIR" ]; then
  git clone https://github.com/infaniti-AI/portable_skill "$DIR"
fi

# Pull if the worktree is clean (skip if dirty)
if git -C "$DIR" diff-index --quiet HEAD 2>/dev/null; then
  git -C "$DIR" pull --ff-only
fi
```

### 2. Symlink skills for your agent

Symlink each directory under `skills/` into the user-level skills directory your agent loads. Link the whole folder so `scripts/` stays next to `SKILL.md`. **Choose the right path for your agent:**

| Agent | User-level skills directory | Documentation |
|-------|----------------------------|---------------|
| **Codex** | `~/.agents/skills/` | https://learn.chatgpt.com/docs/build-skills.md |
| **Claude Code** | `~/.claude/skills/` | https://code.claude.com/docs/en/skills |
| **Cursor CLI** | `~/.cursor/skills/` or `~/.agents/skills/` | https://cursor.com/docs/context/skills |
| **OpenCode** | `~/.config/opencode/skills/` | https://opencode.ai/docs/skills/ |

**Example for Cursor CLI** (replace `~/.cursor/skills/` with the path for your agent):

```bash
DIR="${PORTABLE_SKILL_DIR:-$HOME/portable_skill}"
SKILLS_DIR="$HOME/.cursor/skills"
mkdir -p "$SKILLS_DIR"

# Symlink each skill folder (idempotent)
for skill in "$DIR"/skills/*/; do
  skill_name=$(basename "$skill")
  target="$SKILLS_DIR/$skill_name"
  
  # Skip if symlink already points to the right place
  if [ -L "$target" ] && [ "$(readlink "$target")" = "$skill" ]; then
    continue
  fi
  
  # Skip if a different skill with the same name exists
  if [ -e "$target" ] || [ -L "$target" ]; then
    echo "Skipping $skill_name: already exists"
    continue
  fi
  
  ln -s "$skill" "$target"
done
```

**Note for agents reading `~/.agents/skills/`:** Codex, Cursor CLI, and OpenCode also read this shared directory. If you work across multiple agents, symlink to `~/.agents/skills/` and they will all see the skills.

## Use during work

When a task resembles a past scenario — auth, billing, background jobs, AI chat with memory, alerts, bootstrapping, privacy, or similar — search the catalog first via the `search-modules` skill before designing from scratch.

**Workflow:**

1. Search for relevant modules using keywords (via `search-modules` skill or the bundled `search.py` script)
2. Read the top matches in full
3. Follow the `requires` closure: open every module listed in `requires` and repeat until no new names appear
4. Apply the guidance: follow the module's architecture, env var names, schema, setup order, and checklist
5. Implement in your project with your project's names and conventions

**The catalog is guidance.** When your project's own code or instructions conflict with a module, the project wins.

## Contribute at the end of work

When finishing, if you solved something that took real effort and is likely to recur, distill it into a new module or skill, or revise an existing one instead of duplicating.

**What to capture:**
- A capability or workflow that required debugging, research, or design
- Something that generalizes beyond this project
- Patterns that will save time for future work

**What NOT to capture:**
- One-off project specifics (product names, internal service URLs, secrets)
- Trivial or widely-known patterns
- Quick fixes for accidental bugs

**How to contribute:**

1. Write it in your local portable_skill clone:
   - Modules go in `modules/<kebab-name>.md`
   - Skills go in `skills/<kebab-name>/SKILL.md`
2. Keep it product-agnostic: use generic names (`Item`, `app_user`, `example.com`). No secrets or product names.
3. Follow the frontmatter and line-limit rules (see below)
4. Run any validation the repo has (currently none, but check for scripts)
5. Commit on a branch in your portable_skill clone
6. **Do not push** unless the human running the work asks you to

**To contribute back to the catalog, the human can open a PR from their branch.**

## Add a module

Create `modules/<kebab-name>.md` at or under 600 lines. Frontmatter keys, all required:
- `name` (equals the filename without `.md`)
- `title`
- `summary`
- `stack` (lowercase)
- `tags` (lowercase)
- `requires` (every entry must be an existing module name)
- `related_skills` (every entry must be an existing skill folder)
- `status` (`stable` or `draft`)
- `updated` (`YYYY-MM-DD`)

Example code uses generic names (`Item`, `app_user`, `example.com`). No secrets and no product names.

## Add a skill

Create `skills/<kebab-name>/SKILL.md`. The folder name equals frontmatter `name` and matches `^[a-z0-9]+(-[a-z0-9]+)*$` (64 characters max). `description` says what it does and when to use it (1–1024 characters). Body stays under 500 lines. Load modules by running `search-modules`, not by copying them.
