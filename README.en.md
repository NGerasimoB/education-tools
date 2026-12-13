# Education Tools

**Design lessons, assess student work and target learning gaps with practice.**

Codex · 2026.12.13 · [Русский](README.md)

[Features](#features) · [Install](#install) · [Commands](#commands) · [FAQ](#faq)

<a name="features"></a>

## What Education Tools does

```text
$course-material-creator Design a beginner lesson on compound interest.
```

Objective, explanation, practice and a check.

## Why use it

A student may recall the formula but apply it to the wrong base. Review the reasoning, assign one focused exercise and compare attempts instead of repeating the whole lesson.

## Inside the kit

- `course-material-creator`: Designs lessons, exercises and assessment criteria.
- `learning-gap-analyzer`: Examines the reasoning and designs a follow-up exercise.

## How it works

1. Define an observable learning outcome.
2. Build practice and assessment criteria.
3. Use the attempt to select the next exercise.

<a name="install"></a>

## Installation

To install a subset, keep only the required mappings after checking dependencies.

Paste into Codex:

```text
Install from https://github.com/NGerasimoB/education-tools, branch main:
skills/course-material-creator → $CODEX_HOME/skills/course-material-creator
skills/learning-gap-analyzer → $CODEX_HOME/skills/learning-gap-analyzer
Copy the folders with resources, excluding .git.
CODEX_HOME defaults to ~/.codex. Preserve local edits.
Check dependencies and skill discovery. Report missing components.
Do not run production tasks during setup.
```

<details>
<summary><strong>Requirements and dependencies</strong></summary>

Codex · Windows / macOS / Linux

Supply topic and audience for lessons, task and attempt for assessment. No packages required. Research skills are optional.

</details>

<details>
<summary><strong>Manual installation and setup</strong></summary>

1. Download and extract the [ZIP](https://github.com/NGerasimoB/education-tools/archive/refs/heads/main.zip) or run `git clone --depth 1 https://github.com/NGerasimoB/education-tools.git`.
2. From the checkout copy one or all folders in full. The usual `$CODEX_HOME` is `~/.codex` or `%USERPROFILE%\.codex` on Windows.

| Source | Installed file |
|---|---|
| [skills/course-material-creator](skills/course-material-creator/SKILL.md) | `$CODEX_HOME/skills/course-material-creator/SKILL.md` |
| [skills/learning-gap-analyzer](skills/learning-gap-analyzer/SKILL.md) | `$CODEX_HOME/skills/learning-gap-analyzer/SKILL.md` |

</details>

<details>
<summary><strong>Verification, updates and removal</strong></summary>

- Type `$` in a new Codex chat and select an installed skill such as `$course-material-creator`. Ask for required inputs without running the task.
- Download the latest version and replace only the chosen folder after saving local edits.
- To uninstall remove only that skill folder from `skills` and start a new chat.

</details>

<a name="commands"></a>

## Commands

| Request | Result |
| :--- | :--- |
| `$course-material-creator Separate the worksheet from the answer key` | Student and teacher materials |
| `$learning-gap-analyzer Compare these two attempts` | Independent corrections and remaining gaps |
| `$learning-gap-analyzer A student added annual rates for two years. Find the gap.` | Likely misconception and a follow-up exercise. |

<a name="faq"></a>

## FAQ

<details>
<summary><strong>Can I assess an existing exercise?</strong></summary>

Yes. Supply the task, criteria and submission.

</details>

<details>
<summary><strong>How do the two skills work together?</strong></summary>

Design the exercise with the first, assess the response with the second, then feed the identified gap back into practice.

</details>

<details>
<summary><strong>Change history</strong></summary>

2026.12.13 · First publication of this Codex package. Prepared by NGerasimoB.

</details>

<details>
<summary><strong>Technical documentation</strong></summary>

- [course-material-creator](skills/course-material-creator/SKILL.md)
- [learning-gap-analyzer](skills/learning-gap-analyzer/SKILL.md)

</details>

<details>
<summary><strong>License and sources</strong></summary>

Travis Neuman · MIT · [Course](skills/course-material-creator/references/sources/course-material-creator.LICENSE) · [Assessment](skills/learning-gap-analyzer/references/sources/learning-gap-analyzer.LICENSE)

</details>

---

Package by [NGerasimoB](https://github.com/NGerasimoB) · [More skills](https://github.com/NGerasimoB?tab=repositories)
