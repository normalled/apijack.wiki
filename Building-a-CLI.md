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

await cli.main();
```

Save this as your entry point (e.g. `src/index.ts`), then run `petstore generate` against a live server to produce the generated files. After that the CLI works standalone from the generated output.

End the entry point with `await cli.main()`, not `cli.run()`: `main()` also reports a failed command readably and exits 1 — see [Failed commands](#failed-commands).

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

Which of the `table` and `quiet` output formats the CLI offers. Listing `table` also registers a `--table` flag, and listing `quiet` a `--quiet` flag; `-o` wins when both are given. `-o json` is always accepted. A format left out is rejected by `-o` like any unknown one.

When `outputModes` is omitted (as on the shared `apijack` binary), `-o table` and `-o quiet` both work, but no `--table` / `--quiet` flags are registered.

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

**`errorHint?: (error: unknown) => string | undefined`**

Advice for an error your CLI recognizes, added to what `cli.main()` prints when a command fails. See [Failed commands](#failed-commands).

**`disableCommands?: ('mcp' | 'plugin')[]`**

Optional built-in commands this CLI doesn't register. A turned-off command is missing from help, and running it is an unknown-command error.

```typescript
const cli = createCli({
  name: "mycli",
  // ...
  disableCommands: ["mcp"],
});
```

- Turning off `mcp` also turns off `plugin`, which registers the MCP server with Claude Code.
- With `plugin` off, `upgrade` and the startup update prompt no longer re-run `plugin install`.
- Only `mcp` and `plugin` can be turned off.

Projects on the shared `apijack` binary set `disableCommands` in `.apijack/settings.json` instead — see [Project Mode](Project-Mode#framework-settings--apijacksettingsjson).

**`skillsDir?: string`**

Directory of your CLI's own Claude Code skills (`<name>/SKILL.md`), installed by `<cli> skills install` alongside apijack's built-in `write-routine`. See [Claude Code Skills](Claude-Code-Skills).

**`builtinSkills?: boolean`**

Ship apijack's built-in skills alongside `skillsDir`. Defaults to `true`; set `false` to install only your own.

**`refreshOn?: number[]`**

HTTP statuses that make the generated client refresh the session and retry the request once, for any auth strategy. Takes precedence over `sessionAuth.refreshOn` — see [Session Auth](Session-Auth).

**`environment?: string`**

A `config.json` environment to use instead of the active one. A leading `--config <name>` on the command line still wins — see [Managing Environments](Managing-Environments).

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

await cli.main();
```

The `CommandRegistrar` type signature is:

```typescript
type CommandRegistrar = (program: Command, ctx: CliContext) => void;
```

A registrar may be async; it is awaited before the command line is parsed, so a registrar whose promise never settles holds up the CLI.

Custom commands are registered after the generated API commands, so they appear alongside them in help output. A registrar can also add a subcommand to a generated command group.

`cli.command()` takes an optional third argument:

```typescript
cli.command("sync", registerSyncCommand, { requiresAuth: true, supportsDryRun: true });
```

- `requiresAuth` — resolve the session before the command's action runs (see [Project Mode](Project-Mode#opt-in-auth-resolution)).
- `supportsDryRun` — the command handles `--dry-run`, `-o curl` and `-o curl-with-creds`: it checks `ctx.dryRun` and skips its own side effects, and its `ctx.client` requests are printed as previews. Without it, such a run prints a warning on stderr and the command runs anyway — see [Project Mode](Project-Mode#dry-runs--supportsdryrun).

Both cover every command the registrar adds, at any depth.

A command can declare a short `-o` of its own (e.g. `-o, --out <path>`). When it does, that command (and its subcommands) gets `-o`, and apijack's `-o <format>` is set aside for that run: `-o curl` is passed to the command and its requests are sent. `--dry-run` still applies, and an `-o` placed before such a command is rejected.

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

`cli.main()` parses `process.argv` via Commander and executes the matched command. It is always the last call in your entry point:

```typescript
await cli.main();
```

When invoked with no arguments or with `--help`, it shows a formatted help screen that separates built-in commands from generated API command groups.

`cli.run()` does the same but rejects when the command fails, instead of reporting the error and exiting. Use it from code that handles the error itself, such as a test or a wrapper with its own output; the exported `formatCliError(error, errorHint?)` gives it the same text `main()` would print.

## Failed commands

When a command fails, `cli.main()` prints one readable error on stderr, after anything the command already printed on stdout, and exits 1. There is no stack trace.

A failed API response is a single JSON object, with the response body parsed when it is JSON:

```json
{
  "status": 404,
  "body": {
    "error": "Pet not found"
  }
}
```

Anything else is `error: <message>` (a failed connection also names the URL):

```
error: Unable to connect. Is the computer able to access the url? (http://localhost:3459/pets)
```

Set `APIJACK_DEBUG=1` to skip this and let the runtime print the uncaught error with its stack trace. An empty value, `0` and `false` leave it off.

### Error hints

`errorHint` adds advice for errors your CLI recognizes. It gets the error as thrown, as `unknown`, and returns a string or `undefined`. The string becomes a `hint` field in the JSON object, or a `hint: ...` line after the message. A hint function that throws is ignored.

A failed API response is an `ApiError` (`{ status, body }`); narrow to it with `isApiError()`:

```typescript
import { createCli, isApiError, BasicAuthStrategy } from "@apijack/core";

const cli = createCli({
  name: "mycli",
  // ...
  errorHint: (error) =>
    isApiError(error) && error.status === 503
      ? "The API is down for maintenance; try again in a few minutes."
      : undefined,
});

await cli.main();
```

```json
{
  "status": 503,
  "body": "Service Unavailable",
  "hint": "The API is down for maintenance; try again in a few minutes."
}
```

A thrown fetch `Response` is reported as JSON too, with `status`, `statusText` and `url` in place of the body. Projects on the shared `apijack` binary use `.apijack/error-hint.ts` instead — see [Project Mode](Project-Mode#error-hints--apijackerror-hintts).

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
| `routine dir` | Print the directory routine files are read from |
| `skills install` / `update` / `status` / `uninstall` | Manage the CLI's Claude Code skills — see [Claude Code Skills](Claude-Code-Skills) |
| `mcp` | Start a Model Context Protocol server exposing all commands as tools |
| `plugin install` | (deprecated) Register the Claude Code plugin for the MCP server |
| `upgrade` | Upgrade the CLI to the latest version |

`mcp` and `plugin` can be left out with [`disableCommands`](#optional-fields).

All API commands generated from the OpenAPI spec are also registered automatically once `generate` has been run.

## Related pages

- [Quickstart](Quickstart) — connect to an API and generate a CLI in under 5 minutes
- [Writing Routines](Writing-Routines) — build multi-step workflow automations
- [Command Discovery](Command-Discovery) — use `-o routine-step` to discover command signatures
- [Claude Code Skills](Claude-Code-Skills) — ship your CLI's own Claude Code skills
- [Managing Environments](Managing-Environments) — configure dev, staging, and prod environments
