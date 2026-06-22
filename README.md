# azzazkhan-toolkit

Personal Claude Code plugin — skills and agents for Azzaz's daily workflow.

## What's included

### Skills

| Skill | Trigger | Description |
|-------|---------|-------------|
| `agent-browser` | browser, screenshot, web automation | Browser automation via agent-browser CLI |
| `git-conventions` | commit, stage, push | Signed commits, conventional prefixes, safety rules |
| `vps-deployment` | deploy, VPS, server | Full VPS deployment checklist via SSH |

### Agents

| Agent | Purpose |
|-------|---------|
| `context-manager` | Manages context across multi-agent workflows |
| `deployment-engineer` | CI/CD, Docker, Kubernetes, infrastructure |
| `mcp-backend-engineer` | MCP protocol implementation and debugging |
| `technical-researcher` | Multi-source technical research and synthesis |

## Installation

```bash
# Add the marketplace (first time only)
/plugin marketplace add azzazkhan/claude-plugin

# Install the toolkit
/plugin install azzazkhan-toolkit@azzazkhan
```

## Structure

```
.claude-plugin/
├── plugin.json          # manifest
├── skills/              # /command skills
│   ├── agent-browser/
│   ├── git-conventions/
│   └── vps-deployment/
├── agents/              # subagent definitions
│   ├── context-manager.md
│   ├── deployment-engineer.md
│   ├── mcp-backend-engineer.md
│   └── technical-researcher.md
├── hooks/               # (future) automation hooks
├── mcp-servers/         # (future) MCP server configs
└── settings/            # (future) shared settings
```

## Updating

Skills and agents live in `.claude/` inside the knowledgebase repo. After modifying them there, sync back to this plugin repo:

```bash
cp -r knowledgebase/.claude/skills/agent-browser claude-plugin/.claude-plugin/skills/
cp -r knowledgebase/.claude/skills/git-conventions claude-plugin/.claude-plugin/skills/
cp -r knowledgebase/.claude/skills/vps-deployment claude-plugin/.claude-plugin/skills/
cp knowledgebase/.claude/agents/context-manager.md claude-plugin/.claude-plugin/agents/
cp knowledgebase/.claude/agents/deployment-engineer.md claude-plugin/.claude-plugin/agents/
cp knowledgebase/.claude/agents/mcp-backend-engineer.md claude-plugin/.claude-plugin/agents/
cp knowledgebase/.claude/agents/technical-researcher.md claude-plugin/.claude-plugin/agents/
```

Then commit and push here.
