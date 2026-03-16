# kitchen-starter

A template plugin repo for [Kitchen](https://github.com/Doma-Cooking/kitchen) — the AI agent runtime. Fork this to create your company's own plugin repo.

## What is this?

Kitchen separates the runtime (the `kitchen` repo) from company-specific content (this repo). This starter gives you the folder structure, a working Slack tool, and placeholder files you need to configure and deploy your first agent.

## Getting started

### 1. Fork this repo

Create a private repo for your company (e.g. `your-org/your-kitchen`) by forking or copying this one.

### 2. Configure Kitchen to point at your repo

In your `.kitchen.yaml`:

```yaml
plugins:
  path: /data/plugins/your-kitchen
  git:
    url: https://github.com/your-org/your-kitchen
    branch: main

company:
  name: Your Company
  description: a short description of what your company does
```

Kitchen will clone your plugin repo at startup and load plugins from `plugins.path`.

### 3. Customize your agent

Edit `agents/agents/agent.md` — replace the placeholder identity, role, and responsibilities with your agent's actual persona.

To add more agents, copy `templates/agents/TEMPLATE.md` to `agents/agents/your-agent.md` and fill it in. Then add the agent to `agents` in your `.kitchen.yaml`.

### 4. Add your Slack credentials to `.env`

```
AGENT_SLACK_APP_TOKEN=xapp-...
AGENT_SLACK_BOT_TOKEN=xoxb-...
```

### 5. Build the tools

```bash
npm install
npm run build
```

## Repo structure

```
agents/
  agents/
    base.md          # Shared behavioral instructions injected into every agent
    agent.md         # Your starter agent persona

domains/
  example/           # Example domain — rename or replace with your actual domains
    sops/            # Standard operating procedures for this domain

shared/
  skills/
    example-skill/   # Example skill — replace with your own
  tools/
    slack.ts         # Slack CLI tool (kitchen-slack)

templates/
  agents/
    TEMPLATE.md      # Copy this to create a new agent
```

## Adding more tools

To add more CLI tools (e.g. GitHub, Linear), add the tool file to `shared/tools/`, update `package.json` with the new binary and dependency, and document the tool in `agents/agents/base.md`.
