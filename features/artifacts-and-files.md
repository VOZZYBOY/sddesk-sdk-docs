---
description: list_artifacts, read_artifact, ArtifactsResource
icon: folder-open
---

# Артефакты и файлы

HTTP scope `chat` — доступ к workspace файлам пользователя.

```python
with Agent.create() as agent:
    agent.send("Создай report.md").wait()

    entries = agent.list_artifacts("reports/")
    for f in entries:
        print(f.path, f.size)

    data = agent.read_artifact("reports/report.md")
    agent.download_artifact("reports/report.md", "/tmp/report.md")
```

## ArtifactsResource

```python
agent.artifacts.list(path="")
agent.artifacts.read(path)
agent.artifacts.download(path, dest)
```

Эндпоинты: `/api/files*` на сервере sdvordesk.

## File changes

```python
changes = agent.list_file_changes()  # из session.history, WS
for c in changes:
    print(c.path, c.operation)
```

Типы: `FileChange`, `FileEntry` в `sddesk.artifacts`.
