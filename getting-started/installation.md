---
description: Установка пакета sddesk, extras и проверка окружения
icon: download
---

# Установка

## Требования

* Python **3.10+**
* Для remote: API-ключ `sdv_*` на сервере sdvordesk
* Для local runtime: собранный sdvordesk (`dist-server/server/server.js` или `SDVORD_SERVER_ENTRY`)

## PyPI

```bash
pip install sddesk
```

Страница пакета: https://pypi.org/project/sddesk/

### Extras

{% tabs %}
{% tab title="Базовый (HTTP)" %}
```bash
pip install sddesk
```

Достаточно для:

* `Agent.prompt` — one-shot
* `Agent.create` без `ws=True` — HTTP multi-turn + SSE streaming
{% endtab %}

{% tab title="Полный (HTTP + WebSocket)" %}
```bash
pip install "sddesk[ws]"
```

Добавляет `websocket-client`. Нужен для:

* `Agent.create(ws=True)`
* tools, thinking, permissions, `/goal`
* `agent.skills`, `agent.mcp`
{% endtab %}

{% tab title="Разработка SDK" %}
```bash
git clone ssh://git@gl.sdvor.com:1251/ds/llmlabs/sdvordesk/sddesk-sdk.git
cd sddesk-sdk
pip install -e ".[dev]"
```

```bash
ruff check sddesk
mypy sddesk
```
{% endtab %}
{% endtabs %}

## Проверка установки

```python
import sddesk
print(sddesk.__version__)  # 0.4.0
```

```bash
python -c "from sddesk import Agent; print('ok')"
```

## Зависимости

| Пакет | Назначение |
| --- | --- |
| `httpx` | HTTP `/v1/*` |
| `websocket-client` | WebSocket `/ws` (extra `[ws]`) |
| `anyio` | async bridge |

{% hint style="warning" %}
Без `pip install "sddesk[ws]"` вызов `Agent.create(ws=True)` завершится ошибкой импорта. HTTP-путь работает без extra.
{% endhint %}
