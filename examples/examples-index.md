---
description: Runnable examples в репозитории sddesk-sdk
icon: code
---

# Каталог примеров

Все скрипты в `examples/` репозитория [sddesk-sdk](https://gl.sdvor.com/ds/llmlabs/sdvordesk/sddesk-sdk).

```bash
pip install "sddesk[ws]"
export SDESK_API_KEY="sdv_..."
python examples/one_shot.py "Your question"
```

| Файл | Демонстрирует |
| --- | --- |
| `one_shot.py` | `Agent.prompt`, exit codes 1/2 |
| `streaming_refactor.py` | WS stream + follow-up context |
| `resume_existing_session.py` | `Agent.resume` |
| `goal_until_tests_pass.py` | `set_goal` + permissions |
| `meet_viewer_memory_agent.py` | Память сессии + MCP meet-viewer |
| `smoke_test.py` | Live smoke против сервера |

## meet_viewer_memory_agent.py

Агент с **памятью** (`Agent.resume`, файл `~/.sddesk/meet_viewer_agent.json`) и **meet-viewer** из marketplace sdvordesk.

Подробнее: [Агент с памятью и meet-viewer](../guides/meet-viewer-memory-agent.md).

```bash
export SDESK_API_KEY="sdv_..."

# REPL
python examples/meet_viewer_memory_agent.py

# запрос с комнатой и датой
python examples/meet_viewer_memory_agent.py \
  "Найди в meet-viewer записи комнаты TEAM-DAILY за 2026-06-30"
```

## one_shot.py

```bash
python examples/one_shot.py "What is 2+2?"
```

## streaming_refactor.py

Полный WS streaming с `thinking` / `text` separation.

## CI snippet

```yaml
- pip install "sddesk[ws]"
- SDESK_API_KEY=${{ secrets.SDESK_API_KEY }} python examples/one_shot.py "ping"
```
