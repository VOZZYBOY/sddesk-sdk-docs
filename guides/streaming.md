---
description: SSE и WebSocket streaming, iter_text, thinking channel
icon: water
---

# Стриминг

## Базовый паттерн

```python
with Agent.create(ws=True) as agent:
    run = agent.send("Напиши стих", stream=True)
    for event in run.stream():
        if event.type == "text":
            print(event.text, end="", flush=True)
    result = run.wait()
```

## Только текст

```python
for chunk in run.iter_text():
    print(chunk, end="")
```

`iter_text()` пропускает `thinking`, `tool`, `permission`.

## HTTP SSE

```python
with Agent.create(ws=False) as agent:  # HTTP default
    run = agent.send("Привет", stream=True)
    for event in run.stream():
        if event.type == "text":
            print(event.text, end="")
    run.wait()
```

Только `text` events. Нет `thinking` / `tool`.

## Thinking (WS)

Reasoning приходит отдельным типом:

```python
for event in run.stream():
    if event.type == "thinking":
        ui.show_reasoning(event.text)
    elif event.type == "text":
        ui.show_answer(event.text)
```

`RunResult.content` **не включает** thinking — только финальный ответ.

## Tool events

```python
elif event.type == "tool":
    print(f"Tool: {event.name}")
    # event.raw — полный payload сервера
```

## Без стрима

```python
run = agent.send("Вопрос", stream=False)
result = run.wait()  # или run.text()
print(result.content)
```

`stream()` после non-streaming run синтезирует один `text` event из `result.content`.

## Timeout

```python
result = run.wait(timeout=90.0)
```

При timeout WS run может получить status `expired` / error.

## Async streaming

```python
async for event in run.stream():
    if event.type == "text":
        print(event.text, end="")
await run.wait()
```

См. [StreamEvent reference](../reference/stream-events.md).
