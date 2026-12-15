# MCP Server Integration

## Overview

The [Model Context Protocol](https://modelcontextprotocol.io) (MCP) is a standard for exposing tools to AI agents. apijack includes a built-in MCP server that exposes all CLI commands as tools, allowing AI editors like Claude Code to interact with your API directly — listing commands, inspecting argument schemas, running operations, and building reusable routines.

The MCP server is designed to be launched by an AI editor, not run manually in a terminal.

## Starting the MCP Server

```bash
apijack mcp
```

This starts the server in stdio mode. The AI editor manages the process lifecycle. You typically do not need to run this command yourself.

A CLI can leave the `mcp` command out entirely with `disableCommands` — see [Building a CLI](Building-a-CLI#optional-fields) or [Project Mode](Project-Mode#framework-settings--apijacksettingsjson).

## Configuring for Claude Code

To connect Claude Code to apijack without the plugin, add an `.mcp.json` file to your project root or home directory:

```json
{
  "mcpServers": {
    "apijack": {
      "command": "apijack",
      "args": ["mcp"]
    }
  }
}
```

After adding the file, reload MCP servers in Claude Code with `/mcp` or by restarting. The apijack tools will then appear in the tool list.

## Available MCP Tools

The server exposes 13 tools grouped by function.

### Commands

| Tool | Description |
|------|-------------|
| `list_commands` | List available CLI commands. Accepts an optional `filter` prefix to narrow results (e.g. `"todos"` or `"admin"`). Also lists the project's hand-written commands, subcommands included, marked `[custom]` — even before `generate` has run. |
| `describe_command` | Get the full argument schema for a command: path params, and each query param and body field's type (arrays by their items, e.g. `string[]`), whether it's required, its `enum` values when it has any, and its description. |
| `run_commands` | Run one or more CLI commands sequentially. Path parameters go in the command string; flags go in `args`. Accepts a `stop_on_error` flag. |

`[custom]` commands aren't in the generated command map, so `describe_command` doesn't know them; run `<command> --help` through `run_commands` for their arguments. `list_commands` asks the CLI for them and gives up after 10 seconds if it doesn't answer (say, a command file that hangs while loading); it then says why they couldn't be listed instead of hanging.

When `run_commands` runs a project command under `--dry-run` or `-o curl` and the command doesn't declare `supportsDryRun`, the command's warning that it runs anyway is passed on in the result — see [Project Mode](Project-Mode#dry-runs--supportsdryrun).

### Routines

| Tool | Description |
|------|-------------|
| `list_routines` | List all available routines for workflow automation. |
| `run_routine` | Execute a named routine. Accepts optional `set` key-value pairs to override variables at runtime. |
| `get_routine_templates` | Get YAML routine step templates for multiple commands at once. Returns each command as a ready-to-use step with available options shown as comments. Use this when building routines. Runs `<cli> -o routine-step <command>`, so each command needs its required parameters: path parameters in `command` (e.g. `"pets get 42"`), required query/body parameters in `args`. A project command that declares its own `-o` has no template and is reported as such. |
| `create_routine` | Create or overwrite a routine YAML file. The routine can then be run with `run_routine`. |

### Code Generation

| Tool | Description |
|------|-------------|
| `generate` | Regenerate CLI client code from the active environment's OpenAPI spec. |
| `get_spec` | Get generated API type definitions. By default lists type names; with `verbose=true` returns full TypeScript interface definitions. |

### Configuration

| Tool | Description |
|------|-------------|
| `setup` | Configure API credentials for an environment and auto-generate the CLI. Only accepts development URLs (localhost and configured CIDR ranges); production APIs must use environment variables. |
| `config_list` | List all configured environments. |
| `config_switch` | Switch the active environment configuration. |
| `get_config` | Get the active environment configuration. The password field is stripped from output. |

## Claude Code Skills

apijack's skills teach Claude Code how to drive your CLI. Install them as personal skills:

```bash
apijack skills install
```

`apijack setup` offers to do this for you. See [Claude Code Skills](Claude-Code-Skills) for updating, removing, and shipping your own CLI's skills.

### Skills

The installed skills are prefixed with the CLI's name, e.g. `/apijack-setup-api` and `/apijack-write-routine`.

#### `setup-api`

Activates when you want to connect apijack to an API — configuring environments, generating the CLI, or switching between configs.

This skill guides Claude Code through `apijack setup` and `apijack generate`. Since `setup` prompts for a password, it asks you to run it in your own terminal, or to use the `APIJACK_URL` / `APIJACK_USER` / `APIJACK_PASS` environment variables. It also covers auth strategies, multi-environment setup, and troubleshooting common errors.

Example prompts that activate this skill:
- "Connect apijack to my API at http://localhost:8080"
- "Add a staging environment"
- "Switch to the prod config"

This skill ships with the bare `apijack` CLI only.

#### `write-routine`

Activates when you want to build YAML routines — workflow automations that chain CLI commands with variables, loops, conditions, and assertions. Every apijack CLI ships it.

This skill works through CLI commands rather than MCP tools: it has Claude Code discover command signatures with `<cli> -o routine-step <command>`, find the routines directory with `<cli> routine dir`, write the routine there, then check it with `routine validate` and `routine run --dry-run`. For multi-step workflows it prefers one routine over running commands one by one.

Example prompts that activate this skill:
- "Write a routine that creates 20 todos and then deletes them"
- "Automate an end-to-end test for the user onboarding flow"
- "Build a workflow that seeds the database with test data"

## Claude Code Plugin (deprecated)

`<cli> plugin install` registers the MCP server with Claude Code as a plugin (a bundled copy of the server, run automatically when Claude Code starts a session; reload with `/reload-plugins`). It is deprecated and no longer installs skills: use `skills install` for those. If you installed skills through the plugin in an earlier release, `plugin install` (which `upgrade` re-runs) installs them the new way before removing the plugin's copies. To connect the MCP server without the plugin, use `.mcp.json` as shown [above](#configuring-for-claude-code).

### Allowed CIDRs for Internal Networks

The `setup` MCP tool only stores credentials for localhost by default. To allow credential storage for internal network ranges:

```bash
apijack plugin config add-cidr 192.168.1.0/24
apijack plugin config add-cidr 10.0.0.0/8
```

Remove a range:

```bash
apijack plugin config remove-cidr 192.168.1.0/24
```

View current plugin configuration:

```bash
apijack plugin config list
```

### Uninstalling the Plugin

```bash
apijack plugin uninstall
```

## Example AI Agent Workflow

A typical interaction once the MCP server is connected:

1. **Discover commands** — the agent calls `list_commands` (optionally with a filter) to see what operations are available, generated and `[custom]` alike.

2. **Inspect a command** — the agent calls `describe_command` with a specific command path to get the full argument schema, including required fields, optional flags, and type information.

3. **Execute operations** — the agent calls `run_commands` with a list of commands to perform one-off operations, such as creating a resource or fetching data.

4. **Save a reusable workflow** — the agent calls `get_routine_templates` to get YAML step templates, composes them into a routine, and calls `create_routine` to save it. The routine can then be run with `run_routine` — with optional variable overrides — without any further LLM involvement.

```
User: "Create 5 test todos, then delete them all"

Agent:
  1. list_commands(filter: "todos")
  2. get_routine_templates([
       { command: "todos create", args: { "--title": "example" } },
       { command: "todos delete 1" }
     ])
  3. create_routine(name: "test-todos", content: <yaml>)
  4. run_routine(name: "test-todos", set: { count: "5" })
```

This approach reduces round-trips: the routine handles iteration internally rather than requiring the agent to issue N separate `run_commands` calls.
