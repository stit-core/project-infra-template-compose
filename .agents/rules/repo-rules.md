---
name: repo-rules
trigger: always_on
description: "Карта узких правил и скиллов шаблона project-infra-template-compose для агентов (Claude Code, Codex, Antigravity), читающих AGENTS.md и .agents/."
---

# Узкие правила `project-infra-template-compose` (`.claude/rules/` и `.agents/rules/`)

Перед правкой соответствующей области прочитай профильное правило:

| Правило | Когда читать |
|---|---|
| `forward-only.md` | любая правка `CLAUDE.md`, `README.md`, `docs/**`, скиллов, правил и планов; удаление старых решений без хвостов |
| `make-first.md` | вызов любых операций через `make <verb>`, исключения `docker` и диагностика по SSH |
| `multi-env.md` | `.env*`, `compose/*.yml`, онбординг сред и профили `COMPOSE_PROFILES` |
| `compose-and-services.md` | добавление и правка сервисов в `compose/*.yml`, обязательные `mem_limit`, проверка живого рантайма и логов |
| `traefik-routing.md` | маршруты, сабдомены, один origin кабинета и цепочки middleware в `configs/traefik/` и `compose/*.yml` |
| `secrets-and-env.md` | секреты в `.env` на VPS, `.env.example`, форма строк `preflight-env.sh`, рендер `*.tpl` |
| `ansible-style.md` | роли и плейбуки в `ansible/` (`zram` `zstd`, SSH hardening, Docker, онбординг) |
| `env-local.md` | локальный `.env.local` рабочей станции оператора (чтение/правка агентом запрещены) |

Все правила и скиллы репозитория подключены симлинками в `.agents/rules/` и `.agents/skills/` (на
`.claude/rules/` и `.claude/skills/`). Ролевые субагенты (`explorer.md`, `reviewer.md`) лежат в `.claude/agents/`.
