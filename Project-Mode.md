# Project Mode

By default, apijack stores all configuration globally at `~/.<cliName>/`. Project mode lets you scope config, routines, and extensions to a specific project directory — checked into git alongside your code. This makes it easy to share routines with teammates, run consistent setups in CI/CD, and add project-specific commands or authentication.

## Global vs Project Mode

|  | Global Mode | Project Mode |
|--|-------------|--------------|
| Config | `~/.<cliName>/config.json` | `.apijack/config.json` |
| Routines | `~/.<cliName>/routines/` | `.apijack/routines/` |
| Generated files | `~/.<cliName>/generated/` | configurable via `generatedDir` |
| Activated by | default | `.apijack.json` in project root |

Project mode is activated automatically when apijack finds a `.apijack.json` file by walking up from the current working directory. Global mode is the fallback when no such file exists.

## Setting Up Project Mode

Create a `.apijack.json` file in your project root. The minimum required config just needs to be valid JSON:

```json
{}
```

A more typical setup:

```json
{
  "name": "my-api",
  "specUrl": "https://api.example.com/v3/api-docs",
  "generatedDir": "src/generated"
}
```

## Config File Format

All fields in `.apijack.json` are optional:

| Field | Type | Description |
|-------|------|-------------|
| `name` | `string` | Name of the CLI / project. When the shared `apijack` binary runs in project mode, this overrides the `programName` shown in `--help` and setup hints. It also names the project's [Claude Code skills](Claude-Code-Skills) (`{{cli}}` and the installed `<name>-<skill>` directories), which are ignored until it is set — so set it to the command your users actually type. |
| `description` | `string` | Description shown in `--help` output when running the shared `apijack` binary in project mode. Falls back to the framework default if omitted. |
| `version` | `string` | Version shown in `--version` output when running the shared `apijack` binary in project mode. Falls back to the installed `@apijack/core` version if omitted. |
| `specUrl` | `string` | URL to the OpenAPI spec used by `generate` |
| `generatedDir` | `string` | Path where generated files are written (default: `~/.<cliName>/generated/`) |
| `auth` | `string` | Auth strategy identifier (used to select from registered strategies) |
| `allowedCidrs` | `string[]` | CIDR blocks permitted to call the API (for network-restricted environments) |
| `defaultUrl` | `string` | URL pre-filled in the interactive setup prompts (default: `http://localhost:8080`). Prompt default only — it does not participate in the `<NAME>_URL` / saved-config resolution chain used for non-interactive runs. |

Example with all fields:

```json
{
  "name": "my-api",
  "description": "My API CLI",
  "version": "1.0.0",
  "specUrl": "https://api.example.com/v3/api-docs",
  "generatedDir": "src/generated",
  "auth": "bearer",
  "allowedCidrs": ["10.0.0.0/8", "192.168.1.0/24"],
  "defaultUrl": "http://localhost:7080"
}
```

## Project-Local Config

When project mode is active, environment credentials are stored in `.apijack/config.json` inside your project directory rather than in your home directory. This file contains secrets, so add `.apijack/` to `.gitignore`:

```
# .gitignore
.apijack/
```

The `.apijack/` directory is also where extension files live (see below). Commit the extension files but not the config file.

## Project-Local Routines

Place routine YAML files in `.apijack/routines/`. See [Writing Routines](Writing-Routines) for the full routine format.

```
my-project/
  .apijack.json
  .apijack/
    config.json
    routines/
      deploy.yaml
      seed-database.yaml
```

## Extension Points

apijack loads these project-local extensions from the `.apijack/` directory at startup:

| Path | Purpose |
|------|---------|
| `.apijack/auth.ts` | Custom auth strategy |
| `.apijack/commands/*.ts` | Extra CLI commands |
| `.apijack/dispatchers/*.ts` | Non-API commands invoked from routines |
| `.apijack/resolvers/*.ts` | Custom `$_*(...)` routine functions |
| `.apijack/plugins.ts` | apijack plugin registrations (`default: ApijackPlugin[]`) |
| `.apijack/error-hint.ts` | Advice added to a failed command's error |
| `.apijack/skills/<name>/SKILL.md` | Claude Code skills installed by `skills install` |
| `.apijack/aliases.json` | Project-local command aliases |
| `.apijack/settings.json` | Framework settings |

### Custom Auth — `.apijack/auth.ts`

Export an `AuthStrategy` as the default export to override the auth strategy passed to `createCli`. Useful when your project uses session-based auth, OAuth, or any mechanism not covered by the built-in strategies.

An `AuthStrategy` implements `authenticate` and `restore` (and optionally `refresh`) — see [Authentication Strategies → Custom Strategies](Authentication-Strategies#custom-strategies) for the full interface and method responsibilities. A token-exchange shape looks like this:

```ts
// .apijack/auth.ts
import type { AuthStrategy, AuthSession, ResolvedAuth } from "@apijack/core";

const myAuth: AuthStrategy = {
  async authenticate(config: ResolvedAuth): Promise<AuthSession> {
    const token = await fetchTokenFromVault(config);
    return {
      headers: { Authorization: `Bearer ${token}` },
      expiresAt: Date.now() + 300_000,
    };
  },

  async restore(cached: AuthSession): Promise<AuthSession | null> {
    // Expiry is handled by apijack via expiresAt — return null only if the
    // cached session is missing required data.
    if (!cached.headers?.Authorization) return null;
    return cached;
  },

  async refresh(_session: AuthSession, config: ResolvedAuth): Promise<AuthSession> {
    // No separate refresh endpoint — just re-authenticate. (Omitting refresh
    // entirely has the same effect.)
    return myAuth.authenticate(config);
  },
};

export default myAuth;
```

> **Note:** `.apijack/auth.ts` is imported at runtime and is not typechecked by apijack. An export that doesn't implement the interface still replaces the default strategy and fails at first use with a `TypeError` such as `strategy.authenticate is not a function` (or `strategy.restore is not a function` when a cached session exists) — run `tsc --noEmit` on the file (or keep the `: AuthStrategy` annotation and let your editor check it) to catch shape errors early. Conversely, if the file throws while being imported (syntax error, bad import path), the error is swallowed and apijack silently falls back to the default strategy.

### Custom Commands — `.apijack/commands/*.ts`

Each `.ts` file in `.apijack/commands/` can export a `CommandRegistrar` function as its default export. A registrar receives the root Commander `program` and a `CliContext`, and can attach any subcommands.

The command name defaults to the filename (without `.ts`) unless the module also exports a `name` string.

A registrar may be `async`; it is awaited before the command line is parsed, so one whose promise never settles holds up the CLI. A registrar can add more than one command, or a subcommand under a generated command group (e.g. `pets report`).

```ts
// .apijack/commands/deploy.ts
import type { CommandRegistrar } from "@apijack/core";

export const name = "deploy";

const registrar: CommandRegistrar = (program, ctx) => {
  program
    .command("deploy")
    .description("Deploy the current build")
    .action(async () => {
      // custom logic using ctx.client, ctx.config, etc.
    });
};

export default registrar;
```

#### Opt-in auth resolution

By default, `ctx.session` is lazily resolved — it stays `null` until a generated API command triggers resolution. Custom commands that read `ctx.session` directly need to opt in so the framework resolves the session before the action runs.

```ts
// .apijack/commands/whoami.ts
import type { CommandRegistrar, AuthedCliContext } from "@apijack/core";

export const name = "whoami";
export const requiresAuth = true;

const registrar: CommandRegistrar<true> = (program, ctx: AuthedCliContext) => {
  program.command("whoami").action(() => {
    // ctx.session is guaranteed non-null here
    console.log(ctx.session.headers);
  });
};

export default registrar;
```

The `CommandRegistrar<true>` generic narrows `ctx` to `AuthedCliContext` (non-null `session`). Runtime enforcement is independent of the type annotation — setting `export const requiresAuth = true` resolves the session regardless of how the registrar is typed.

`requiresAuth` covers every command the file registers, at any depth — including a subcommand added under a generated command group.

Preview modes (`--dry-run`, `-o curl`, `-o routine-step`, `--help`) skip the auth hook so command discovery stays offline. `-o curl-with-creds` still resolves, since the output includes credentials.

#### Project-wide default via `.apijack/settings.json`

To flip the default for every custom command and dispatcher in the project, create `.apijack/settings.json`:

```json
{
  "customCommands": {
    "defaults": {
      "requiresAuth": true
    }
  }
}
```

A module-level `export const requiresAuth = false` still wins over this default.

#### Persisting session mutations — `ctx.saveSession()`

If a custom command mutates `ctx.session` (e.g. after rotating a token), call `ctx.saveSession()` to write the new value to disk. Setting `ctx.session = null` and calling `ctx.saveSession()` deletes the on-disk session file — useful for logout flows.

```ts
// .apijack/commands/logout.ts
export const name = "logout";
export const requiresAuth = true;

export default (program, ctx) => {
  program.command("logout").action(async () => {
    ctx.session = null;
    await ctx.saveSession();
  });
};
```

`ctx.resolveSession()` is also available for on-demand resolution from code paths that didn't set `requiresAuth`.

#### Dry runs — `supportsDryRun`

`--dry-run`, `-o curl` and `-o curl-with-creds` hold back the requests a custom command makes through `ctx.client` (it gets the captured request back instead of a response), but the command itself still runs. A command that handles this declares it:

```ts
// .apijack/commands/sync.ts
import { writeFileSync } from "fs";
import type { CommandRegistrar } from "@apijack/core";
import type { ApiClient } from "../generated/client";   // your generatedDir

export const supportsDryRun = true;

const registrar: CommandRegistrar = (program, ctx) => {
  program.command("sync").action(async () => {
    await (ctx.client as ApiClient).deletePet(7);   // printed as a preview under --dry-run, not sent
    if (!ctx.dryRun) writeFileSync("last-sync.txt", new Date().toISOString());   // skip side effects of its own
  });
};

export default registrar;
```

- With `supportsDryRun`, each request the command makes through `ctx.client` is printed as a preview in the requested format, the way a generated command's is, and `ctx.dryRun` is `true`.
- Without it, the command runs as before, after a warning on stderr that only its `ctx.client` requests are previewed. Its own side effects happen for real. Stdout and the exit code are unchanged.
- Like `requiresAuth`, it covers every command the file registers, at any depth. A CLI with its own entry point passes `cli.command(name, registrar, { supportsDryRun: true })`.

#### A command's own `-o`

A command can declare a short `-o` of its own, e.g. `.option("-o, --out <path>")`. When the command being run, or a parent of it, declares one, it gets `-o`, and apijack's `-o <format>` is set aside for that run:

- No `-o` format applies: `mycli export -o curl` passes `curl` to the command, and the requests it makes are sent. (Requests a project file makes while it loads are still previewed.)
- `--dry-run` still applies; `ctx.dryRun` stays `false` for `-o curl`.
- An `-o` placed **before** such a command is rejected as an unknown option. That is why `-o routine-step` is best put first — see [Command Discovery](Command-Discovery).

### Custom Dispatchers — `.apijack/dispatchers/*.ts`

Each `.ts` file in `.apijack/dispatchers/` can export a `DispatcherHandler` as its default export. Dispatchers intercept command execution by name, letting you override or wrap the default behavior for specific operations.

The dispatcher is keyed by the filename (without `.ts`) unless the module exports a `name` string.

```ts
// .apijack/dispatchers/resources-create.ts
import type { DispatcherHandler } from "@apijack/core";

export const name = "resources-create";

const handler: DispatcherHandler = async (args, positionalArgs, ctx) => {
  // Pre-processing
  console.log("Creating resource with args:", args);

  // Delegate to the default dispatcher or implement directly
  return ctx.dispatch("resources-create", args, positionalArgs);
};

export default handler;
```

Dispatchers use the same `requiresAuth` opt-in as custom commands. Set `export const requiresAuth = true` (or rely on `.apijack/settings.json`) to have the framework resolve `ctx.session` before the handler runs, and type the handler as `DispatcherHandler<true>` to narrow `ctx` to `AuthedCliContext`.

### Custom Resolvers — `.apijack/resolvers/*.ts`

Each `.ts` file in `.apijack/resolvers/` can export a `CustomResolver` as its default export. Custom resolvers extend the set of `$_*(...)` functions available inside [routines](Routine-Variables#resolver-functions) — useful when you need a project-specific data source (a secrets vault, an internal service, a computed test fixture) that the built-in resolvers don't cover.

The resolver is keyed by the filename (without `.ts`) unless the module exports a `name`. **The name must start with an underscore** — routine references always use `$_name` syntax.

```ts
// .apijack/resolvers/_vault.ts
import type { CustomResolver } from "@apijack/core";

export const name = "_vault";

const vault: CustomResolver = async (argsStr, helpers) => {
  // argsStr is the raw "(...)" contents. Use helpers.resolve to interpolate
  // any $ references the caller passed in.
  const key = helpers?.resolve(argsStr ?? "") ?? "";
  return await fetchSecret(key);
};

export default vault;
```

Used from a routine:

```yaml
variables:
  api_token: "$_vault(petstore/prod/api-token)"
```

The helper receives:

- `argsStr` — the raw string between `(` and `)` in the call (may be empty)
- `helpers.resolve(value)` — a function that resolves `$`-references the caller may have passed in, using the current step's variable scope

Names that collide with a registered built-in resolver are rejected at load time with a warning. Files that fail to import are silently skipped — same as the other extension directories.

Files in any extension directory that fail to import are silently skipped. (`.apijack/error-hint.ts`, below, is the exception: it warns.)

### Error Hints — `.apijack/error-hint.ts`

When a command fails, the CLI prints one readable error on stderr and exits 1: a failed API response as a JSON object, `{ "status": 500, "body": { … } }`, and anything else as `error: <message>` (see [Building a CLI → Failed commands](Building-a-CLI#failed-commands)). `.apijack/error-hint.ts` adds advice for errors your project recognizes. Its default export gets the error as thrown, as `unknown`, and returns a string or `undefined`:

```ts
// .apijack/error-hint.ts
import type { ErrorHint } from "@apijack/core";

const errorHint: ErrorHint = (error) =>
  typeof error === "object" && error !== null && "status" in error && error.status === 503
    ? "The API is down for maintenance; try again in a few minutes."
    : undefined;

export default errorHint;
```

```
$ mycli pets list
{
  "status": 503,
  "body": "Service Unavailable",
  "hint": "The API is down for maintenance; try again in a few minutes."
}
```

- The hint becomes the JSON object's `hint` field, or a `hint: ...` line after an `error:` message. A hint function that throws is ignored.
- `import type` is erased at runtime, so this works on the global `apijack` binary without `@apijack/core` installed in the project. With the package installed (`bun add -d @apijack/core`), you can narrow with `isApiError(error)` instead.
- A file that fails to load, or loads without a function as its default export (say, only `export const errorHint = ...`), gets a warning on stderr.

Set `APIJACK_DEBUG=1` to bypass all of this and see the stack trace.

### Claude Code Skills — `.apijack/skills/`

Skills in `.apijack/skills/<name>/SKILL.md` are installed by `<cli> skills install`, alongside apijack's built-in `write-routine`. They need `name` set in `.apijack.json`; without it they are ignored with a warning. See [Claude Code Skills](Claude-Code-Skills).

```
my-project/
  .apijack.json          # { "name": "mycli", ... }
  .apijack/
    skills/
      seed-data/
        SKILL.md
```

### Framework Settings — `.apijack/settings.json`

Every key is optional:

```json
{
  "customCommands": { "defaults": { "requiresAuth": true } },
  "auth": { "refreshOn": [401] },
  "disableCommands": ["mcp"],
  "skills": { "builtin": false }
}
```

| Key | Description |
|-----|-------------|
| `customCommands.defaults.requiresAuth` | Default `requiresAuth` for every custom command and dispatcher — see [above](#project-wide-default-via-apijacksettingsjson) |
| `auth.refreshOn` | HTTP statuses that trigger a one-shot session refresh and retry — see [Session Auth](Session-Auth) |
| `disableCommands` | Optional built-in commands to leave out: `mcp` and/or `plugin`. Turning off `mcp` also turns off `plugin`. A turned-off command is missing from help and is an unknown command. Any other value is dropped with a warning |
| `skills.builtin` | `false` stops installing apijack's built-in skills with the project's own (needs `name` in `.apijack.json`) |

An invalid value is ignored with a warning. These settings apply to the shared `apijack` binary; a project with its own `bin/<cli>.ts` passes the matching `createCli` options (`customCommandDefaults`, `refreshOn`, `disableCommands`, `builtinSkills`) — see [Building a CLI](Building-a-CLI).

## When to Use Project Mode

**Team projects** — Commit `.apijack/routines/` so everyone on the team has access to the same automation workflows without manual setup.

**CI/CD pipelines** — Check in `.apijack.json` and `.apijack/routines/` so your pipeline can run `<cli> routine run deploy` with no additional configuration.

**Project-specific commands** — Use `.apijack/commands/` to add commands that only make sense in this project's context without modifying the shared CLI package.

**Project-specific auth** — Use `.apijack/auth.ts` when different projects authenticate differently (e.g., one uses an API key, another uses short-lived tokens from a vault).

**Project-specific AI guidance** — Ship `.apijack/skills/` so teammates' Claude Code sessions know your API's workflows after one `skills install`.
