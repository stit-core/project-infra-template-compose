# project-infra-template-compose — гайд для агентов

Шаблон проектной инфраструктуры и хаба стандарта `stit-core`: Docker Compose стек одного VPS на
среду проекта (Traefik v3 + CrowdSec, PostgreSQL 17, Silo S3, restic-бэкап, Go-бэкенд с NATS
JetStream, кабинет и индексируемый сайт). Форкается в `<org>/infra` и настраивается под домен и
карту сервисов проекта.

Этот файл — **постоянное ядро и маршрутизатор** для всех агентных клиентов (`Claude Code, Codex,
Antigravity`):

| Слой | Что хранит | Когда загружается |
|---|---|---|
| **`CLAUDE.md`** / **`AGENTS.md`** | ядро, инварианты, маршрутизация | всегда на старте сессии |
| **`.claude/rules/*.md`** (`.agents/rules/`) | узкие правила по темам (`paths:`) | когда профильный файл в работе |
| **`.claude/skills/<name>/`** (`.agents/skills/`) | процедуры (`/smartdev`, `/plan`, `/triage`, `/upgrade`, …) | при вызове скилла |
| **`.claude/plans/`** | активные планы `<slug>.md` (включая сквозные программы) и `backlog.md` | по задаче; переживает сброс контекста |
| **`docs/`** | архитектура, каноны экосистемы и корня, runbook | по ссылке из карты ниже |

## Точка входа

- **`/smartdev`** — ведущий режим сессии: запускает `make status`, поднимает активный план и сам
  переключает в нужный скилл (`init-project` / `triage` / `plan` / `add-service` / `dr-restore` /
  `bootstrap-vps` / `upgrade` / задача в соседнем репо). Вызывай на старте и после `/clear`.
- **Сначала план (`/plan`).** Любое содержательное изменение ведётся через `.claude/plans/<slug>.md`;
  сквозная задача на несколько репо — программа с фазами. Прямая правка допустима только для
  атомарных изменений и разбора сбоев (`/triage`, петля `RED → GREEN`).
- **Петля `RED → GREEN`:** воспроизвести/поймать проверкой → исправить первопричину → зелёный `make check`.

## Где это запускается

Репозиторий живёт на **рабочей станции оператора** внутри корня проекта (`~/git/<org>/infra`): здесь
идут проектирование, валидация, планирование и отправка изменений. Живой стек работает только на
удалённом VPS (один VPS = одна среда). `make ship` прогоняет `make check`, пушит коммит и запускает
`scripts/deploy.sh` по SSH. Ops-команды (`ps`, `logs`, `restart`, `bump`, `accept`) прозрачно
проксируются на сервер через `scripts/tools/ssh.sh` (подключение — из `.env.local`, резерв —
`ansible/inventory.ini`). Локально `make validate` собирает полную модель Compose при всех профилях
на образцовом окружении из `.env.example`; `SKIP` серверных проверок `make doctor` без `.env` — норма.

## Оркестрация: роль в экосистеме

`<org>/infra` — рантайм проекта и его **хаб**: здесь живут программы сквозных задач и отсюда
выкатываются релизы. Все репозитории проекта лежат вложенными папками в корне `~/git/<org>/` (из
`harness-template`, карта — корневой `CLAUDE.md` / `AGENTS.md`, см. `docs/reference/project-root.md`).
Полный канон экосистемы, чтения из стратегии и `INFRA HANDOFF` — `docs/reference/ecosystem.md`.

1. **Продукт проектируется в `../strategy`** (форк `business-strategy-template`, только чтение для
   соседей): от продукта и дизайн-системы через макет и FSD-карту к доменам, сервисам и ИТ-периметру
   (`/entrypoint`, `/entrypoint-for-business`). В `infra/` продукт не авторится.
2. **Реализация — из корня через хаб:** `/init-project` читает `strategy` и разворачивает инфру;
   сквозная задача оформляется программой в `.claude/plans/` с фазами по соседним репо.
3. **В соседнем репо работаем его обвязкой:** сначала читаем его `CLAUDE.md` (`AGENTS.md`), затем
   действуем его скиллами и гейтами. Требования релиза приходят в хаб блоком `=== INFRA HANDOFF ===`
   (`docs/reference/ecosystem.md § Handoff-блок релиза`). Контракт API — `openapi.json` на теге
   бэкенда; ломающие правки API хаб проводит фазами во `frontend/` и `mobile/` до выкатки бэкенда.

| Сосед | Назначение | Выпуск и стык с хабом |
|---|---|---|
| `../strategy` | design-time источник истины: продукт, UX, макеты, FSD-карта, домены, ИТ-периметр | проектирование скиллами `strategy` |
| `../backend` | Go-сервис (API + миграции) | `/release` → образ в реестр; здесь `make bump SVC=backend` |
| `../frontend` | React SPA (кабинет) | `/release` → образ; `make bump SVC=frontend` + `make accept SVC=frontend` |
| `../site` | Astro SEO-сайт | `/release` → образ; `make bump SVC=site` + `make accept SVC=site` |
| `../<bot>` | Telegram-бот | `/release` → образ; подключение `/add-service`, выкатка `make bump SVC=bot` |
| `../mobile` | KMP-приложение | выпуск в магазины своим `/release`; деплой хаба не затрагивает |

## Стек

| Слой | Состав | Файлы |
|---|---|---|
| Edge | Traefik v3 + CrowdSec (WAF, журнал доступа, белые списки ботов, расписание) | `compose/traefik.yml`, `compose/crowdsec.yml`, `configs/crowdsec/` |
| Landing | заглушка корня `${DOMAIN}` под сертификат LE до выкатки сайта | `compose/landing.yml`, `configs/landing/` |
| DB | PostgreSQL 17 | `compose/postgres.yml`, `configs/postgres/` |
| App & Bus | Backend (`${REGISTRY_HOST}/${PROJECT_NAME}/backend`), init-миграции, NATS JetStream | `compose/backend.yml`, `compose/nats.yml` |
| Cabinet | Кабинет (`…/frontend`) на `app.${DOMAIN}`, `/api` на `backend` (один origin) | `compose/frontend.yml` |
| Site | Индексируемый сайт (`…/site`) на `${DOMAIN}`, `www` → 301 на корень | `compose/site.yml` |
| Storage | Silo (форк MinIO: S3 + Console) на `s3.${DOMAIN}` / `minio.${DOMAIN}` | `compose/minio.yml` |
| Backup | `restic` + `pg_dumpall` + `crond`, пишет во внешний `$RESTIC_REPOSITORY` | `compose/backup.yml`, `containers/backup/` |

Базовый стек (`traefik`, `crowdsec`, `landing`) стартует сразу на identity и ACME из `.env` на VPS.
Профили `postgres`, `storage`, `backend`, `frontend`, `site` включаются через `COMPOSE_PROFILES`
после заполнения секретов в `.env`: движки поднимает `make ship`, сервисы кода — первый тег
`make bump` (`docs/reference/ecosystem.md § Handoff-блок релиза`). Сети: `proxy` и `backend-net` (internal).

## Команды (`make <verb>`)

Полный словарь — `make help`, правила вызова и исключения — `.claude/rules/make-first.md`.
Канонический гейт перед коммитом, пушем и отчётом о готовности — **`make check`**.

| Группа | Команды | Назначение |
|---|---|---|
| LOOP | `validate`, `doctor`, `check` | статика Compose/пинов/`mem_limit`/`.tpl`/`.env.example`/frontmatter (`.agents/`), preflight, сводный гейт |
| SHIP | `ship MSG="…"`, `deploy`, `render` | коммит + `make check` + push + ssh-деплой (на `main`), серверный деплой, рендер `*.tpl` |
| OPS | `ps`, `logs`, `restart`, `recreate`, `build` | статус, логи, рестарт, пересоздание под новый `.env` и сборка (`SVC=<name>`) |
| OPS (релизы и БД) | `bump`, `migrate`, `accept`, `allowlist`, `backup`, `restore-pg` | выкатка тега (`SVC= TAG=`), миграции (`SVC= CMD=`), приёмка (`SVC=site\|frontend`), списки ботов, бэкап и восстановление (`SNAPSHOT=`) |
| INTEL / PROVISION | `status`, `search Q=`, `new-env` | сводка + серверный смоук VPS, поиск по репо, генерация `.env` на чистом VPS |
| SETUP / META | `setup`, `plan-check`, `project-check`, `bots-sources`, `template-update` | git-хуки, проверка планов и `docs/project/`, реестр ботов из `../site`, обновление обвязки из `template` |

Произвольная команда на VPS — `bash scripts/tools/ssh.sh exec '<command>'` одной строкой в кавычках
(единственное исключение из `make-first`, чтобы `make` не ломал вложенные кавычки).

## Карта: где что

| Тема | Где |
|---|---|
| Архитектура, сети, тома, секреты, multi-host split | `docs/reference/architecture.md` |
| Экосистема: карта репо, флоу, поиск соседей, `INFRA HANDOFF` | `docs/reference/ecosystem.md` |
| Корень проекта (`harness-template`), работа из корня и синк шаблонов | `docs/reference/project-root.md` |
| Проектный слой инфры (`stack.md` + паспорта сервисов `services/*.md`) | `docs/project/README.md` |
| Путь потребителя от форка до живого VPS | `docs/getting-started.md` |
| Диагностика сигналов смоука и приёмки, откат миграций, DR | `docs/reference/runbook.md` |
| Устройство обвязки `.claude/` и `.agents/`, версионирование `.template/` | `docs/contributing.md` |
| Узкие правила (`multi-env`, `secrets-and-env`, `compose-and-services`, `traefik-routing`, `env-local`, `ansible-style`, `forward-only`) | `.claude/rules/` (`.agents/rules/`) |

## Дотошность и гигиена

- **Глубокое многошаговое мышление до действий:** краткость относится только к ответам человеку, но
  никогда — к внутреннему размышлению (`thinking`). Перед планом, правкой конфигов, запуском команд,
  делегированием субагентам и выводами прокручивай систему целиком: альтернативы, контрпримеры,
  гонки, скрытые зависимости и краевые режимы до полной непротиворечивости.
- **Живой рантайм и граничные режимы:** никогда не ограничивайся первой гипотезой или формально
  зелёным синтаксисом. Проверяй реальное поведение контейнеров, холодный старт, рестарт, откат
  миграций, пустые/невалидные переменные `.env`, задания `crond` и ответы за edge.
- **Сверка сквозь все слои до первопричины:** при расхождении сверяй весь контур (`strategy/` ↔
  контракт сервиса ↔ `.env.example` / `.env` ↔ `compose/*.yml` и `configs/*.tpl` ↔ живой контейнер и
  логи), устраняй корневую причину и перепроверяй эффект.
- **Чистая архитектура без хвостов и SSH-хотфиксов:** не оставляй мёртвые конфиги, дубли прозы и
  закрытые планы — удаляй их тем же коммитом. Отслеживаемые файлы в `/opt/<project>-infra/` никогда
  не правятся вручную по SSH мимо Git (на VPS руками редактируется только `.env`).
- **Ресурсная дисциплина, чистота логов и уборка:** на VPS стандарт памяти — `zram` (`zstd`), у
  каждого контейнера в `compose/*.yml` обязателен явный `mem_limit`. После любого деплоя и перед
  отчётом проверяй `make logs SVC=<svc>` на отсутствие тихих `WARN`, `ERROR` и ретраев; временные
  файлы, пробные стенды, контейнеры и отработанные `git worktree` всегда вычищай за собой.

## Стиль и границы

- **make-first и YAML 2 пробела** без табов; комментарии — только там, где неочевидно «почему».
- **Закреплённые образы.** `:latest` и теги без версии запрещены (`make validate`). Теги сервисных
  репо задаются через `${<SVC>_TAG}` в `.env` и меняются строго командой `make bump`.
- **Инварианты каждого сервиса:** `restart`, `healthcheck` (кроме одноразовых init-контейнеров),
  `container_name`, явный `mem_limit`, явный `networks`; публичные сервисы — в сети `proxy` с
  `crowdsec@file` первым в цепочке Traefik и без публикации `ports:`.
- **Секреты и переменные:** ни одного литерального секрета в Git; каждый `${VAR}` из `compose/` и
  `*.tpl` обязан быть задекларирован в `.env.example`.
- **Git и выкатка:** линейная история, Conventional Commits на русском (хук `commit-msg`, ставится
  `make setup`), доставка — `make ship MSG="…"`. После выкатки сайта или кабинета обязателен
  `make accept SVC=site|frontend`.
- **Сначала спросить:** правка `configs/traefik/traefik.yml.tpl` (рестарт edge), `compose/backup.yml`
  и `containers/backup/` (риск потери резервных копий), бамп версий инфра-образов (отдельным коммитом).
- **Никогда:** обход хуков (`--no-verify`), `push --force`, `reset --hard`, `rm -rf`,
  `docker volume rm`, `down -v`, чтение или правка `.env*`, `.agent-session*`, `*.pem`, `*.key` и
  `.git/hooks/*` (заблокировано в `.claude/settings.json`).

## Адаптация в `<org>/infra`

1. На чистом VPS (`/bootstrap-vps`): `make new-env` (`PROJECT_NAME`, `ENV`, `DOMAIN`, `ACME_EMAIL`).
2. Проверить имена сетей в `docker-compose.yml` и окружение `compose/backend.yml` по контракту своего
   бэкенда (с декларацией новых `${VAR}` в `.env.example`).
3. При необходимости добавить проектные маршруты и цепочки в `configs/traefik/dynamic/`.
4. Привязку к продукту из `<org>/strategy` и очистку шаблонной меты ведут `/init-project` →
   `/de-template` (`docs/getting-started.md`). Обновления обвязки приходят через
   `make template-update` (`/upgrade`).

## Память и Forward-only

- **Auto-memory отключена** (`autoMemoryEnabled: false` и запрет записи в `.claude/settings.json`):
  постоянные правила живут в `CLAUDE.md` и `.claude/rules/`, архитектурные решения — в
  `docs/reference/architecture.md`, задачи — в `.claude/plans/`, секреты — вне Git.
- **Forward-only** (`.claude/rules/forward-only.md`): все тексты описывают только текущее устройство
  и намерение, без «было/стало» — история изменений хранится в `git log`.
