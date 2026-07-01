---
description: Публикация документации в GitBook (API deploy)
icon: book
---

# Настройка GitBook

**Опубликовано:** [https://sdvordesk.gitbook.io/sdvordesk-docs/](https://sdvordesk.gitbook.io/sdvordesk-docs/)

Документация SDK лежит в `docs/gitbook/` этого репозитория.

## Структура

```
docs/gitbook/
  .gitbook.yaml
  README.md          # главная
  SUMMARY.md         # оглавление
  getting-started/
  core-concepts/
  guides/
  features/
  reference/
  production/
  examples/
```

## Важно про `@gitbook/cli`

`npm install -g @gitbook/cli` и команды `gitbook new` / `gitbook publish` / `gitbook dev` относятся к **GitBook Integrations** (плагины с `gitbook-manifest.yaml`), а не к markdown-документации в space.

Для SDK-доков используйте **Git Sync** или **REST API** (`POST /spaces/{id}/git/import`).

## Деплой через API (текущий способ)

Скрипт: `scripts/gitbook_import_gitlab.py`

```bash
export GITBOOK_TOKEN=gb_api_...   # GitBook → Developer settings
python3 scripts/gitbook_import_gitlab.py
```

По умолчанию импорт идёт с публичного зеркала GitHub ([VOZZYBOY/sddesk-sdk-docs](https://github.com/VOZZYBOY/sddesk-sdk-docs)), потому что приватный GitLab без credentials недоступен для GitBook.

### Обновить docs после правок в markdown

1. Закоммитьте изменения в `docs/gitbook/` на `main` в GitLab.
2. Обновите зеркало на GitHub (или настройте GitLab Sync — см. ниже).
3. Запустите скрипт деплоя.

```bash
# обновить зеркало (из корня sddesk-sdk)
cp -r docs/gitbook/. /tmp/sddesk-docs-mirror/
cd /tmp/sddesk-docs-mirror && git add -A && git commit -m "docs" && git push

# импорт в GitBook
python3 scripts/gitbook_import_gitlab.py
```

### Импорт напрямую из GitLab (приватный репо)

Нужен deploy token или PAT в URL:

```bash
export GITBOOK_IMPORT_SOURCE=gitlab
export GITLAB_DEPLOY_TOKEN=gldt-...
python3 scripts/gitbook_import_gitlab.py
```

Либо настройте **GitLab Sync** в UI space (рекомендуется для постоянной синхронизации).

## Git Sync (рекомендуется для production)

1. Space: **sddesk Python SDK** в org SdvorDesk
2. GitLab repo: `ds/llmlabs/sdvordesk/sddesk-sdk`
3. Project directory: `docs/gitbook`
4. Branch: `main`
5. Direction: **GitLab → GitBook**
6. GitLab Personal Access Token: scopes `api`, `read_repository`, `write_repository`

## Monorepo note

`.gitbook.yaml` указывает `root: ./` относительно `docs/gitbook`. В GitBook UI задайте **Project directory** = `docs/gitbook`.

## Проверка после правок

{% stepper %}
{% step %}
## SUMMARY.md

Убедиться что новые страницы добавлены в оглавление
{% endstep %}

{% step %}
## Деплой

`python3 scripts/gitbook_import_gitlab.py` или merge в synced branch
{% endstep %}

{% step %}
## Live site

Откройте [sdvordesk-docs](https://sdvordesk.gitbook.io/sdvordesk-docs/)
{% endstep %}
{% endstepper %}
