---
description: Run, wait, stream, cancel — справочник по одному ходу агента
icon: play
---

# Run и RunResult

## Run

Возвращается из `agent.send()`.

### Methods

```python
def stream(self) -> Iterator[StreamEvent]
def iter_text(self) -> Iterator[str]          # только text chunks
def wait(self, *, timeout: float | None = None) -> RunResult
def text(self) -> str                           # wait() + content
def cancel(self) -> None                        # WS only
def messages(self) -> Iterator[StreamEvent]     # alias stream
```

{% hint style="warning" %}
`stream()` можно итерировать **один раз**. Повторный вызов после drain — пустой или ошибка. Всегда завершайте `wait()`.
{% endhint %}

### Properties

```python
@property
def session_id(self) -> str | None
```

Обновляется из terminal/status events (HTTP SSE и WS).

## RunResult

```python
@dataclass
class RunResult:
    status: str           # finished | error | cancelled
    content: str = ""     # финальный assistant text (без thinking)
    session_id: str | None = None
    model: str | None = None
    raw: Any = None
    error: str | None = None
    iterations: int = 0     # goal loop iterations

    @property
    def ok(self) -> bool  # status == "finished"
```

### Маппинг server status → SDK

| Server `session.status` | `RunResult.status` |
| --- | --- |
| `completed`, `idle` | `finished` |
| `failed`, `error` | `error` |
| `cancelled`, `interrupted` | `cancelled` |

## HTTP streaming и session_id

При `stream=True` over HTTP SDK:

1. Читает SSE chunks
2. Извлекает `session_id` из terminal event
3. Мутирует `Run._session_id` и `Agent._session_id`

Без этого follow-up HTTP turns теряют контекст.

## Goal-aware wait

Если активен `agent.set_goal()`, `wait()` блокируется до:

* goal met → `finished`
* goal failed / budget → `error` или `cancelled`
* `result.iterations` > 0

## Пример полного цикла

```python
run = agent.send("PONG test", stream=True)

events = []
for ev in run.stream():
    events.append(ev.type)
    if ev.type == "text" and ev.text:
        print(ev.text, end="")

result = run.wait(timeout=120.0)
assert result.status == "finished"
assert "PONG" in result.content
assert result.session_id
assert agent.session_id == result.session_id
```
