# Education Tools

[Русский](README.md) · Codex · 2026.12.13

Design lessons, assess student work and target learning gaps with practice.

## Examples

> `$course-material-creator` Design a beginner lesson on compound interest.

Objective, explanation, practice and a check.

> `$learning-gap-analyzer` A student added annual rates for two years. Find the gap.

Likely misconception and a follow-up exercise.

## Requirements

Codex · Windows / macOS / Linux

Supply topic and audience for lessons, task and attempt for assessment. No packages required. Research skills are optional.

## Agent prompt

> Install into Codex from https://github.com/NGerasimoB/education-tools, branch main: skills/course-material-creator → $CODEX_HOME/skills/course-material-creator; skills/learning-gap-analyzer → $CODEX_HOME/skills/learning-gap-analyzer. Copy complete folders with resources, exclude .git and preserve local edits. Check dependencies and skill discovery. Report paths and missing components without running a production task.

## Manual setup

1. Download and extract the [ZIP](https://github.com/NGerasimoB/education-tools/archive/refs/heads/main.zip) or run `git clone --depth 1 https://github.com/NGerasimoB/education-tools.git`.
2. From the checkout copy one or all folders in full. The usual `$CODEX_HOME` is `~/.codex` or `%USERPROFILE%\.codex` on Windows.

| Source | Installed file |
|---|---|
| [skills/course-material-creator](skills/course-material-creator/SKILL.md) | `$CODEX_HOME/skills/course-material-creator/SKILL.md` |
| [skills/learning-gap-analyzer](skills/learning-gap-analyzer/SKILL.md) | `$CODEX_HOME/skills/learning-gap-analyzer/SKILL.md` |

## Verify, update and uninstall

- Type `$` in a new Codex chat and select an installed skill such as `$course-material-creator`. Ask for required inputs without running the task.
- Download the latest version and replace only the chosen folder after saving local edits.
- To uninstall remove only that skill folder from `skills` and start a new chat.

## Version and credits

2026.12.13 · First publication of this Codex package. Prepared by NGerasimoB.

Travis Neuman · MIT · [Course](skills/course-material-creator/references/sources/course-material-creator.LICENSE) · [Assessment](skills/learning-gap-analyzer/references/sources/learning-gap-analyzer.LICENSE)
