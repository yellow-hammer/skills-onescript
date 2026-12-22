# Навыки OneScript

Навыки помогают создавать пакеты [OneScript](https://oscript.io/learn/), писать тесты и разрабатывать консольные приложения и HTTP-сервисы.

## Установка навыков

Запустите команду в корне проекта. Выберите нужные навыки и агентов.

```sh
npx skills add yellow-hammer/skills-onescript
```

Для [Skills CLI](https://github.com/vercel-labs/skills) нужны Git и Node.js 22.20 или новее. Cursor и Codex используют одну папку `.agents/skills/`. При выборе Claude Code утилита по умолчанию создаёт в `.claude/skills/` символические ссылки на оригиналы.

## Правила для файлов

Skills CLI устанавливает только навыки. Для [правил Cursor](https://cursor.com/docs/context/rules) скопируйте нужные файлы `.mdc` из [rules/](rules/) в `.cursor/rules/` проекта. Сохраните заголовки с масками.

Правила задают требования к правке файлов независимо от вызова навыка. Например, к `tests/Расчёт.os` относятся правила оформления, совместимости и тестирования. Навык `onescript-tests` помогает выбрать раннер, выполнить тест и проверить отчёт.

## Состав набора

| Навык | Для каких задач | Правила |
| --- | --- | --- |
| [onescript](skills/onescript/SKILL.md) | Структура пакета, `packagedef`, opm и `#Использовать` | [Оформление кода](rules/os-code-style.mdc), [Совместимость](rules/os-pitfalls.mdc), [Манифест](rules/os-package.mdc) |
| [onescript-tests](skills/onescript-tests/SKILL.md) | Тесты OneUnit и 1testrunner, совместный запуск со сценариями 1bdd | [Тестовые модули](rules/os-tests.mdc) |
| [autumn](skills/autumn/SKILL.md) | Компоненты и внедрение зависимостей в [Autumn](https://autumn-library.github.io/) | — |
| [autumn-cli](skills/autumn-cli/SKILL.md) | Консольные команды, подкоманды и аргументы | — |
| [winow](skills/winow/SKILL.md) | HTTP-маршруты и контроллеры Winow | — |

[Особенности платформы и типичные ошибки](skills/onescript/pitfalls.md)

## Лицензия

MIT, см. [LICENSE](LICENSE).
