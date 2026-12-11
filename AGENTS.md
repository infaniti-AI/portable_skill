# portable_skill — Agent Operating Guide

This file is placed in a host project's working directory so coding agents can use the shared [`portable_skill`](https://github.com/infaniti-AI/portable_skill) catalog. Never assume your current working directory (`cwd`) is the `portable_skill` clone.

**Precedence:** Catalog entries are advisory. Whenever a skill or module conflicts with the host project's own code, conventions, or instructions, the host project wins.

## 1. Before starting your task: bootstrap the catalog

Run these checks once at startup before designing or writing code. Requirements: `git` and Python 3 standard library (`rg` optional).

1. **Ensure the catalog clone exists on disk and pull updates if clean** (never clone inside the host project repo):

```bash
ROOT="${PORTABLE_SKILL_DIR:-$HOME/portable_skill}"
if [ ! -d "$ROOT" ]; then
  git clone https://github.com/infaniti-AI/portable_skill "$ROOT"
elif [ -d "$ROOT/.git" ] && [ -z "$(git -C "$ROOT" status --porcelain 2>/dev/null)" ]; then
  git -C "$ROOT" pull --ff-only || true
fi
ROOT="$(cd "$ROOT" && pwd)"
```

2. **Identify which agent runtime you are and pick your user-level skills directory:**

| Agent | User-level skills directory (`SKILLS_DIR`) |
| --- | --- |
| Codex | `~/.agents/skills` |
| Claude Code | `~/.claude/skills` |
| Cursor CLI | `~/.cursor/skills` (also reads `~/.agents/skills`) |
| OpenCode | `~/.config/opencode/skills` (also reads `~/.agents/skills`) |

3. **Symlink every catalog skill folder into `$SKILLS_DIR`** (idempotent; links the whole folder so `scripts/` stays next to `SKILL.md`, and never clobbers existing entries):

```bash
mkdir -p "$SKILLS_DIR"
for src in "$ROOT"/skills/*; do
  [ -f "$src/SKILL.md" ] || continue
  dest="$SKILLS_DIR/$(basename "$src")"
  [ -e "$dest" ] || [ -L "$dest" ] || ln -s "$src" "$dest"
done
```

4. **Using skills in the current session:** Skills symlinked mid-session may not appear in your loaded skill list until the next session (or a manual reload). Right now, you can read `$ROOT/skills/<name>/SKILL.md` directly and execute scripts from `$ROOT/skills/...`.

Once installed or verified, continue with your assigned task.

## 2. Skills vs. modules

- **Skill (`$ROOT/skills/<name>/SKILL.md`)** — A complete, end-to-end workflow that sequences multiple capabilities, cross-checks, and finish criteria.
- **Module (`$ROOT/modules/<name>.md`)** — A small reference for one reusable capability (architecture, env vars, schema, setup, pitfalls, tests, checklist).

**Decision rule:**
1. Scan **Available skills** below. If your task fits an end-to-end workflow, open that skill and follow the whole workflow (it tells you which modules to load and in what order).
2. Otherwise — or if you only need guidance on one piece — use `search-modules` (`python3 "$ROOT/skills/search-modules/scripts/search.py" <keywords>`), read the top matching modules in full, and transitively read every module listed in their `requires` frontmatter until no new names appear.
3. If nothing matches, proceed normally without inventing catalog references. When a module marks a point `> NOTE: unverified`, verify it against current vendor docs before relying on it.

### Available skills

- `bootstrap-next-supabase` — Bootstrap a signed-in Next.js + Supabase app shell (magic-link auth, RLS, short-lived M2M JWTs, cache components, CSP, scrubbed Sentry, consent-gated PostHog, versioned legal consent).
- `add-stripe-billing` — Add hosted Stripe Checkout, signed webhooks, refund cancellation, and server-side plan entitlements to an app with signed-in users.
- `ai-chat-with-memory` — Stream a tool-calling LangGraph chat with encrypted checkpoints, hierarchical memory, pgvector retrieval, and PII-masked traces.
- `background-jobs` — Run Dramatiq Redis workers for delayed LLM comments and a separate Azure Functions daily timer for CRM scans and account wipes.
- `account-privacy-ops` — Export decrypted user data, send transactional email, sync CRM contacts, and run scheduled account/data wipes with masked logs.
- `resolve-alert` — Investigate Azure or Better Stack alerts (including incomplete handoffs), correlate live evidence with deployed code, verify a minimal fix, and judge merge vs. human review.
- `search-modules` — Search module frontmatter by keyword via `scripts/search.py` and load the full `requires` dependency closure before building a capability.

## 3. Contribute back after finishing

If you solved something hard-won that is likely to recur across projects, capture it in `$ROOT` before wrapping up. Prefer revising an existing module or skill over creating a duplicate.

- Write a **module** for a single small capability, or a **skill** for a workflow that combines multiple modules.
- **Keep it product-agnostic:** use generic identifiers (`Item`, `app_user`, `example.com`). Never include product names, internal URLs, or secrets.
- **Git hygiene:** work on a new branch inside `$ROOT` (never commit catalog edits to the host repo) and **do not push** unless the human running the session asks you to.

### Authoring rules

There is no automated validator in the repo, so verify these constraints yourself before committing:

- **Module (`$ROOT/modules/<kebab-name>.md`):** At or under 600 lines. Required YAML frontmatter keys (all nine): `name` (lowercase kebab-case matching the filename without `.md`), `title`, `summary`, `stack` (lowercase list), `tags` (lowercase list), `requires` (list of existing module names, or `[]`), `related_skills` (list of existing skill folder names, or `[]`), `status` (`stable` or `draft`), and `updated` (`YYYY-MM-DD`).
- **Skill (`$ROOT/skills/<kebab-name>/SKILL.md`):** Directory name and frontmatter `name` must match `^[a-z0-9]+(-[a-z0-9]+)*$` (1–64 chars). Frontmatter `description` (1–1024 chars) must state what the skill does and when to use it. Keep the body under 500 lines and load modules via `search-modules` rather than copying module setup inline.
