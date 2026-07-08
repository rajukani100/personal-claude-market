# rajukani100 — Claude Code and Codex Marketplace

Skills and plugins for [Claude Code](https://claude.ai/code) and Codex — security, mobile pentest, and more.

## Install

### Claude Code

```
/plugin marketplace add https://raw.githubusercontent.com/rajukani100/personal-claude-market/main/marketplace.json
/plugin install
```

### Codex

This repo includes a Codex plugin manifest at `.codex-plugin/plugin.json`. The plugin points Codex at the same `skills/` directory used by Claude Code.

## Skills

| Name | Description |
|---|---|
| `frida-gadget-android` | Inject Frida Gadget into Android APKs (Java/Kotlin/Flutter) without a rooted device |

Each skill keeps Claude-compatible `SKILL.md` packaging and includes Codex metadata in `agents/openai.yaml`.

## Plugins

| Name | Description |
|---|---|
| *(more coming)* | |

---

## Adding a new skill

1. Create `skills/<skill-name>/SKILL.md`
2. Add an entry under `"skills"` in `marketplace.json`
3. Bump `version`

## Adding a new plugin

1. Create `plugins/<plugin-name>/` with its own `.claude-plugin/plugin.json` and `skills/`
2. Add an entry under `"plugins"` in `marketplace.json`
