---
description: MCP servers — list, add, test, import_config
icon: plug
---

# MCP-серверы

MCP хранится per-user на сервере sdvordesk. SDK даёт удобный bootstrap для подключения серверов.

## Inline при создании агента

```python
mcp = {
    "name": "context7",
    "type": "mcp",
    "transport": "http",
    "url": "https://mcp.example.com/mcp",
}

with Agent.create(ws=True, mcp_servers=[mcp]) as agent:
    servers = agent.mcp.list()
```

Требует **`ws:admin`**. Вызывает `mcp.add` на connect.

## McpResource

```python
agent.mcp.list()
agent.mcp.add(server_dict)
agent.mcp.remove(server_id)
agent.mcp.toggle(server_id, enabled=True)
agent.mcp.test(server_dict)
agent.mcp.import_config('{"mcpServers": {...}}')  # стандартный mcp.json
```

## OAuth MCP

OAuth flow инициируется **в UI sdvordesk**, не в SDK. SDK видит `mcp.oauth.required` через WS health events на стороне клиента UI; headless боты должны обрабатывать `auth_required` status при `mcp.list()`.

## SAP ERP Dev

Shared servers `sap_erp_dev_100` / `800` используют OAuth2 с session TTL 16h (см. sdvordesk-main `sessionTtlSeconds`).

## Scopes

| Operation | Scope |
| --- | --- |
| `list`, `test` | `ws:admin` |
| `add`, `remove`, `import` | `ws:admin` |
