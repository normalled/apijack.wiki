# MCP Server Integration

## Overview

The [Model Context Protocol](https://modelcontextprotocol.io) (MCP) is a standard for exposing tools to AI agents. apijack includes a built-in MCP server that exposes all CLI commands as tools, allowing AI editors like Claude Code to interact with your API directly — listing commands, inspecting argument schemas, running operations, and building reusable routines.

The MCP server is designed to be launched by an AI editor, not run manually in a terminal.

## Starting the MCP Server

```bash
apijack mcp
```

This starts the server in stdio mode. The AI editor manages the process lifecycle. You typically do not need to run this command yourself.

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
| `list_commands` | List available CLI commands. Accepts an optional `filter` prefix to narrow results (e.g. `"todos"` or `"admin"`). |
| `describe_command` | Get the full argument schema for a command: path params, query params, body fields with types, required flags, and descriptions. |
| `run_commands` | Run one or more CLI commands sequentially. Path parameters go in the command string; flags go in `args`. Accepts a `stop_on_error` flag. |

### Routines

| Tool | Description |
|------|-------------|
| `list_routines` | List all available routines for workflow automation. |
| `run_routine` | Execute a named routine. Accepts optional `set` key-value pairs to override variables at runtime. |
| `get_routine_templates` | Get YAML routine step templates for multiple commands at once. Returns each command as a ready-to-use step with available options shown as comments. Use this when building routines. |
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

## Claude Code Plugin

The Claude Code plugin is the easiest way to use apijack with Claude Code. It installs the MCP server and two skill files that teach Claude Code how to interact with your API.

### Installing the Plugin

```bash
apijack plugin install
```

Then reload plugins in Claude Code:

```
/reload-plugins
```

### What the Plugin Installs

- **MCP server** — a bundled copy of the apijack MCP server, configured to run automatically when Claude Code starts a session
- **Skill files** — two SKILL.md files that activate automatically when you describe what you want to do

The plugin stores its data in `~/.apijack/` and registers itself in `~/.claude/`.

### Skills

#### `setup-api`

Activates when you want to connect apijack to an API — configuring environments, generating the CLI, or switching between configs.

This skill guides Claude Code through using the `setup` MCP tool, which handles credential storage and auto-generates the CLI from the OpenAPI spec. It also covers multi-environment setup, the `generate` command, and troubleshooting common errors.

Example prompts that activate this skill:
- "Connect apijack to my API at http://localhost:8080"
- "Add a staging environment"
- "Switch to the prod config"

#### `write-routine`

Activates when you want to build YAML routines — workflow automations that chain CLI commands with variables, loops, conditions, and assertions.

This skill instructs Claude Code to use `get_routine_templates` to discover command signatures before authoring a routine, and to prefer `create_routine` + `run_routine` over issuing multiple `run_commands` calls for multi-step workflows.

Example prompts that activate this skill:
- "Write a routine that creates 20 todos and then deletes them"
- "Automate an end-to-end test for the user onboarding flow"
- "Build a workflow that seeds the database with test data"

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

A typical interaction after the plugin is installed:

1. **Discover commands** — the agent calls `list_commands` (optionally with a filter) to see what operations are available.

2. **Inspect a command** — the agent calls `describe_command` with a specific command path to get the full argument schema, including required fields, optional flags, and type information.

3. **Execute operations** — the agent calls `run_commands` with a list of commands to perform one-off operations, such as creating a resource or fetching data.

4. **Save a reusable workflow** — the agent calls `get_routine_templates` to get YAML step templates, composes them into a routine, and calls `create_routine` to save it. The routine can then be run with `run_routine` — with optional variable overrides — without any further LLM involvement.

```
User: "Create 5 test todos, then delete them all"

Agent:
  1. list_commands(filter: "todos")
  2. get_routine_templates([
       { command: "todos create", args: { "--title": "example" } },
       { command: "todos delete" }
     ])
  3. create_routine(name: "test-todos", content: <yaml>)
  4. run_routine(name: "test-todos", set: { count: "5" })
```

This approach reduces round-trips: the routine handles iteration internally rather than requiring the agent to issue N separate `run_commands` calls.
