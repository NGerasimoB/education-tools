# Education Tools

[English](README.en.md) · Codex · 2026.12.13

Подготовка уроков, разбор ответов учеников и подбор практики под конкретный пробел.

## Примеры

> `$course-material-creator` Составь урок о сложных процентах для новичков.

Цель, объяснение, упражнение и проверка.

> `$learning-gap-analyzer` Ученик сложил проценты за два года. Разбери ошибку.

Причина ошибки и задание для повторной проверки.

## Что потребуется

Codex · Windows / macOS / Linux

Для урока укажи тему и аудиторию, для разбора приложи задание и попытку. Дополнительные пакеты не нужны. Исследовательские навыки необязательны.

## Команда для ИИ-агента

> Установи в Codex из https://github.com/NGerasimoB/education-tools, ветка main: skills/course-material-creator → $CODEX_HOME/skills/course-material-creator; skills/learning-gap-analyzer → $CODEX_HOME/skills/learning-gap-analyzer. Копируй папки целиком с ресурсами без .git, сохрани местные правки. Проверь зависимости и доступность навыков в Codex. Покажи пути и недостающие компоненты, не запускай рабочую задачу.

## Ручная установка

1. Скачай и распакуй [ZIP](https://github.com/NGerasimoB/education-tools/archive/refs/heads/main.zip) или выполни `git clone --depth 1 https://github.com/NGerasimoB/education-tools.git`.
2. От корня скачанного проекта скопируй одну или все папки целиком. Путь `$CODEX_HOME` обычно равен `~/.codex`, на Windows `%USERPROFILE%\.codex`.

| Источник | Путь после установки |
|---|---|
| [skills/course-material-creator](skills/course-material-creator/SKILL.md) | `$CODEX_HOME/skills/course-material-creator/SKILL.md` |
| [skills/learning-gap-analyzer](skills/learning-gap-analyzer/SKILL.md) | `$CODEX_HOME/skills/learning-gap-analyzer/SKILL.md` |

## Проверка, обновление и удаление

- В новом чате Codex набери `$` и выбери установленный навык, например `$course-material-creator`. Попроси описать входные данные без запуска задачи.
- Для обновления скачай свежую версию и замени только выбранную папку, сохранив свои правки.
- Для удаления убери только папку навыка из `skills` и открой новый чат.

## Версия и авторство

2026.12.13 · Первая публикация этой сборки для Codex. Подготовка: NGerasimoB.

Travis Neuman · MIT · [Course](skills/course-material-creator/references/sources/course-material-creator.LICENSE) · [Assessment](skills/learning-gap-analyzer/references/sources/learning-gap-analyzer.LICENSE)
