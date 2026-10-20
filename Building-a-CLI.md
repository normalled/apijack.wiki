# Building a CLI

apijack is a framework for building full-featured API CLIs. You provide an OpenAPI spec URL and an auth strategy; apijack generates a typed client, a Commander-based command tree, a routine engine, and an MCP server — all wired together and ready to ship.

This guide is for developers who want to embed apijack in their own project rather than use the standalone `apijack` CLI.

## Installation

```bash
bun add @apijack/core
```

Or with npm:

```bash
npm install @apijack/core
```

## Minimal example

The simplest working CLI needs a name, a description, a version, the path where your API serves its OpenAPI spec, and an auth strategy:

```typescript
import { createCli, BasicAuthStrategy } from "@apijack/core";

const cli = createCli({
  name: "petstore",
  description: "Petstore API CLI",
  version: "1.0.0",
  specPath: "/v3/api-docs",
  auth: new BasicAuthStrategy(),
});

await cli.run();
```

Save this as your entry point (e.g. `src/index.ts`), then run `petstore generate` against a live server to produce the generated files. After that the CLI works standalone from the generated output.

## Configuration options

All options are defined by the `CliOptions` interface exported from `@apijack/core`.

### Required fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | `string` | CLI binary name. Also determines the config directory: `~/.{name}/` |
| `description` | `string` | Shown in `--help` output |
| `version` | `string` | Shown in `--version` output |
| `specPath` | `string` | Path on the API server where the OpenAPI spec is served (e.g. `/v3/api-docs`) |
| `auth` | `AuthStrategy` | Authentication strategy instance — see [Auth strategies](#auth-strategies) below |

### Optional fields

**`programName?: string`**

Display-only name used in `--help`, the setup banner, and `Run '<cli> setup'` hints. Defaults to `name`. Lets a downstream CLI delegating to the shared `apijack` binary brand its own user-facing output without altering on-disk paths or the env-var prefix.

**`sessionAuth?: SessionAuthConfig`**

Opt-in cookie / CSRF flow config. When present, `createCli()` automatically wraps the `auth` strategy in a `SessionAuthStrategy`. See [Session Auth](Session-Auth) for the full config shape, including `refreshOn` for stale-session recovery and `dropBaseHeaders` for stateful backends.

**`customCommandDefaults?: { requiresAuth?: boolean }`**

Default for project-extension commands and dispatchers in `.apijack/commands/` and `.apijack/dispatchers/`. When `requiresAuth: true`, every custom command/dispatcher resolves the session before its action runs unless the module explicitly opts out via `export const requiresAuth = false`. Equivalent to `{ "customCommands": { "defaults": { "requiresAuth": true } } }` in `.apijack/settings.json` — see [Project Mode](Project-Mode#opt-in-auth-resolution).

**`outputModes?: string[]`**

Custom output format names to expose as CLI flags. When `table` is included, a `--table` flag is registered. When `quiet` is included, a `--quiet` flag is registered. Defaults to `['json', 'table', 'quiet']`.

**`generatedDir?: string`**

Directory where `generate` writes (and where `run` reads) the generated files. Defaults to `src/generated` relative to `process.cwd()`.

**`knownSites?: Record<string, { url: string; description: string; group?: string }>`**

Predefined environments shown during `setup` and `config add`. Useful for shipping a CLI that knows about your dev, staging, and prod environments out of the box.

```typescript
knownSites: {
  production: { url: "https://api.example.com", description: "Production" },
  staging:    { url: "https://staging.api.example.com", description: "Staging", group: "internal" },
}
```

**`setupHook?: () => Promise<void>`**

Async function called after `setup` completes successfully. Use this to run post-setup steps like generating the CLI automatically.

**`builtinRoutinesDir?: string`**

Path to a directory of YAML routine files bundled with your CLI. These are available to users without them having to install anything — `routine init` copies them into the user's routines directory.

**`preDispatch?: (command: string, args: Record<string, unknown>, ctx: CliContext) => Promise<void>`**

Hook called before every command dispatch. Receives the command path, the resolved arguments, and the full `CliContext`. Use this for logging, telemetry, or injecting common arguments.

```typescript
preDispatch: async (command, args, ctx) => {
  console.error(`[audit] ${command}`, args);
},
```

**`allowedCidrs?: string[]`**

IP ranges (in CIDR notation) treated as internal networks for credential storage. When the active environment's URL resolves to an address in one of these ranges, credentials are stored without additional warnings.

**`configPath?: string`**

Override the default config file location (`~/.{name}/config.json`). Useful for testing or for CLIs that need to store config in a non-standard location.

**`defaultUrl?: string`**

URL pre-filled in the interactive setup prompts — both `<cli> setup` and the first-run prompt shown when no environment is configured yet. Defaults to `http://localhost:8080`. Set it when the wrapped API listens somewhere else, so new users aren't handed a URL that can't connect:

```typescript
const cli = createCli({
  name: "mycli",
  // ...
  defaultUrl: "http://localhost:7080",
});
```

This is a prompt default only. It does not participate in the `MYCLI_URL` → saved-config resolution chain used for non-interactive runs, so a CLI with no configured environment still fails with the usual "Run `mycli setup`" message rather than silently attempting a request. Projects using the shared `apijack` binary can set the same value as `defaultUrl` in `.apijack.json` — see [Project Mode](Project-Mode).

## Auth strategies

apijack ships three built-in strategies:

```typescript
import { BasicAuthStrategy, BearerTokenStrategy, ApiKeyStrategy } from "@apijack/core";

// HTTP Basic auth — pairs with the built-in `setup` flow, which prompts for
// username and password and persists them in the env config
new BasicAuthStrategy()

// Bearer token — constructor takes a getToken callback; the setup flow stores
// the token under `password`, so reading `config.password` is the common shape
new BearerTokenStrategy(async config => config.password)

// API key in a custom header — constructor takes (headerName, apiKey)
new ApiKeyStrategy("X-API-Key", process.env.API_KEY ?? "")
```

For session-based or OAuth flows, implement the `AuthStrategy` interface:

```typescript
import type { AuthStrategy } from "@apijack/core";

const myStrategy: AuthStrategy = {
  // ... implement the interface
};
```

## Custom commands

Use `cli.command()` to register additional Commander subcommands. The registrar receives the root `Command` instance and a `CliContext` with the authenticated client and session.

```typescript
import { createCli, BasicAuthStrategy } from "@apijack/core";
import type { CommandRegistrar } from "@apijack/core";

const cli = createCli({
  name: "petstore",
  description: "Petstore API CLI",
  version: "1.0.0",
  specPath: "/v3/api-docs",
  auth: new BasicAuthStrategy(),
});

const registerReportCommand: CommandRegistrar = (program, ctx) => {
  program
    .command("report")
    .description("Generate a summary report")
    .action(async () => {
      const data = await ctx.client.getPets({});
      console.log(`Total pets: ${data.length}`);
    });
};

cli.command("report", registerReportCommand);

await cli.run();
```

The `CommandRegistrar` type signature is:

```typescript
type CommandRegistrar = (program: Command, ctx: CliContext) => void;
```

Custom commands are registered after the generated API commands, so they appear alongside them in help output.

## Custom dispatchers

The routine engine dispatches commands by name through a `CommandDispatcher`. Use `cli.dispatcher()` to override how a specific command is handled when invoked from a routine.

```typescript
cli.dispatcher("report", async (args, positionalArgs, ctx) => {
  // Custom dispatch logic — runs when a routine step uses `command: report`
  const data = await ctx.client.getPets({});
  return { total: data.length };
});
```

The `DispatcherHandler` type signature is:

```typescript
type DispatcherHandler = (
  args: Record<string, unknown>,
  positionalArgs: unknown[],
  ctx: CliContext,
) => Promise<unknown>;
```

## Running

`cli.run()` parses `process.argv` via Commander and executes the matched command. It is always the last call in your entry point:

```typescript
await cli.run();
```

When invoked with no arguments or with `--help`, it shows a formatted help screen that separates built-in commands from generated API command groups.

## What's included automatically

Every CLI built with apijack includes these commands without any additional configuration:

| Command | Description |
|---------|-------------|
| `setup` / `login` | Interactive credential configuration |
| `config list` | List configured environments |
| `config switch <name>` | Switch the active environment |
| `generate` | Fetch the OpenAPI spec and regenerate the CLI |
| `routine list` | List available routines |
| `routine run <name>` | Execute a routine |
| `routine validate <name>` | Validate a routine's YAML structure |
| `routine test <name>` | Run a routine's spec/test file |
| `mcp` | Start a Model Context Protocol server exposing all commands as tools |
| `plugin install` | Install a plugin |
| `upgrade` | Upgrade the CLI to the latest version |

All API commands generated from the OpenAPI spec are also registered automatically once `generate` has been run.

## Related pages

- [Quickstart](Quickstart) — connect to an API and generate a CLI in under 5 minutes
- [Writing Routines](Writing-Routines) — build multi-step workflow automations
- [Command Discovery](Command-Discovery) — use `-o routine-step` to discover command signatures
- [Managing Environments](Managing-Environments) — configure dev, staging, and prod environments
