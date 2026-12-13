# Education Tools

**Подготовка уроков, разбор ответов учеников и подбор практики под конкретный пробел.**

Codex · 2026.12.13 · [English](README.en.md)

[Возможности](#features) · [Установка](#install) · [Команды](#commands) · [Вопросы](#faq)

<a name="features"></a>

## Что делает Education Tools

```text
$course-material-creator Составь урок о сложных процентах для новичков.
```

Цель, объяснение, упражнение и проверка.

## Зачем это нужно

Ученик может помнить формулу и ошибаться при выборе базы расчёта. Вместо повторения всего урока проверь ход решения, дай одно упражнение на слабое место и сравни вторую попытку с первой.

## Что входит в комплект

- `course-material-creator`: Проектирует урок, практику и критерии оценки.
- `learning-gap-analyzer`: Разбирает ход решения и подбирает задание на обнаруженный пробел.

## Как это работает

1. Определи наблюдаемый результат урока.
2. Собери практику и критерии проверки.
3. По попытке ученика подбери следующее задание.

<a name="install"></a>

## Установка

Для выборочной установки оставь в команде только нужные строки. Сначала проверь зависимости.

Скопируй в Codex:

```text
Установи из https://github.com/NGerasimoB/education-tools, ветка main:
skills/course-material-creator → $CODEX_HOME/skills/course-material-creator
skills/learning-gap-analyzer → $CODEX_HOME/skills/learning-gap-analyzer
Копируй папки целиком с ресурсами, без .git.
По умолчанию CODEX_HOME = ~/.codex. Сохрани мои правки.
Проверь зависимости и доступность навыков. Сообщи, чего не хватает.
Не запускай рабочие задачи при установке.
```

<details>
<summary><strong>Системные требования и зависимости</strong></summary>

Codex · Windows / macOS / Linux

Для урока укажи тему и аудиторию, для разбора приложи задание и попытку. Дополнительные пакеты не нужны. Исследовательские навыки необязательны.

</details>

<details>
<summary><strong>Ручная установка и настройка</strong></summary>

1. Скачай и распакуй [ZIP](https://github.com/NGerasimoB/education-tools/archive/refs/heads/main.zip) или выполни `git clone --depth 1 https://github.com/NGerasimoB/education-tools.git`.
2. От корня скачанного проекта скопируй одну или все папки целиком. По умолчанию `$CODEX_HOME` указывает на `~/.codex`, на Windows `%USERPROFILE%\.codex`.

| Источник | Путь после установки |
|---|---|
| [skills/course-material-creator](skills/course-material-creator/SKILL.md) | `$CODEX_HOME/skills/course-material-creator/SKILL.md` |
| [skills/learning-gap-analyzer](skills/learning-gap-analyzer/SKILL.md) | `$CODEX_HOME/skills/learning-gap-analyzer/SKILL.md` |

</details>

<details>
<summary><strong>Проверка, обновление и удаление</strong></summary>

- В новом чате Codex набери `$` и выбери установленный навык, например `$course-material-creator`. Попроси описать входные данные без запуска задачи.
- Для обновления скачай свежую версию и замени только выбранную папку, сохранив свои правки.
- Для удаления убери только папку навыка из `skills` и открой новый чат.

</details>

<a name="commands"></a>

## Готовые команды

| Запрос | Результат |
| :--- | :--- |
| `$course-material-creator Раздели раздатку и ключ к заданиям` | Отдельные материалы ученику и преподавателю |
| `$learning-gap-analyzer Сравни две попытки решения` | Что исправлено самостоятельно и где нужна подсказка |
| `$learning-gap-analyzer Ученик сложил проценты за два года. Разбери ошибку.` | Причина ошибки и задание для повторной проверки. |

<a name="faq"></a>

## FAQ

<details>
<summary><strong>Можно проверить готовый урок?</strong></summary>

Да. Приложи условие, критерии и работу ученика.

</details>

<details>
<summary><strong>Как использовать оба навыка вместе?</strong></summary>

Создай задание первым, передай ответ второму, затем верни выявленный пробел в план практики.

</details>

<details>
<summary><strong>История изменений</strong></summary>

2026.12.13 · Первая публикация этой сборки для Codex. Подготовка: NGerasimoB.

</details>

<details>
<summary><strong>Техническая документация</strong></summary>

- [course-material-creator](skills/course-material-creator/SKILL.md)
- [learning-gap-analyzer](skills/learning-gap-analyzer/SKILL.md)

</details>

<details>
<summary><strong>Лицензия и источники</strong></summary>

Travis Neuman · MIT · [Course](skills/course-material-creator/references/sources/course-material-creator.LICENSE) · [Assessment](skills/learning-gap-analyzer/references/sources/learning-gap-analyzer.LICENSE)

</details>

---

Автор сборки: [NGerasimoB](https://github.com/NGerasimoB) · [Другие навыки автора](https://github.com/NGerasimoB?tab=repositories)
