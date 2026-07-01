---
description: SDESK_* и SDVORD_* переменные окружения
icon: gear
---

# Переменные окружения

## SDK / Remote

| Variable | Описание | Default |
| --- | --- | --- |
| `SDESK_API_KEY` | API key `sdv_*` | — |
| `SDESK_BASE_URL` | Base URL сервера | `https://sdvordesk-main.llmlabs.itlabs.io` |

## Local bridge

| Variable | Описание |
| --- | --- |
| `SDVORD_REPO_ROOT` | Путь к sdvordesk-main |
| `SDVORD_SERVER_ENTRY` | `server.js` entry |
| `SDVORD_HEADLESS` | `1` для headless |
| `SDVORD_WORKSPACE` | Workspace cwd |
| `HOST` | Bind host |
| `PORT` | Port (`0` = ephemeral) |

## Пример .env

```bash
SDESK_API_KEY=sdv_your_key_here
# SDESK_BASE_URL=http://localhost:3000
```

Файл `.env.example` в корне `sddesk-sdk`.
