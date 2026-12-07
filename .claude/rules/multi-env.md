---
name: multi-env
description: "Проектная сторона multi-env контракта — один VPS на среду со своим .env, таблица профилей COMPOSE_PROFILES и порядок их активации. Грузится при работе с .env*, compose/*.yml и ansible-онбордингом."
paths:
  - ".env*"
  - "compose/*.yml"
  - "ansible/roles/stit-onboard/**"
---

# Multi-environment

Каждая среда проекта (`dev`, `staging`, `prod`) разворачивается на **отдельном физическом VPS** из
одного репозитория `<org>/infra`, со своим значением `ENV` и собственным файлом `.env`. Среда не
конвертируется на месте: добавление среды — это подготовка нового сервера через `/bootstrap-vps`.

Механика хранения секретов, строгая форма строк `.env`, рендер `*.tpl` и ротация описаны в
`.claude/rules/secrets-and-env.md`.

## Базовый стек (всегда включён)

На новом VPS достаточно сгенерировать базовый `.env` и выкатить стек:

```bash
make new-env   # PROJECT_NAME, ENV, DOMAIN, ACME_EMAIL (+ ROBOTS_POLICY по ENV, HOST_ROLE=all)
make ship      # поднимает traefik + crowdsec + landing
```

Ключ `CROWDSEC_BOUNCER_API_KEY` регистрируется автоматически при первом старте. Остальные сервисы
закрыты профилями `compose` и не запускаются, пока оператор не заполнит их переменные в `.env` и не
добавит профиль в `COMPOSE_PROFILES`.

## Профили `COMPOSE_PROFILES`

| Профиль | Сервисы | Что заполнить в `.env` (по `.env.example`) |
|---|---|---|
| *(всегда включён)* | `traefik`, `crowdsec`, `landing` | identity (`PROJECT_NAME`, `ENV`, `DOMAIN`) и `ACME_*` |
| `postgres` | `postgres` | `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` |
| `storage` | `minio`, `minio-init`, `backup` | `MINIO_*`, `APP_S3_*`, `BACKUP_S3_*`, `RESTIC_*`, `BACKUP_AWS_*` (на одном хосте требует `postgres`) |
| `backend` | `backend`, `backend-migrate`, `nats` | `JWT_SECRET`, `AUDIT_RETENTION_DAYS`, `BACKEND_TAG` (требует `postgres`) |
| `frontend` | `frontend` (кабинет на `app.${DOMAIN}`) | `FRONTEND_TAG` (`FRONTEND_SENTRY_DSN` — по желанию; API кабинета требует `backend`) |
| `site` | `site` (сайт на `${DOMAIN}`) | `SITE_TAG`, `ROBOTS_POLICY`, `SITE_FORM_*`, `SITE_SMTP_URL`; на не-прод — замок `STAGING_BASIC_AUTH_USERS` |

При использовании внешнего реестра образов дополнительно задаётся `REGISTRY_HOST` (по умолчанию `git.stit.tech`).

## Порядок активации профилей

1. Оператор переносит секцию профиля из `.env.example` в `.env` на VPS, генерирует секреты
   (`openssl rand`) и добавляет имя профиля в `COMPOSE_PROFILES`.
2. **Движки (`postgres`, `storage`)** поднимаются командой `make ship` (или `make deploy` на VPS).
3. **Сервисы кода (`backend`, `frontend`, `site`)** включаются первым тегом сразу после добавления
   профиля в `COMPOSE_PROFILES`: `make bump SVC=<svc> TAG=vX.Y.Z` (предварительно на VPS нужен
   `docker login` в `REGISTRY_HOST`), после чего для сайта и кабинета выполняется приёмка
   `make accept SVC=site|frontend` и проверяются логи `make logs SVC=<svc>`. Полный чеклист первого
   релиза (DNS, замок не-прод среды, порядок `backend` → `frontend`) — в
   `docs/reference/ecosystem.md § Handoff-блок релиза`.
