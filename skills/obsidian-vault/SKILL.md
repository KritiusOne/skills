---
name: obsidian-vault
description: >
  Manage notes in an Obsidian vault (plain-markdown folder) following a fixed structure:
  knowledge/ notes, tasks/ with timestamp+slug naming, an optional templates/ override, and a
  _scripts/new_task.py helper that carries its own default task template.
  Trigger: When creating, naming, or organizing notes/tasks in an Obsidian vault; writing task or
  knowledge frontmatter; customizing a vault's task template; wiring [[wiki]] or ./relative.md links;
  or bootstrapping a vault's script.
  NOT for Obsidian plugin development (TypeScript API), Dataview/Templater query authoring, the Local REST
  API plugin, the obsidian:// URI scheme, or any vault that is open and must be driven through the running app.
allowed-tools: Bash(python:*)
license: Apache-2.0
metadata:
  author: KritiusOne
  version: "1.1"
---

## When to Use

- Creating a new task or knowledge note in a vault that follows this structure.
- You need deterministic naming + complete frontmatter without hand-typing it.
- Customizing the task shape for one vault (create `templates/task.md` — it wins over the default).
- Normalizing or wiring links between notes (`[[wiki]]` or `./relative.md`).
- Bootstrapping `_scripts/new_task.py` into a fresh vault.

## Core Principle

**An Obsidian vault is a plain folder of markdown files.** `.obsidian/` is only UI config —
Obsidian does NOT need to be open. Manipulate the vault with file tools or a script, never via a
plugin/CLI dependency. The helper script handles the mechanical work (timestamp, slug, frontmatter)
so the agent stops hand-writing it (and stops introducing placeholder bugs like `estado: status`).

The script is **self-contained**: it carries its own default task template inline and resolves every
path from its own location. It never reaches back into this skill's directory — a vault must keep
working after the skill is uninstalled, moved, or installed at a different path on someone else's machine.

## Vault Structure

```
vault/
├── 00_Index.md            # MOC / index — links to knowledge + tracks objetivos
├── pendings.md            # tracker: "P<n> | <Area> | <ESTADO>" + links to tasks
├── knowledge/             # architecture / module design notes (NN_PascalCase_Con_Guiones.md)
├── tasks/                 # operational tasks — naming: <YYYYMMDDHHmm>-<slug>.md
├── templates/             # OPTIONAL — task.md overrides the script's default; knowledge.md
└── _scripts/
    └── new_task.py        # task generator (stdlib only, headless, default template embedded)
```

`templates/` is opt-in. A vault with no `templates/task.md` still creates tasks — the script falls
back to its embedded default. The folder only exists once someone customizes.

## Critical Patterns

**1. Tasks are created with the script, never by hand.** Hand-writing frontmatter is how
`estado: status` placeholders and naming drift get in. Run the helper:

```bash
python _scripts/new_task.py "Título de la task" --prioridad P2 --area Legal --tags "crm,bug"
```

It computes the timestamp, slugifies the title (ascii, no accents), writes
`tasks/<YYYYMMDDHHmm>-<slug>.md`, and prints the path.

**2. The vault's `templates/task.md` wins; the script's embedded default is the fallback.**
To customize a vault, create `templates/task.md` — copy [assets/task.md](assets/task.md) as the
starting point and edit the body. No flag, no config: presence of the file IS the choice.

Placeholders the script fills: `{{title}}`, `{{created}}`, `{{prioridad}}`, `{{estado}}`, `{{area}}`,
`{{tags}}`. Substitution is best-effort — a placeholder the template omits is simply not written, and
an unknown `{{foo}}` is left verbatim in the output. **The script does not validate the result**, so a
custom template that drops a frontmatter key silently produces tasks that `pendings.md` and any future
query cannot see. Customize the body freely; keep the frontmatter block of pattern 3 intact.

**3. Task frontmatter is the canonical schema — no other shape, whatever the template.**

```yaml
---
title: "<título humano>"
created: 2026-06-23T14:30      # ISO datetime, set by the script
prioridad: P3                 # P1 | P2 | P3
estado: TODO                  # TODO | IN_PROGRESS | BLOCKED | WAITING | DONE
area: Development              # Development | DevOps | Legal | RRHH | TI | Ventas | Admin
tags: []
# limite: 2026-06-30          # optional deadline
# parent: "[[<task>]]"        # optional, for subtasks
---
```

**4. Filenames carry BOTH timestamp and slug.** `<YYYYMMDDHHmm>-<slug>.md` → native chronological
sort + readable slug. The same timestamp also lives in `created`. Never rename a task to a bare slug.

**5. Links: pick the right style.**
- Between notes anywhere in the vault → `[[<filename-without-ext>]]` (wiki-links resolve by basename,
  so moving a note between folders does NOT break them).
- Inside a task's `## Subtareas` / `## Relacionadas` → `[Texto](./<timestamp>-slug.md)` relative links.
- If you rename a note, rewrite every reference to it (longest-match first to avoid partial replaces).

**6. Knowledge notes are manual and numbered.** `knowledge/NN_PascalCase_Con_Guiones.md`, using
[assets/knowledge.md](assets/knowledge.md) (or `templates/knowledge.md` if the vault has one) as the
shape. They are rare and curated — no script, no fallback logic.

**7. `pendings.md` is the human triage view.** Format `P<n> | <Area> | <ESTADO>` with links to tasks.
Keep its `<ESTADO>` label consistent with each task's `estado` frontmatter.

## Commands

```bash
# Create a task (most common operation)
python _scripts/new_task.py "Arreglar login que no persiste sesión" --prioridad P1 --area Development --tags "auth,bug"

# Defaults: --prioridad P3  --estado TODO  --area Development  --tags ""
python _scripts/new_task.py "Documentar el módulo de ventas"

# Bootstrap a fresh vault: ONE file. The default template rides inside the script.
#   assets/new_task.py -> _scripts/new_task.py

# Customize this vault's task shape (optional, do it only when the default doesn't fit)
#   assets/task.md -> templates/task.md   # then edit the body; the script picks it up automatically
```

## Resources

| Resource | Type | Scope |
|----------|------|-------|
| `python` interpreter | Shell | `Bash(python:*)` — runs the stdlib-only helper, no other binaries |
| Vault markdown files (`tasks/`, `templates/`, `knowledge/`) | File | Read/write under the vault root only |
| `templates/task.md` | File | Optional read-only override consumed by `new_task.py`; absent → embedded default |
| Network | — | None. No plugin, no REST API, no `obsidian://`; works fully offline |
| Secrets | — | None |

## Bootstrap Assets

- **Helper**: [assets/new_task.py](assets/new_task.py) — copy to `_scripts/` at the vault root. This
  is the only file a vault needs; its `DEFAULT_TEMPLATE` constant is the built-in task shape.
- **Reference templates**: [assets/task.md](assets/task.md) mirrors that constant — copy it to
  `templates/task.md` only to customize a vault. [assets/knowledge.md](assets/knowledge.md) is the
  shape for hand-written knowledge notes.
- Keep `assets/task.md` and the script's `DEFAULT_TEMPLATE` in sync when either changes.
