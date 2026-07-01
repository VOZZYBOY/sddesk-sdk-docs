---
description: chat, ws:run, ws:admin — матрица возможностей
icon: list-check
---

# Scopes API-ключей

| Scope | HTTP | WebSocket events |
| --- | --- | --- |
| `chat` | `/v1/chat/completions`, `/v1/conversations`, `/api/files*` | — |
| `ws:run` | — | `session.*`, `stream.*`, `permission.*`, `skills.get`, `skills.refresh` |
| `ws:admin` | — | `mcp.*`, `skills.toggle`, `skills.install`, settings, memory |

## Рекомендуемые наборы

| Сценарий | Scopes |
| --- | --- |
| Простой Q&A бот | `["chat"]` |
| Агент с tools | `["chat", "ws:run"]` |
| DevOps bootstrap MCP | `["chat", "ws:run", "ws:admin"]` |

## Ошибка scope

```python
InsufficientScopeError("API key lacks ws:run scope", is_retryable=False)
```

Создайте новый ключ в UI с нужными scopes.

См. [Аутентификация](../getting-started/authentication.md).
