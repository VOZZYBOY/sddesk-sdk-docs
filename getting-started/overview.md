---
description: Обзор SDK и когда использовать sddesk
icon: circle-info
---

# Обзор

**sddesk** — Python SDK для программного доступа к агенту **sdvordesk**.

## Как устроен агент

| Аспект | sddesk |
| --- | --- |
| Где выполняется агент | На сервере sdvordesk (или локальный headless subprocess) |
| Workspace | Per-user workspace на сервере |
| Skills | Marketplace на сервере |
| MCP | Per-user store на сервере |

## Когда использовать sddesk

* Боты и интеграции во **внутреннем контуре** sdvordesk
* CI/CD, вызывающий корпоративного агента с MCP (SAP, GitLab, Jira…)
* Headless-автоматизация с `/goal` до достижения цели
* Программный доступ к агенту из Python-сервисов и скриптов

## Публичный API (кратко)

```python
from sddesk import (
    Agent, AsyncAgent,
    Run, AsyncRun, RunResult, StreamEvent,
    CursorAgentError, AuthError, ConnectionError, InsufficientScopeError,
    AgentOptions, LocalAgentOptions, ChatTurnOptions,
    launch_bridge, BridgeConnection,
)
```

Полный список: `sddesk.__all__` в исходниках.

## Документация

| Формат | Путь |
| --- | --- |
| GitBook (эта документация) | `docs/gitbook/` |
| Краткое RU-руководство | `docs/guide.md` |
| API reference (markdown) | `docs/api.md` |
