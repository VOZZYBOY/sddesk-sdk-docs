---
description: Headless sdvordesk, LocalAgentOptions, launch_bridge
icon: laptop-code
---

# Локальный runtime (headless)

Запуск агента против локального checkout **без Postgres** — сессии в `<cwd>/.sdvord/sessions/`.

## Agent.create(local=...)

```python
from sddesk import Agent, LocalAgentOptions

with Agent.create(local=LocalAgentOptions(cwd="/path/to/repo")) as agent:
    run = agent.send("List src/", stream=True)
    for e in run.stream():
        if e.type == "text":
            print(e.text, end="")
    sid = run.wait().session_id  # local-...
```

* `api_key` не нужен — bridge выдаёт ephemeral key
* Transport всегда WebSocket
* Требует собранный sdvordesk server

## LocalAgentOptions

```python
@dataclass
class LocalAgentOptions:
    cwd: str
    server_entry: str | None = None  # путь к server.js
```

## Переменные окружения (bridge)

| Variable | Default | Описание |
| --- | --- | --- |
| `SDVORD_REPO_ROOT` | auto-detect | Корень sdvordesk-main |
| `SDVORD_SERVER_ENTRY` | `dist-server/server/server.js` | Entry point |
| `SDVORD_HEADLESS` | `1` | Headless mode |
| `SDVORD_WORKSPACE` | `local.cwd` | Workspace path |
| `HOST` | `127.0.0.1` | Bind address |
| `PORT` | `0` | Ephemeral port |

## Resume local session

```python
with Agent.resume(
    "local-abc123",
    local=LocalAgentOptions(cwd="/same/path/as/before"),
) as agent:
    agent.send("Continue").wait()
```

`detect_runtime_from_id("local-...")` → требует `local=`.

## Low-level: launch_bridge

```python
from sddesk import launch_bridge

conn = launch_bridge("/path/to/repo")
print(conn.base_url, conn.api_key)
# conn.process — subprocess handle
conn.process.terminate()
```

`BridgeConnection` fields: `api_key`, `base_url`, `process`, `ws_url`.

## Сборка сервера

```bash
cd sdvordesk-main
npm ci && npm run build
# dist-server/server/server.js должен существовать
```

Или укажите `server_entry` на `src/server/server.ts` через ts-node (dev only).
