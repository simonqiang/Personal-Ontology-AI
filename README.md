# Personal Ontology AI v1.0

A practical plan for a personal knowledge assistant on macOS. It combines Pi, one hosted model API, an Obsidian-readable Markdown vault, and a small set of deterministic scripts. The architecture is deliberately small enough for one person to maintain.

## Design at a glance

- **Pi first:** use Pi’s built-in file and shell tools and its project skills before writing custom agent code.
- **Markdown is the source of truth:** Obsidian is the optional interface; files remain portable and readable without it.
- **Three skills:** Learn, Ask, Reflect.
- **Evidence before structure:** stable object and relationship IDs, source references, and quoted or pinpoint evidence.
- **Human-controlled publishing:** Pi drafts a batch; the owner reviews it and separately runs a deterministic publishing script.
- **Recoverable:** local Git history; no routine full rebuilds.
- **Manual first:** add launchd only after the manual workflow is dependable.

No server, database, vector store, web application, or additional agent framework is in v1.0. The model API is hosted, so prompts and any included source text leave the Mac for inference.

## Start here

1. Read [the design](docs/DESIGN.md) and decide which provider account you will use.
2. Follow [the project plan](docs/PROJECT-PLAN.md) in order. The first useful result is one cleared Markdown source processed, reviewed, published, and retrieved in a fresh Pi session.
3. Track work in [TODO.md](TODO.md). Give Pi or Codex the boundaries in [AGENTS.md](AGENTS.md).

The plan starts with DeepSeek V4.1 Flash using the API model ID `deepseek-flash`; GLM through Z.AI (`glm-4.7`) is an alternate, not a second model to configure in the first slice. Provider IDs, account access, prices, and Pi catalog support can change. Recheck the linked provider and Pi docs before setup. Pi currently documents compatible endpoints through `models.json`; the exact connection should be verified against your installed Pi release.

## Local Mac setup

These commands create a **new project folder** and install Pi. They do not create or publish a GitHub repository.

```sh
mkdir -p "$HOME/PersonalOntologyAI"
cd "$HOME/PersonalOntologyAI"
git init
git branch -M main
curl -fsSL https://pi.dev/install.sh | sh
pi --version
```

If `git` is missing, install Apple’s Command Line Tools with `xcode-select --install`, then reopen Terminal. Install Obsidian from its official site if you want the visual vault interface; it is optional. On first Pi launch, use `/login` and `/model` as supported by your provider. Do not put an API key in this repository or in a project settings file.

## GitHub later

Keep the initial remote **private**. Publish only reviewed documentation, skills, and scripts. Never include the real vault, private source material, inbox/archive contents, Pi sessions or credentials, API keys, or runtime state. See the publishing checklist in [the project plan](docs/PROJECT-PLAN.md). This package itself does not create or push a remote repository.

## Current references checked 2026-12-05

- [Pi Quickstart](https://docs.pi.dev/latest/quickstart) — macOS installer, Pi startup, and login.
- [Pi model selection and compatible endpoints](https://docs.pi.dev/latest/models) — model selection and `models.json` guidance.
- [Pi project configuration](https://docs.pi.dev/latest/configuration) — project `.pi/skills/` location and context files.
- [DeepSeek chat completions](https://api-docs.deepseek.com/api/create-chat-completion/) and [models/pricing](https://api-docs.deepseek.com/quick_start/pricing/) — `deepseek-flash` API ID and current V4.1 Flash mapping.
- [Z.AI GLM-4.7 guide](https://docs.z.ai/guides/llm/glm-4.7) — GLM API alternative. Confirm endpoint and account entitlements in Z.AI’s current docs.

