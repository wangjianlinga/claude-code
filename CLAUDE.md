# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This is the public-facing repository for the **Claude Code CLI** product. It does **not** contain the Claude Code source code itself. It contains:

- **Official plugins** (`plugins/`) — extensions that add slash commands, agents, hooks, and skills
- **Enterprise deployment examples** (`examples/`) — managed settings configs and MDM deployment templates
- **GitHub Actions workflows** (`.github/workflows/`) — CI automation for issue triage, `@claude` code review, and deduplication
- **DevContainer configuration** (`.devcontainer/`) — sandboxed development environment
- **Custom slash commands** (`.claude/commands/`) — shared project-level commands

## Plugin development

Plugins follow a standard structure under `plugins/<name>/`:

```
plugin-name/
├── .claude-plugin/
│   └── plugin.json          # name, version, description, author
├── commands/                # *.md files → slash commands
├── agents/                  # *.md files → specialized subagents
├── skills/                  # Agent Skills (SKILL.md + references/)
├── hooks/                   # hooks.json + hook handler scripts
├── .mcp.json                # Optional MCP server config
└── README.md
```

### plugin.json required fields

```json
{
  "name": "kebab-case-name",
  "version": "1.0.0",
  "description": "Short description",
  "author": { "name": "...", "email": "..." }
}
```

### Command files (`.md`)

Frontmatter controls tool access and description:

```yaml
---
allowed-tools: Bash(gh:*), mcp__tool__method
description: Brief description shown in /help
---
```

### Hook scripts (Python/Shell)

- **Exit code 0**: allow/proceed
- **Exit code 1**: show stderr to user (not Claude)
- **Exit code 2**: block the tool call, show stderr to Claude

Example hook: `examples/hooks/bash_command_validator_example.py`

### Plugin registry

All bundled plugins are registered in `.claude-plugin/marketplace.json`. When adding a new plugin, add its entry there under `plugins[]` with `name`, `description`, `source`, and `category`.

## Project-level slash commands

`.claude/commands/*.md` files define project-wide slash commands:

| Command | Purpose |
|---------|---------|
| `/commit-push-pr` | Commit, push, and open a PR |
| `/dedupe` | Find duplicate GitHub issues |
| `/triage-issue` | Triage GitHub issues with labeling |

These are used by the GitHub Actions workflows.

## GitHub Actions

### Issue automation
- **`claude-issue-triage.yml`** — Runs `/triage-issue` on every new issue or comment (non-PR, non-bot)
- **`claude-dedupe-issues.yml`** — Runs `/dedupe` to find duplicates
- **`auto-close-duplicates.yml`** — Auto-closes confirmed duplicates
- **`lock-closed-issues.yml`** — Locks closed issues after a period

### @claude code review
- **`claude.yml`** — Triggers on `@claude` mention in issues, PR comments, or PR reviews. Uses `anthropics/claude-code-action@v1` with Workload Identity Federation (no static API key).

### Key workflow patterns
- All use OIDC-based Workload Identity Federation for API auth (org vars: `ANTHROPIC_FEDERATION_RULE_ID`, `ANTHROPIC_ORGANIZATION_ID`, `ANTHROPIC_SERVICE_ACCOUNT_ID`, `ANTHROPIC_WORKSPACE_ID`)
- Concurrency groups prevent duplicate runs on the same issue
- `CLAUDE_CODE_SCRIPT_CAPS` env var controls what bash scripts the action can execute

## Settings examples

`examples/settings/` contains three enterprise configuration profiles:

| File | Key behavior |
|------|-------------|
| `settings-lax.json` | Disables `--dangerously-skip-permissions`, blocks external marketplaces |
| `settings-strict.json` | All of lax + blocks user/project hooks and permissions, denies web fetch/search, requires Bash approval |
| `settings-bash-sandbox.json` | Forces all Bash tool calls to run inside a sandbox |

## MDM deployment

`examples/mdm/` provides templates for deploying managed settings across an enterprise fleet:
- **macOS**: Jamf/Iru (Kandji) plist and mobileconfig
- **Windows**: Intune PowerShell script and Group Policy ADMX/ADML templates

The `managed-settings.json` format is the same across all platforms — only the delivery mechanism differs.

## DevContainer

`.devcontainer/devcontainer.json` defines a Linux sandbox with:
- Firewall rules applied on start (`init-firewall.sh`)
- Persistent bash history and Claude config via Docker volumes
- Node.js with `--max-old-space-size=4096`
- VS Code extensions: `anthropic.claude-code`, ESLint, Prettier, GitLens

PowerShell script at `Script/run_devcontainer_claude_code.ps1` automates Docker/Podman DevContainer setup on Windows.
