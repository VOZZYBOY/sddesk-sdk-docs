---
description: Skills marketplace через agent.skills
icon: puzzle-piece
---

# Skills (маркетплейс)

Skills живут **на сервере**, не в локальных файлах.

## Per-run selection

HTTP / WS:

```python
Agent.prompt("...", skill_ids=["using-superpowers", "test-driven-development"])

with Agent.create(ws=True, skill_ids=["brainstorming"]) as agent:
    agent.send("Идея фичи")
```

## Marketplace API (WS)

```python
with Agent.create(ws=True) as agent:
    catalog = agent.skills.list()       # skills.get
    fresh = agent.skills.refresh()      # skills.refresh

    # ws:admin:
    agent.skills.toggle("skill-id", enabled=True)
    agent.skills.install_github("owner/repo/skill-name")
    agent.skills.set_marketplace("https://skills.example.com/index.json")
```

Scope: `list`/`refresh` → `ws:run`; admin ops → `ws:admin`.

## SkillsResource methods

| Method | WS event | Scope |
| --- | --- | --- |
| `list()` | `skills.get` | `ws:run` |
| `refresh()` | `skills.refresh` | `ws:run` |
| `toggle(id, enabled)` | `skills.toggle` | `ws:admin` |
| `install_github(path)` | `skills.install` | `ws:admin` |
| `set_marketplace(url)` | `skills.marketplace.set` | `ws:admin` |
