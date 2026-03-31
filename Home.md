## What is apijack

apijack is a framework for generating full-featured CLIs from OpenAPI specs. It produces typed API clients, Commander-based command trees, and supports AI-agentic workflow automation via YAML routines and MCP server integration.

## Who is this for

- **CLI users** — people using a generated CLI to interact with APIs, write routines, and automate workflows
- **Developers** — people building their own CLIs with the apijack framework, configuring auth strategies, and extending with custom commands

## Getting Started

See the [Quickstart](Quickstart) guide or walk through the [Petstore Example App](Petstore-Example-App).

## Install

```
bun install -g @apijack/core
```

or

```
npm install -g @apijack/core
```

## User Guides

- [Managing Environments](Managing-Environments)
- [Writing Routines](Writing-Routines)
- [Command Discovery](Command-Discovery)
- [Routine Testing](Routine-Testing)

## Developer Guides

- [Building a CLI](Building-a-CLI)
- [Authentication Strategies](Authentication-Strategies)
- [Session Auth](Session-Auth)
- [Project Mode](Project-Mode)
- [MCP Server Integration](MCP-Server-Integration)
- [Code Generation Internals](Code-Generation-Internals)

## Reference

- [CLI Command Reference](CLI-Command-Reference)
- [Routine YAML Schema](Routine-YAML-Schema)
- [OpenAPI Compatibility](OpenAPI-Compatibility)
- [Authentication Configuration](Authentication-Configuration)
