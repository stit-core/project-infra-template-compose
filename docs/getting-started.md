# Быстрый старт — от шаблона к своему проектному VPS

**[META]** Этот документ ведёт потребителя шаблона от создания форка до работающего проектного VPS.
Удаляется на шаге де-темплейтизации (`/de-template`).

Принцип: **подготовьте сервер плейбуком, спроектируйте стек скиллами — не правьте конфигурацию на
VPS руками.** Каждая среда (`dev`, `staging`, `prod`) — **отдельный физический VPS** со своим `ENV`
и собственным `.env`. Шаги 2–6 выполняются для каждого VPS, шаги 0, 1, 7 и 8 — один раз на проект.

**Место в экосистеме.** Форк `<org>/infra` — операционный хаб проекта: здесь ведутся программы
сквозных задач и отсюда выкатываются образы сервисов (`make bump`). Продукт проектируется раньше в
соседнем `<org>/strategy` (`/entrypoint`). Все репозитории организации лежат вложенными папками в
корне проекта `~/git/<org>/` (`harness-template`), карта проекта — корневой `CLAUDE.md`
(`AGENTS.md`, см. `docs/reference/project-root.md`), канон экосистемы — `docs/reference/ecosystem.md`.

**Где вы работаете.** Репозиторий живёт на **рабочей станции оператора** — здесь идут проектирование,
`make validate`, планирование и `make ship`. Живой стек работает только на удалённом VPS:
ops-команды (`make ps`, `logs`, `restart`, `bump`, `accept`) автоматически проксируются туда по SSH
через `scripts/tools/ssh.sh` (параметры подключения — из `.env.local`, резерв — `ansible/inventory.ini`).
Локально `make validate` собирает полную модель Compose при всех профилях на образцовом окружении из
`.env.example`; `SKIP` серверных проверок `make doctor` без `.env` — норма.

## Что подготовить заранее

- VPS (Debian 12 / Ubuntu 24.04, 2–4 ГБ RAM, 40+ ГБ диска) с root-доступом по SSH-ключу — по одному на среду.
- Docker Engine ≥ 25 с плагином `compose` (новый VPS получает его на шаге 2; на старом сервере версию
  покажет `make doctor`, обновление — `docs/reference/runbook.md § Docker Engine старше 25`).
- DNS A-записи на IP VPS: `${DOMAIN}`, `www.${DOMAIN}` (сайт), `app.${DOMAIN}` (кабинет),
  `api.${DOMAIN}` (внешний API бэкенда) или wildcard `*.${DOMAIN}`.
- Аккаунт в Gitea (`git.stit.tech`) с доступом к `<org>` и PAT для чтения реестра образов.
- На рабочей станции: `ansible` 2.15+, `git`, `ssh`.

## 0. Форк и установка хуков

1. В Gitea (`https://git.stit.tech`) откройте `stit-core/project-infra-template-compose` →
   **Use this template** → `<org>/infra`.
2. Склонируйте форк в корень проекта `~/git/<org>/`, добавьте `template` без тегов и сразу закройте
   в него push:
   ```bash
   cd ~/git/<org> && git clone git@git.stit.tech:<org>/infra.git && cd infra
   git remote add --no-tags template git@git.stit.tech:stit-core/project-infra-template-compose.git
   git remote set-url --push template no_push
   ```
3. Запустите `make setup` — установит git-хуки (`commit-msg`, `pre-commit`, `pre-push` с `make check`)
   и проверит `PyYAML` для валидации frontmatter.

## 1. Доступ к реестру образов (один раз на проект)

Образы сервисов (`backend`, `frontend`, `site`, бот) публикуются скиллом `/release` соответствующего
репо в `REGISTRY_HOST` (по умолчанию `git.stit.tech`). Выпустите read-only PAT в Gitea
(*Settings → Applications*) для `docker login` на VPS (шаг 3).

## 2. Подготовка чистого VPS (`/bootstrap-vps`)

Весь процесс ведёт скилл `/bootstrap-vps`:

```bash
ansible-galaxy collection install -r ansible/requirements.yml
cp ansible/inventory.example.ini ansible/inventory.ini
$EDITOR ansible/inventory.ini   # ansible_host, project_name, project_repo_url, operator_ssh_pubkey
ansible-playbook -i ansible/inventory.ini ansible/bootstrap.yml --skip-tags onboard
ansible-playbook -i ansible/inventory.ini ansible/bootstrap.yml --tags onboard
```

Плейбук последовательно применяет роли:
1. `base` — базовые пакеты, сжатый swap **`zram` (`zstd`)** через `zram-tools` (с резервным `/swapfile`,
   если виртуализация без модуля `zram`), лимиты `journald`, тюнинг `sysctl`.
2. `ssh-hardening` — отключение входа по паролю (после проверки `authorized_keys`), `fail2ban` на `:22`.
3. `docker` — Docker Engine ≥ 25, `docker-compose-plugin`, ротация логов контейнеров.
4. `stit-onboard` — папка `/opt/<project>-infra/`, генерация ed25519 deploy-key (печатает `.pub`) и
   клон `<org>/infra` (первый прогон `onboard` ожидаемо остановится до регистрации ключа в Gitea).

## 3. Регистрация deploy-key и вход в реестр

Добавьте напечатанный публичный ключ в `<org>/infra` → *Settings → Deploy Keys* (только чтение),
повторите тег `onboard` и выполните вход в реестр на VPS:

```bash
ansible-playbook -i ansible/inventory.ini ansible/bootstrap.yml --tags onboard
ssh root@<vps> 'docker login git.stit.tech -u <user>'   # введите PAT интерактивно
```

## 4. Инициализация `.env` на VPS

```bash
ssh root@<vps>
cd /opt/<project>-infra
PROJECT_NAME=acme ENV=prod DOMAIN=acme.example ACME_EMAIL=ops@acme.example make new-env
```

Команда создаст `.env` (`chmod 600`) с базовыми полями identity, ACME, `HOST_ROLE=all` и
`ROBOTS_POLICY` (`index` для `prod`, `noindex` для остальных сред). Ключ `CROWDSEC_BOUNCER_API_KEY`
заполнится автоматически при первом старте стека.

## 5. Первый деплой базового стека

С рабочей станции оператора:

```bash
make ship          # commit + make check + push + (на main) ssh-deploy
```

На VPS отрендерятся шаблоны `*.tpl`, поднимутся `crowdsec`, `traefik` и `landing`, и Traefik
выпустит сертификат Let's Encrypt на `${DOMAIN}`. Проверьте состояние: `make ps` (все `healthy`) и
`make logs` без ошибок.

## 6. Активация профилей сервисов

По мере готовности сервисов (`postgres`, `storage`, `backend`, `frontend`, `site`) переносите их
секции из `.env.example` в `.env` на VPS (пароли — `openssl rand`) и включайте профиль в
`COMPOSE_PROFILES` (таблица зависимостей — `.claude/rules/multi-env.md`):

1. **Движки (`postgres`, `storage`)** — добавьте в `COMPOSE_PROFILES` (`storage` требует `postgres`)
   и выполните `make ship`.
2. **Сервисы кода (`backend`, `frontend`, `site`)** — включаются первым тегом сразу после добавления
   профиля в `COMPOSE_PROFILES`: выполните `make bump SVC=<svc> TAG=vX.Y.Z` (профиль без тега
   уронит `make deploy`).
   - **Порядок и приёмка:** `backend` поднимается с `postgres` (вне `ENV=dev` нужен боевой Mailer
     форка); `frontend` — после `backend` с записью `app.<DOMAIN>` и приёмкой
     `make accept SVC=frontend`; `site` — с записью `www.<DOMAIN>` (на не-прод сначала задайте
     `STAGING_BASIC_AUTH_USERS` и `make deploy`) и приёмкой `make accept SVC=site`. После каждой
     выкатки проверяйте `make logs SVC=<svc>` на отсутствие тихих `WARN` и `ERROR`. Полный чеклист —
     `docs/reference/ecosystem.md § Handoff-блок релиза`.

## 7. `/init-project` и `/de-template` — привязка к продукту

1. **`/init-project`** читает `vision.md` и `surface.md` из соседней рабочей копии `../strategy` и
   проводит по цепочке `/stack-deep-dive` (карта сервисов `docs/project/stack.md`) →
   `/service-deep-dive` (паспорта `docs/project/services/*.md`) до `status: stable`.
2. **`/de-template`** выводит `COMPOSE_PROFILES` из карты сервисов, удаляет неиспользуемые
   `compose/*.yml` и секции `.env.example`, обновляет `CLAUDE.md` и `README.md` под проект и убирает
   шаблонную мету.

## Готово

Форк настроен под ваш домен и набор сервисов. Повседневная работа ведётся из корня проекта через
`/smartdev`, сквозные задачи планируются через `/plan`, образы выкатываются через `make bump`, а
обновления обвязки шаблона подтягиваются командой `make template-update` (`/upgrade`, подробнее —
`docs/contributing.md`). При любых сбоях обращайтесь к `docs/reference/runbook.md`.
