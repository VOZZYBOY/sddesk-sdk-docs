---
description: AsyncAgent для asyncio приложений
icon: sync
---

# AsyncAgent

```python
import asyncio
from sddesk import AsyncAgent

async def main():
    async with AsyncAgent.create(api_key="sdv_...", ws=True) as agent:
        run = await agent.send("async task", stream=True)
        async for event in run.stream():
            if event.type == "text":
                print(event.text, end="")
        result = await run.wait()
        print(result.status)

asyncio.run(main())
```

## Ограничения

* `AsyncAgent.create` / `send` / `wait` / `stream` — есть
* `AsyncAgent.prompt` / `resume` — **нет**; используйте sync `Agent` в `asyncio.to_thread()` или sync client в worker

## FastAPI пример

```python
@app.post("/ask")
async def ask(q: str):
    async with AsyncAgent.create(ws=True) as agent:
        run = await agent.send(q)
        return (await run.wait()).content
```

Не смешивайте sync `Agent` и `AsyncAgent` на одном event loop без изоляции.
