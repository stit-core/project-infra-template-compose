# Документация

Карта документации репозитория по ролям и точкам правды.

## Потребителю шаблона
- [getting-started.md](getting-started.md) — маршрут от форка до работающего проектного VPS:
  доступ к реестру образов → подготовка VPS (`zram` `zstd`, SSH hardening, Docker) → первый деплой →
  активация профилей → `/init-project` и `/de-template`. **[META]** — удаляется при де-темплейтизации.

## Разработчику шаблона и сопровождающему форк
- [contributing.md](contributing.md) — устройство мультиагентной обвязки (`.claude/` и `.agents/`:
  правила, скиллы, субагенты, запреты `settings.json`), детерминированные гейты и обновление форков
  через `make template-update` (`/upgrade`). **[META]**.

## Справочник и каноны (остаются в проекте)
- [reference/architecture.md](reference/architecture.md) — слои стека, сети, тома, поток секретов,
  флоу деплоя, смоук и опциональный multi-host split.
- [reference/ecosystem.md](reference/ecosystem.md) — канон экосистемы `stit-core`: карта репо,
  операционный флоу от корня до кода, инженерная дотошность и гигиена, поиск соседних репо, чтение
  из `<org>/strategy`, контракт сервис-репо ↔ хаб и разбор блока `INFRA HANDOFF`.
- [reference/project-root.md](reference/project-root.md) — канон корня проекта `~/git/<org>/` из
  `harness-template`: структура, работа сессии корня во вложенных папках, синк с шаблонами, образцы
  `.claude/settings.json` и `.gitignore`.
- [reference/runbook.md](reference/runbook.md) — диагностика сигналов смоука и приёмки, откат
  миграций, контроль чистоты логов и аварийное восстановление из `restic`.

## Проектный источник истины по инфре
- [project/README.md](project/README.md) — контракт артефактов `docs/project/` (`stack.md` с картой
  сервисов и паспорта сервисов `services/<name>.md`), вход для `/init-project` и `/de-template`.
- Продуктовый контекст (`vision.md`, `surface.md`, сервисы и ИТ-периметр) хранится в соседней рабочей
  копии `<org>/strategy` (`business-strategy-template`) и читается только на чтение (`reference/ecosystem.md`).

Точка входа для ИИ-агентов (`Claude Code, Codex, Antigravity`) — корневой `CLAUDE.md` (`AGENTS.md`),
ведущий скилл сессии — `/smartdev`.
