# Project Mode

By default, apijack stores all configuration globally at `~/.<cliName>/`. Project mode lets you scope config, routines, and extensions to a specific project directory — checked into git alongside your code. This makes it easy to share routines with teammates, run consistent setups in CI/CD, and add project-specific commands or authentication.

## Global vs Project Mode

|  | Global Mode | Project Mode |
|--|-------------|--------------|
| Config | `~/.<cliName>/config.json` | `.apijack/config.json` |
| Routines | `~/.<cliName>/routines/` | `./routines/` (also loads global) |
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
| `name` | `string` | Name of the CLI / project |
| `specUrl` | `string` | URL to the OpenAPI spec used by `generate` |
| `generatedDir` | `string` | Path where generated files are written (default: `~/.<cliName>/generated/`) |
| `auth` | `string` | Auth strategy identifier (used to select from registered strategies) |
| `allowedCidrs` | `string[]` | CIDR blocks permitted to call the API (for network-restricted environments) |

Example with all fields:

```json
{
  "name": "my-api",
  "specUrl": "https://api.example.com/v3/api-docs",
  "generatedDir": "src/generated",
  "auth": "bearer",
  "allowedCidrs": ["10.0.0.0/8", "192.168.1.0/24"]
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

Place routine YAML files in a `routines/` directory at your project root. apijack loads these alongside any global routines from `~/.<cliName>/routines/`, so you can mix project-specific and personal routines freely.

```
my-project/
  .apijack.json
  routines/
    deploy.yaml
    seed-database.yaml
```

Routines in `routines/` are committed to git and shared with everyone on the team. See [Writing Routines](Writing-Routines) for the full routine format.

## Extension Points

apijack loads three kinds of project-local extensions from the `.apijack/` directory at startup.

### Custom Auth — `.apijack/auth.ts`

Export an `AuthStrategy` as the default export to override the auth strategy passed to `createCli`. Useful when your project uses session-based auth, OAuth, or any mechanism not covered by the built-in strategies.

```ts
// .apijack/auth.ts
import type { AuthStrategy } from "@apijack/core";

const myAuth: AuthStrategy = {
  async getHeaders() {
    const token = await fetchTokenFromVault();
    return { Authorization: `Bearer ${token}` };
  },
};

export default myAuth;
```

### Custom Commands — `.apijack/commands/*.ts`

Each `.ts` file in `.apijack/commands/` can export a `CommandRegistrar` function as its default export. A registrar receives the root Commander `program` and a `CliContext`, and can attach any subcommands.

The command name defaults to the filename (without `.ts`) unless the module also exports a `name` string.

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

Files in any extension directory that fail to import are silently skipped.

## When to Use Project Mode

**Team projects** — Commit routines in `routines/` so everyone on the team has access to the same automation workflows without manual setup.

**CI/CD pipelines** — Check in `.apijack.json` and `routines/` so your pipeline can run `<cli> routine run deploy` with no additional configuration.

**Project-specific commands** — Use `.apijack/commands/` to add commands that only make sense in this project's context without modifying the shared CLI package.

**Project-specific auth** — Use `.apijack/auth.ts` when different projects authenticate differently (e.g., one uses an API key, another uses short-lived tokens from a vault).
