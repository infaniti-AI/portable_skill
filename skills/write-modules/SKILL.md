---
name: write-modules
description: Distill hard-won, reusable lessons from a finished project into portable_skill modules. Use this during retrospective or wrap-up after shipping work — search the catalog first, then update an existing module or create a new one with the repo's frontmatter schema, product-agnostic wording, and clean requires links.
---

# Write modules

Use this skill after a project (or a substantial feature) is done. Capture reusable technical knowledge in `modules/`. Do not invent product-specific runbooks; distill patterns other projects can reuse.

## 1. Find the clone

Resolve `$ROOT` the same way as `search-modules`:

1. `PORTABLE_SKILL_DIR` if set and present
2. Else `~/portable_skill` if present
3. Else `git clone https://github.com/infaniti-AI/portable_skill ~/portable_skill`

Work on a new branch inside `$ROOT`. Do not commit catalog edits into a host application repo.

## 2. Search before writing

Run `search-modules` with keywords for the lesson (capability, stack, failure mode):

```bash
python3 "$ROOT/skills/search-modules/scripts/search.py" <keywords>
```

Then decide:

| Outcome | Action |
| --- | --- |
| A module already covers the same capability | Update that file. Prefer revising over duplicating. |
| Coverage is adjacent but the lesson is distinct | Add a focused new module and link it via `requires` / related text. |
| Nothing matches | Create a new module under `$ROOT/modules/<kebab-name>.md`. |

Read every candidate in full before editing so you do not fork an existing pattern under a new name.

## 3. Frontmatter schema (required)

Every module file needs YAML frontmatter with all nine keys. `name` must match the filename without `.md`.

```yaml
---
name: example-capability
title: Short human title
summary: One or two sentences — what it does and when to use it.
stack: [nextjs, django]
tags: [auth, security]
requires: [other-module]
related_skills: []
status: draft
updated: YYYY-MM-DD
---
```

Conventions:

- `name`: lowercase kebab-case; same as the file stem
- `title`: concise, concrete
- `summary`: capability + trigger ("Use this when…")
- `stack` / `tags`: lowercase lists
- `requires`: names of existing modules this one depends on, or `[]`. Only list modules that exist under `modules/`
- `related_skills`: existing skill folder names under `skills/`, or `[]`. Today that is only `search-modules` or `write-modules` when a pointer helps; otherwise `[]`
- `status`: `stable` or `draft`
- `updated`: `YYYY-MM-DD` (set to today on every meaningful edit)

Keep the body under about 600 lines. Prefer Architecture / Environment / Setup / Failure prevention / Tests / Checklist-style sections when they fit; omit empty ones.

## 4. Distill the lesson

From the finished project, extract only what another team would need again:

1. Architecture and data flow (who calls whom; which role holds which secret)
2. Concrete env var names, schema shapes, and setup order
3. Failure modes you hit and how to prevent them
4. A short checklist and the tests that prove the path

Strip company names, product names, internal URLs, customer data, and secrets. Use generic identifiers (`Item`, `app_user`, `example.com`). Mark uncertain vendor claims with `> NOTE: unverified` rather than guessing.

## 5. Cross-references

After the draft:

1. Ensure every `requires` entry names a real module file.
2. If this module is a prerequisite for others, update those modules' `requires` (and body links) in the same change when the dependency is real.
3. Do not leave dangling skill names. Workflow skills were removed from this repo; keep `related_skills` empty unless pointing at `search-modules` or `write-modules`.
4. Re-run search for the new keywords and confirm the module ranks among the expected hits:

```bash
python3 "$ROOT/skills/search-modules/scripts/search.py" <keywords from summary/tags>
```

## 6. Done when

- [ ] Searched first; updated an existing module when one already fit
- [ ] All nine frontmatter keys present; `name` matches filename
- [ ] `requires` / `related_skills` only reference existing modules/skills
- [ ] Product-agnostic: no secrets, no company/product identifiers
- [ ] Body is focused and checklist-backed
- [ ] Search returns the module for its own keywords
