# Навыки OneScript

Навыки помогают создавать пакеты [OneScript](https://oscript.io/learn/), писать тесты и разрабатывать консольные приложения и HTTP-сервисы.

## Установка

Запустите команду в корне проекта. Выберите нужные навыки и агентов.

```sh
npx skills add yellow-hammer/skills-onescript
```

Для [Skills CLI](https://github.com/vercel-labs/skills) нужны Git и Node.js 22.20 или новее. Cursor и Codex используют одну папку `.agents/skills/`. При выборе Claude Code утилита по умолчанию создаёт в `.claude/skills/` символические ссылки на оригиналы.

## Что входит в набор

Skills CLI устанавливает только навыки. В [правилах](rules/) собраны короткие проверки для отдельных файлов.

| Навык | Для каких задач | Правила |
| --- | --- | --- |
| [onescript](skills/onescript/SKILL.md) | Структура пакета, `packagedef`, opm и `#Использовать` | [Оформление кода](rules/os-code-style.mdc), [Совместимость](rules/os-pitfalls.mdc), [Манифест](rules/os-package.mdc) |
| [onescript-tests](skills/onescript-tests/SKILL.md) | Тесты OneUnit и поддержка существующих наборов на 1testrunner | [Тестовые модули](rules/os-tests.mdc) |
| [autumn](skills/autumn/SKILL.md) | Компоненты и внедрение зависимостей в [Autumn](https://autumn-library.github.io/) | — |
| [autumn-cli](skills/autumn-cli/SKILL.md) | Консольные команды, подкоманды и аргументы | — |
| [winow](skills/winow/SKILL.md) | HTTP-маршруты и контроллеры Winow | — |

[Особенности платформы и типичные ошибки](skills/onescript/pitfalls.md)

## Лицензия

MIT, см. [LICENSE](LICENSE).
