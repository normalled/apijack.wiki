## What is apijack

apijack is a framework for generating full-featured CLIs from OpenAPI specs. It produces typed API clients, Commander-based command trees, and supports AI-agentic workflow automation via YAML routines and MCP server integration.

## Who is this for

- **CLI users** — people using a generated CLI to interact with APIs, write routines, and automate workflows
- **Developers** — people building their own CLIs with the apijack framework, configuring auth strategies, and extending with custom commands

## Start here

Pick the path that matches what you're doing:

**I want to use a CLI** that someone built with apijack
→ [Quickstart](Quickstart) → [Managing Environments](Managing-Environments) → [Writing Routines](Writing-Routines)

**I want to build a CLI** for my own API
→ [Building a CLI](Building-a-CLI) → [Authentication Strategies](Authentication-Strategies) → [Project Mode](Project-Mode)

**I want to author routines** and need detail on a specific feature
→ jump straight to [Variables](Routine-Variables), [Output Capture](Routine-Output), [Conditions & Assertions](Routine-Conditions-Assertions), [Loops](Routine-Loops), [Error Handling](Routine-Error-Handling), or [Sub-Routines](Routine-Sub-Routines)

**I want to see an end-to-end example**
→ [Petstore Example App](Petstore-Example-App)

## Install

```
bun install -g @apijack/core
```

or

```
npm install -g @apijack/core
```

## Using a CLI

- [Managing Environments](Managing-Environments)
- [Command Discovery](Command-Discovery)

## Authoring routines

- [Writing Routines](Writing-Routines) — overview and full example
- [Variables](Routine-Variables) — `$var`, `$_env`, `$_find`, `$_random_*`
- [Output Capture](Routine-Output) — chaining steps via `$alias.field`
- [Conditions & Assertions](Routine-Conditions-Assertions) — branching and validation
- [Loops](Routine-Loops) — `forEach`, `range`, with six worked examples
- [Error Handling](Routine-Error-Handling) — `continueOnError` patterns
- [Sub-Routines & Meta-Commands](Routine-Sub-Routines) — composition, `wait-until`, `session refresh`
- [Routine Testing](Routine-Testing)

## Building a CLI

- [Building a CLI](Building-a-CLI)
- [Authentication Strategies](Authentication-Strategies)
- [Session Auth](Session-Auth)
- [Project Mode](Project-Mode)
- [MCP Server Integration](MCP-Server-Integration)
- [Claude Code Skills](Claude-Code-Skills)
- [Code Generation Internals](Code-Generation-Internals)

## Reference

- [CLI Command Reference](CLI-Command-Reference)
- [Routine YAML Schema](Routine-YAML-Schema)
- [OpenAPI Compatibility](OpenAPI-Compatibility)
- [Authentication Configuration](Authentication-Configuration)
- [Recommended Gitignore](Recommended-Gitignore)
