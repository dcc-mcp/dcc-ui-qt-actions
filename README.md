# DCC-MCP Qt UI Actions

<p align="center">
  <img src="docs/assets/dcc-ui-qt-actions.svg" alt="DCC-MCP · QT-UI-ACTIONS" width="600">
</p>

## Agent workflow

AI agents should use installed package skills through the shared gateway. IDE
users may continue to use the MCP endpoint.

### Install or update the CLI

The primary command and its `dcc-mcp-cli` compatibility alias are provided by
the dedicated [DCCMCP CLI](https://github.com/dcc-mcp/dcc-mcp-cli) repository.
This CLI is the preferred control path for every shell-capable agent. If it is
missing, ask the user before installing the latest official release:

```bash
# Linux/macOS
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
sh ./install-cli.sh

# Windows PowerShell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
& .\install-cli.ps1
```

The installer puts the primary command on `PATH` and creates `dcc-mcp-cli` as a
compatibility alias. Keep the official build current through the CLI release
manifest:

```bash
dccmcp update check
dccmcp update apply
```

`update apply` downloads and stages the latest CLI for the next launch. It
does not update a running `dcc-mcp-server`; update that server in its own
environment.

```bash
dccmcp dcc-types
dccmcp list
dccmcp search --query "<task>" --dcc-type <host>
dccmcp describe <tool-slug>
dccmcp call <tool-slug> --json '{"key":"value"}'
```

If the package skill is not active, call
`dccmcp load-skill <skill-name> --dcc-type <host>`. After the task, query
`dccmcp stats --range 24h --session-id <task-id>` and use the first-class skill
review prompt provided by `dcc-mcp-skills-creator`.


![Workflow showcase](docs/images/dcc-ui-qt-actions-showcase.webp)

Reusable Qt UI actions for DCC-MCP.

Use this skill when a legacy Qt tool has no agent-friendly API and must be
driven through its UI. Prefer `widget_id`, object name, class name, or QAction
text. Coordinates are intentionally not a first-class contract.

## Install the skill

Install this Skill through the official CLI marketplace. This repository is a
Skill package, so no Python dependency manifest is published here; the host
adapter provides the required `dcc-mcp-core` runtime (0.22.2 or newer).

```bash
dccmcp marketplace install dcc-ui-qt-actions
dccmcp reload-skills --dcc-type <host>
```

## Tools

- `click_widget`
- `trigger_action`
- `set_widget_value`
- `process_events`
- `screenshot_widget`

Use `dcc-ui-qt-inspector` first to discover stable selectors.
