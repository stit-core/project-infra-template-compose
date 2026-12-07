# project-infra-template-compose

Шаблон проектной инфраструктуры и операционного хаба стандарта `stit-core`: декларативный стек
Docker Compose одного VPS на среду (Traefik v3 + CrowdSec, Postgres 17, Silo S3, restic-бэкап,
Go-бэкенд с NATS JetStream, React-кабинет и Astro-сайт). ИИ-агенты (`Claude Code, Codex,
Antigravity`) ведут форк `<org>/infra` через обвязку скиллов и правил, строгий гейт `make check`,
дотошную проверку живого рантайма и чистую ресурсную дисциплину.

[![License](https://img.shields.io/badge/license-Apache--2.0-2563eb)](LICENSE)
[![Часть stit](https://img.shields.io/badge/stit-открытые_шаблоны-6366f1)](https://github.com/stit-core)
[![Version](https://img.shields.io/badge/version-0.1.0-0ea5e9)](.template/version)
[![Edge](https://img.shields.io/badge/edge-Traefik_v3_%2B_CrowdSec-22c55e)](#что-внутри)

> Разработка ведётся в Gitea (`git.stit.tech/stit-core/project-infra-template-compose`), публичное зеркало — [github.com/stit-core/project-infra-template-compose](https://github.com/stit-core/project-infra-template-compose). Сводная карта стандарта — в [профиле stit-core](https://github.com/stit-core).

## Место в проекте и процесс

Проект стандарта `stit-core` живёт в единой папке `~/git/<org>/`, развёрнутой из шаблона корня
[`harness-template`](https://github.com/stit-core/harness-template): все репозитории организации
лежат внутри вложенными папками, а работа ведётся из корня одной сессией агента по карте
`CLAUDE.md` (`AGENTS.md`, канон — [`docs/reference/project-root.md`](docs/reference/project-root.md)).
До написания кода продукт, дизайн-система, макеты, FSD-карта, домены и ИТ-периметр проектируются в
`strategy/` (форк [`business-strategy-template`](https://github.com/stit-core/business-strategy-template)).

```text
~/git/<org>/                        корень проекта (<org>/harness): CLAUDE.md / AGENTS.md, .claude/, .agents/, local/
├─ strategy/                        design-time источник истины: продукт, облик, макеты, FSD-карта, домены
├─ infra/   ← вы здесь              хаб проекта и рантайм VPS: сквозные программы, выкатка (make bump), приёмка
├─ backend/ frontend/ site/ <bot>/  выпуск образа своим /release в реестр → выкатка через хаб infra/
└─ mobile/                          выпуск приложения в магазины своим /release
```

Форк `<org>/infra` решает две задачи: читает `vision.md`, `surface.md`, сервисы и ИТ-периметр из
`../strategy`, чтобы развернуть стек сервера под продукт, и служит **хабом** проекта — ведёт
программы сквозных задач по репозиториям, разбирает блоки `=== INFRA HANDOFF ===` соседних релизов,
выкатывает образы (`make bump`) и проводит машинную приёмку (`make accept`).

В этом репозитории хранится полный канон экосистемы
[`docs/reference/ecosystem.md`](docs/reference/ecosystem.md), связывающий шаблоны сервисов
([`go-backend-template`](https://github.com/stit-core/go-backend-template),
[`spa-frontend-template`](https://github.com/stit-core/spa-frontend-template),
[`seo-frontend-template`](https://github.com/stit-core/seo-frontend-template),
[`telegram-bot-template`](https://github.com/stit-core/telegram-bot-template),
[`mobile-template`](https://github.com/stit-core/mobile-template)), общие библиотеки китов
([`golibinfra`](https://github.com/stit-core/golibinfra),
[`pylibinfra`](https://github.com/stit-core/pylibinfra)) и эталонное приложение методов
[`stit-core-app`](https://github.com/stit-core-app).

## Что внутри

| Слой | Состав | Активация |
|---|---|---|
| **Edge** | Traefik v3 + CrowdSec — TLS Let's Encrypt (HTTP-01), WAF, журнал доступа, белые списки поисковых и ИИ-ботов | всегда включён |
| **Landing** | лёгкая заглушка корня `${DOMAIN}` для выпуска сертификата до первого релиза сайта | всегда включён |
| **DB** | PostgreSQL 17 с преднастроенным `postgresql.conf` под малый VPS | профиль `postgres` |
| **Storage** | Silo (сопровождаемый форк MinIO: S3 API и Console) + одноразовый `minio-init` | профиль `storage` |
| **Backup** | `restic` + `pg_dumpall` + `crond`, ежедневные зашифрованные снапшоты во внешний S3 | профиль `storage` |
| **App & Bus** | Go-бэкенд из `REGISTRY_HOST`, init-контейнер миграций `backend-migrate`, шина NATS с JetStream | профиль `backend` |
| **Cabinet** | кабинет `<org>/frontend` на `app.${DOMAIN}` (rootless, `read_only`), `/api` на тот же бэкенд (один origin) | профиль `frontend` |
| **Site** | индексируемый сайт `<org>/site` на `${DOMAIN}` (`www` → 301 на корень), лимиты формы, замок не-прод сред | профиль `site` |

**Инженерные гарантии и ресурсная гигиена:**

- **Никаких ручных правок мимо Git:** вся топология декларативна в `compose/*.yml` и `configs/*.tpl`,
  ручные SSH-хотфиксы отслеживаемых файлов на сервере запрещены.
- **Один `.env` на среду = один физический VPS:** все секреты, параметры среды и теги образов
  (`<SVC>_TAG`) живут только в `.env` на сервере (`chmod 600`, вне Git).
- **Ресурсная дисциплина:** базовый плейбук настраивает на VPS сжатый swap `zram` (`zstd`), а у
  каждого контейнера в `compose/*.yml` задан явный потолок памяти `mem_limit`.
- **Проверка реального рантайма:** статический гейт собирает полную модель Compose без живого
  сервера, а после выкатки серверный смоук (`make status`), машинная приёмка (`make accept`) и
  проверка логов без тихих `WARN`/`ERROR` подтверждают живой контур за edge.

**Основные скиллы обвязки (`.claude/skills/` и `.agents/skills/`):**

| Скилл | Назначение |
|---|---|
| `/smartdev` | точка входа сессии: сводка `make status`, выбор режима и ведение по петле `RED → GREEN` |
| `/init-project` | оркестратор первичной привязки форка к продукту из `../strategy` |
| `/stack-deep-dive`, `/service-deep-dive` | проектирование карты сервисов `docs/project/stack.md` и паспортов `docs/project/services/*.md` |
| `/de-template` | очистка шаблонной меты, вывод `COMPOSE_PROFILES` и удаление неиспользуемых фрагментов |
| `/bootstrap-vps` | подготовка чистого VPS через Ansible (`zram` `zstd`, SSH hardening, Docker, deploy-key) |
| `/plan`, `/triage` | планирование задач и сквозных программ в `.claude/plans/`; раскрутка сбоев до первопричины |
| `/add-service`, `/dr-restore`, `/upgrade` | подключение нового контейнера; восстановление БД из `restic`; обновление обвязки из `template` |

## Быстрый старт и форк

Полный пошаговый маршрут описан в [`docs/getting-started.md`](docs/getting-started.md).

**1. Создание форка и защита шаблона от случайного push:**

Создайте `<org>/infra` через **Use this template** в Gitea, склонируйте внутрь корня проекта и сразу
закройте запись в `template`:

```bash
cd ~/git/<org> && git clone git@git.stit.tech:<org>/infra.git && cd infra
git remote add --no-tags template git@git.stit.tech:stit-core/project-infra-template-compose.git
git remote set-url --push template no_push
make setup
```

**2. Привязка к продукту:**

В сессии агента запустите `/init-project`: скилл прочитает `../strategy`, проведёт через
`/stack-deep-dive` и `/service-deep-dive` до `status: stable` и передаст управление `/de-template`
для настройки профилей и очистки шаблонной меты.

**3. Подготовка VPS и первый деплой (`/bootstrap-vps`):**

```bash
cp ansible/inventory.example.ini ansible/inventory.ini   # укажите IP, project_name и repo URL
ansible-galaxy collection install -r ansible/requirements.yml
ansible-playbook -i ansible/inventory.ini ansible/bootstrap.yml
# на VPS в /opt/<project>-infra:
PROJECT_NAME=acme ENV=prod DOMAIN=acme.example ACME_EMAIL=ops@acme.example make new-env
```

С рабочей станции выкатите базовый стек (`traefik`, `crowdsec`, `landing`):

```bash
make ship
```

Дальше включайте профили в `.env` на VPS по мере заполнения их секретов из `.env.example`: движки
(`postgres`, `storage`) поднимает `make ship`, а сервисы кода (`backend`, `frontend`, `site`) —
первый тег `make bump SVC=<svc> TAG=vX.Y.Z` с последующей приёмкой `make accept SVC=frontend|site`.

**4. Штатное обновление обвязки из шаблона (`/upgrade`):**

```bash
make template-update                       # список новых тегов шаблона и их аннотации
make template-update TO=vX.Y.Z PATHS=-     # трёхсторонний перенос обвязки (.template/paths)
make setup && make check
```

## Команды и гейты

Все операции выполняются через `make <verb>` (`make help`). Ops-команды автоматически проксируются
на VPS по SSH, если локально нет серверного `.env`.

| Команда | Назначение |
|---|---|
| `make check` | единый гейт перед коммитом и push (`validate` + `doctor` + `plan-check` + `project-check`) |
| `make validate` | синтаксис Compose на всех профилях, пины образов, `mem_limit`, `.tpl`, `.env.example`, frontmatter и `.agents/`, безопасность edge |
| `make doctor` | preflight живой среды (`.env`, Docker Engine ≥ 25, рендер конфигов, DNS, теги образов, реестр ботов) |
| `make status` | локальная сводка планов и версии шаблона + серверный смоук VPS (`-- host --`, `-- containers --`, `-- edge --`, сервисы) |
| `make ship MSG="…"` | коммит, прогон `make check`, `git push` и (на ветке `main`) деплой на VPS по SSH |
| `make bump SVC= TAG=` | выкатка образа из реестра: обновляет `<SVC>_TAG` в `.env`, гоняет `<svc>-migrate`, ждёт `healthy` (при сбое откатывает тег) |
| `make migrate SVC= CMD=` | разовый запуск init-контейнера миграций (`version`, `up`, `down`, опционально `TAG=`) |
| `make accept SVC=site\|frontend` | машинная приёмка сайта или кабинета за edge (маршруты, заголовки, CSP, WAF, один origin, чистота логов) |
| `make backup` / `make restore-pg` | внеочередной снапшот в `restic` / восстановление PostgreSQL (`SNAPSHOT=latest`) |
| `make bots-sources` / `make allowlist` | синхронизация реестра ИИ-ботов из `../site` и обновление списков сетей в CrowdSec |
| `make template-update` | перенос обновлений обвязки из `refs/template/v*` (`TO=`, `PATHS=`, `A=--remote`) |

Когда в соседнем сервисе проходит `/release`, он печатает блок `=== INFRA HANDOFF ===` (`WHAT`,
`ENV`, `PROXY`, `AI-BOTS`, `WHO`, `RISK`, `ACTION`) — хаб применяет его по шагам
[`docs/reference/ecosystem.md`](docs/reference/ecosystem.md#handoff-блок-релиза).

## Документация и статус

| Документ | Содержание |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) / [`AGENTS.md`](AGENTS.md) | операционное ядро и маршрутизатор для ИИ-агентов |
| [`docs/README.md`](docs/README.md) | полная карта документации репозитория |
| [`docs/getting-started.md`](docs/getting-started.md) | путь потребителя от форка до работающего VPS (`[META]`, удаляется `/de-template`) |
| [`docs/contributing.md`](docs/contributing.md) | устройство обвязки `.claude/` и `.agents/`, гейты и выпуск версий `.template/` |
| [`docs/project/README.md`](docs/project/README.md) | контракт проектных артефактов `stack.md` и паспортов `services/*.md` |
| [`docs/reference/architecture.md`](docs/reference/architecture.md) | архитектура слоёв, сетей, томов, секретов и опционального multi-host split |
| [`docs/reference/ecosystem.md`](docs/reference/ecosystem.md) | канон экосистемы `stit-core`: репозитории, флоу, чтение из `strategy`, `INFRA HANDOFF` |
| [`docs/reference/project-root.md`](docs/reference/project-root.md) | канон корня проекта `~/git/<org>/` из `harness-template` |
| [`docs/reference/runbook.md`](docs/reference/runbook.md) | диагностика сигналов смоука и приёмки, откат миграций и план аварийного восстановления |

**Статус шаблона (`v0.1.0`):** базовый стек одного VPS (Edge, PostgreSQL, Silo S3, бэкап `restic`,
бэкенд с миграциями и NATS, кабинет и сайт), статические гейты, серверный смоук, машинная приёмка и
механизм обновления форков `make template-update` стабильны и готовы к работе. Финальная сквозная
проверка браузерного входа на совмещённом стенде с релизным образом SPA ведётся по плану
[`.claude/plans/add-frontend-service.md`](.claude/plans/add-frontend-service.md), кандидаты на
следующие итерации — в [`.claude/plans/backlog.md`](.claude/plans/backlog.md).

Открытый шаблон экосистемы [stit-core](https://github.com/stit-core) (вопросы и обратная связь —
Telegram [@gommgo](https://t.me/gommgo)). Распространяется под лицензией **Apache-2.0**
([`LICENSE`](LICENSE)).
