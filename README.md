# agent_skills

John's personal skills for Claude Code and Codex. Each directory under `skills/` is one skill: a `SKILL.md` with `name` and `description` frontmatter, plus any files it needs.

| Skill | Does |
|---|---|
| `plainly` | Rewrites the last reply, a file's comments, a commit message, an issue, or a document in plain language, ISO 24495-1, then checks actors, buried actions, positive form, concrete words, clutter, related words, flow and unity. It reads Strunk's The Elements of Style, in `skills/plainly/references/elements-of-style.md`, only when a check gives no clear answer. Its cold read of commit messages and explanations is off. The procedure is in `skills/plainly/references/cold-read.md`. |
| `new-python-project` | Scaffolds a Python project: uv with the uv_build backend, ruff configured in `pyproject.toml`, bca thresholds in `bca.toml`, a justfile `check` recipe, prek hooks that lint on every commit, and a `just audit` vulnerability scan with pysentry. |

## Prerequisites

- `just` 1.56 or later. The justfile sets the Windows shell with an attribute that older versions reject.
- `shellcheck`, for the check.
- For `new-python-project`: `uv`, `prek`, and `bca`, installed with `cargo install big-code-analysis-cli`. The finished scaffold is ordinary [johns-way](https://github.com/johnoshea/johns-way) work, so that plugin is expected too.

## Install

    just install

This links each skill into `~/.claude/skills/<name>` for Claude Code and `~/.agents/skills/<name>` for Codex. Both hosts follow the links, so an edit here applies at once. Claude Code invokes a skill as `/<name>` and Codex as `$<name>`. Run `just install` again after adding a skill.

On Windows, `just install` runs in PowerShell and makes each link a junction under `%USERPROFILE%`. A normal terminal can create a junction, without Developer Mode or administrator rights. `just check` needs `sh`, so run it on macOS or Linux.

## Adding a skill

1. Create `skills/<name>/SKILL.md`. The frontmatter `name` must equal the directory name.
2. If the skill runs only when asked for by name, set `disable-model-invocation: true` in the frontmatter and add `agents/openai.yaml` with `policy.allow_implicit_invocation: false`. The first is Claude Code's rule, the second is Codex's.
3. `just check`, then `just install`.

## Check

    just check

Runs shellcheck over `bin/` and `bin/check-skills`, which checks each skill's frontmatter, its line count, and that an explicit-only skill has the setting for both hosts.
