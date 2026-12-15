# CLI Command Reference

All built-in commands available in every apijack-generated CLI. Replace `<cli>` with your CLI's name (e.g., `apijack`).

---

## setup / login

**Syntax:** `<cli> setup` or `<cli> login`

Interactively configure a new environment — prompts for environment name, URL, and credentials, then saves and switches to the new environment. `login` is an alias for `setup`.

**Flags:**

| Flag | Description |
|------|-------------|
| `--allow-insecure-storage` | Allow plaintext credential storage for production (non-localhost) URLs |

**Example:**

```bash
<cli> setup
# Prompts: environment name, URL, username, password
```

In an interactive terminal where Claude Code is installed, `setup` then offers to install the CLI's [Claude Code skills](Claude-Code-Skills) (see [`skills install`](#skills-install)), unless they're installed already or you've declined before.

---

## config list

**Syntax:** `<cli> config list`

List all configured environments. The active environment is marked with `*`.

**Flags:** none

**Example:**

```
$ <cli> config list
* dev     http://localhost:8080  admin
  staging https://staging.example.com  deploy
```

---

## config switch

**Syntax:** `<cli> config switch <name>`

Switch the active environment. All subsequent commands use the URL and credentials of the named environment.

Each environment keeps its own cached session, so switching away and back doesn't log you out. To run one command against another environment without switching, use the global [`--config <name>`](#global-option---config-name).

**Arguments:**

| Argument | Description |
|----------|-------------|
| `<name>` | Name of the environment to activate |

**Flags:** none

**Example:**

```bash
<cli> config switch staging
```

---

## config clear-session

**Syntax:** `<cli> config clear-session [name] [--all]`

Delete a cached session so the next command logs in again. With no name it clears the session the next command would use: the environment selected with `--config`; otherwise the `<CLI>_URL` / `_USER` / `_PASS` credentials, if set; otherwise the active environment.

**Arguments:**

| Argument | Description |
|----------|-------------|
| `[name]` | Environment whose session to delete. An unknown name exits 1 with the list of configured environments |

**Flags:**

| Flag | Type | Description |
|------|------|-------------|
| `--all` | flag | Delete every environment's cached session. Can't be combined with a name |

**Examples:**

```bash
<cli> config clear-session
<cli> config clear-session staging
<cli> config clear-session --all
```

---

## config import

**Syntax:** `<cli> config import [alias]`

Import a pre-configured known site by alias — only credentials are required. If `alias` is omitted, an interactive menu is shown. Only available when the CLI is built with `knownSites` configured.

**Flags:**

| Flag | Type | Description |
|------|------|-------------|
| `--user <email>` | string | Email for authentication (skips prompt) |
| `--password <password>` | string | Password for authentication (skips prompt) |
| `--allow-insecure-storage` | flag | Allow plaintext storage for production URLs |

**Example:**

```bash
<cli> config import production --user admin@example.com
```

---

## config update-password

**Syntax:** `<cli> config update-password [name]`

Update the stored password for an environment. Defaults to the active environment if `name` is omitted.

**Flags:**

| Flag | Type | Description |
|------|------|-------------|
| `--password <password>` | string | New password (skips prompt) |

**Example:**

```bash
<cli> config update-password staging --password newsecret
```

---

## generate

**Syntax:** `<cli> generate`

Regenerate CLI source files from the active environment's OpenAPI spec. Fetches the spec from the configured URL and writes `types.ts`, `client.ts`, `commands.ts`, and `command-map.ts` to the generated directory.

Run it again after upgrading apijack: code generated before v1.19.0 doesn't wait for a command's output to finish writing, which can cut off large piped output.

`generate` warns about each query parameter or body property whose flag collides with one of the CLI's own options (`--quiet`, `--table`, `--dry-run`, …), naming the command. The program claims `--name <value>` for itself; when its option is a switch, `--name=<value>` still reaches the command, and a routine can always set the parameter.

**Flags:** none

**Example:**

```bash
<cli> generate
```

---

## routine list

**Syntax:** `<cli> routine list [path]`

List available routines. Optionally drill into a group by providing a path prefix.

**Arguments:**

| Argument | Description |
|----------|-------------|
| `[path]` | Optional group prefix to filter by (e.g., `pets`) |

**Flags:**

| Flag | Description |
|------|-------------|
| `--tree` | Show full tree structure instead of flat list |

**Examples:**

```bash
<cli> routine list
<cli> routine list --tree
<cli> routine list pets
```

---

## routine run

**Syntax:** `<cli> routine run <name>`

Execute a routine by name. Steps are run in order; progress is printed to stdout (unless `--json` or `-s/--quiet` is passed). Exits with code 1 if any step fails.

**Arguments:**

| Argument | Description |
|----------|-------------|
| `<name>` | Routine name or path (e.g., `my-routine` or `pets/create-and-verify`) |

**Flags:**

| Flag | Type | Description |
|------|------|-------------|
| `--set <pairs...>` | `key=value` | Override routine variables at runtime; repeatable |
| `--dry-run` | flag | Print resolved commands without executing any API calls |
| `--json` | flag | Emit the `RoutineResult` as JSON to stdout (silences progress output) |
| `-s, --quiet` | flag | Print only what the routine's commands print: no banner, step lines or summary. Failures still go to stderr |

`--quiet` and `--json` can't be combined. `--quiet --dry-run` prints only the resolved commands.

**Examples:**

```bash
<cli> routine run create-pet
<cli> routine run create-pet --set pet_name=Luna --set pet_age=2
<cli> routine run create-pet --dry-run
<cli> routine run create-pet --json
<cli> routine run create-pet -s
<cli> --config staging routine run create-pet
```

---

## routine dir

**Syntax:** `<cli> routine dir`

Print the directory routine files are read from — `~/.<cli>/routines/`, or `.apijack/routines/` in [project mode](Project-Mode).

**Flags:** none

**Example:**

```bash
$ <cli> routine dir
/home/me/my-project/.apijack/routines
```

---

## routine validate

**Syntax:** `<cli> routine validate <name>`

Validate a routine YAML file for structural correctness without executing it. Exits with code 1 and prints errors if invalid.

**Arguments:**

| Argument | Description |
|----------|-------------|
| `<name>` | Routine name to validate |

**Flags:** none

**Example:**

```bash
<cli> routine validate create-pet
```

---

## routine test

**Syntax:** `<cli> routine test <name>`

Run a routine's spec (test) file. Executes the spec routine and evaluates all `assert:` blocks. Exits with code 1 if any assertion fails.

**Arguments:**

| Argument | Description |
|----------|-------------|
| `<name>` | Routine name whose spec file to run |

**Flags:**

| Flag | Type | Description |
|------|------|-------------|
| `--set <pairs...>` | `key=value` | Override variables in the spec routine; repeatable |

**Example:**

```bash
<cli> routine test create-pet
<cli> routine test create-pet --set pet_name=TestBuddy
```

---

## routine init

**Syntax:** `<cli> routine init`

Copy built-in routines (bundled with the CLI) into `~/.<cli>/routines/` so they appear in `routine list` and can be run or customized.

**Flags:** none

**Example:**

```bash
<cli> routine init
```

---

## skills install

**Syntax:** `<cli> skills install [names...]`

Install or refresh the CLI's [Claude Code skills](Claude-Code-Skills) in `~/.claude/skills/` (or `$CLAUDE_CONFIG_DIR/skills/`), each as `<cli>-<skill>`. With names, only those skills.

**Flags:**

| Flag | Type | Description |
|------|------|-------------|
| `--force` | flag | Overwrite a skill directory this CLI didn't install |

**Examples:**

```bash
<cli> skills install
<cli> skills install write-routine
```

---

## skills update

**Syntax:** `<cli> skills update`

Refresh changed skills, install ones the CLI started shipping since the last install, and remove ones it stopped shipping. `upgrade` runs this for you when skills are installed.

**Flags:** none

---

## skills status

**Syntax:** `<cli> skills status`

Show each skill's install status: `not installed`, `up to date`, `outdated`, `conflict` (a directory this CLI didn't install is in the way) or `orphaned` (installed, but no longer shipped).

**Flags:**

| Flag | Type | Description |
|------|------|-------------|
| `--json` | flag | Print as JSON |

---

## skills uninstall

**Syntax:** `<cli> skills uninstall`

Remove every skill this CLI installed. Only directories carrying this CLI's `.apijack-skill.json` marker are touched.

**Flags:** none

---

## plugins list

**Syntax:** `<cli> plugins list`

List the registered apijack plugins (e.g. `@apijack/plugin-faker`) with their version and the `@apijack/core` peer range they declare.

**Flags:** none

---

## plugins check

**Syntax:** `<cli> plugins check`

Validate registered plugins: namespaces, resolver-name collisions, and whether each plugin's peer range includes the installed `@apijack/core` version (a pre-release such as an `@next` build satisfies a range like `^1.0.0`). Exits 1 if anything is wrong.

**Flags:** none

---

## plugin install

> **Deprecated.** Use [`skills install`](#skills-install) for skills. Each `plugin` subcommand prints a deprecation note pointing to `skills install`; `plugin` is left out of the bare command listing and marked `(deprecated)` in `--help`.

**Syntax:** `<cli> plugin install`

Register this CLI as a Claude Code plugin, exposing all commands and routines as MCP tools. Builds the MCP server bundle if needed, then writes the plugin registration to `~/.claude/`. It no longer copies skills: for anyone who hasn't installed skills with `skills install` yet, it installs them that way first, then removes the plugin's old copies.

**Flags:**

| Flag | Type | Description |
|------|------|-------------|
| `--cli-invocation <args...>` | string(s) | How to invoke this CLI (default: current process argv) |
| `--generated-dir <dir>` | string | Path to the generated files directory (default: `src/generated`) |

**Example:**

```bash
<cli> plugin install
<cli> plugin install --cli-invocation bun run src/cli.ts
```

After installing, run `/reload-plugins` inside Claude Code to activate.

---

## plugin uninstall

> **Deprecated**, along with the rest of `plugin`.

**Syntax:** `<cli> plugin uninstall`

Remove the Claude Code plugin registration written by `plugin install`.

**Flags:** none

**Example:**

```bash
<cli> plugin uninstall
```

---

## plugin config add-cidr

> **Deprecated**, along with the rest of `plugin`.

**Syntax:** `<cli> plugin config add-cidr <cidr>`

Add a CIDR range to the plugin's allowed list for network access.

**Arguments:**

| Argument | Description |
|----------|-------------|
| `<cidr>` | CIDR range to allow (e.g., `192.168.1.0/24`) |

**Example:**

```bash
<cli> plugin config add-cidr 10.0.0.0/8
```

---

## plugin config remove-cidr

**Syntax:** `<cli> plugin config remove-cidr <cidr>`

Remove a CIDR range from the plugin's allowed list.

**Example:**

```bash
<cli> plugin config remove-cidr 10.0.0.0/8
```

---

## plugin config list

**Syntax:** `<cli> plugin config list`

Show the current plugin configuration as JSON.

**Example:**

```bash
<cli> plugin config list
```

---

## mcp

**Syntax:** `<cli> mcp`

Start an MCP (Model Context Protocol) server that exposes all CLI commands and routines as tools for AI agents. Requires `@modelcontextprotocol/sdk` to be installed. See [MCP Server Integration](MCP-Server-Integration).

A CLI can leave out `mcp` (and with it `plugin`) through `disableCommands` — see [Building a CLI](Building-a-CLI#optional-fields) or [Project Mode](Project-Mode#framework-settings--apijacksettingsjson).

**Flags:** none

**Example:**

```bash
<cli> mcp
```

---

## upgrade

**Syntax:** `<cli> upgrade`

Check npm for the latest version of `@apijack/core` and install it if a newer version is available. Afterwards it refreshes installed [Claude Code skills](Claude-Code-Skills), and re-runs `plugin install` if the old Claude Code plugin is installed (unless `mcp` or `plugin` is turned off with `disableCommands`).

**Flags:** none

**Example:**

```bash
<cli> upgrade
```

---

## Global option: `--config <name>`

**Syntax:** `<cli> --config <name> <command> [args...]`

Run a single invocation against any environment in `config.json`, without changing the active one.

```bash
<cli> --config staging pets list
<cli> --config staging routine run create-pet --set pet_name=Luna   # every step and sub-routine uses staging
```

- Uses that environment's URL, credentials, auth type, `sessionAuth` / `refreshOn` and its own session file. It wins over `<CLI>_URL` / `_USER` / `_PASS`.
- It goes before the command; `--config=<name>` works too. A `--config` after the command belongs to that command (e.g. a generated flag for an API field named `config`); a command without one rejects it with a hint to move it.
- An unknown name fails with the list of configured environments.
- `<cli> --config <name> mcp` passes the environment on to every CLI call the MCP server makes.
- Programmatic: `runRoutine(name, { config: '<name>' })`, or `createCli({ environment: '<name>', ... })` (a leading `--config` still wins).

---

## Global Flags (Generated API Commands)

These flags apply to generated API commands (commands produced by `generate`, not the built-in commands above). They can go before or after the command.

| Flag | Values | Description |
|------|--------|-------------|
| `-o <format>` | `json`, `table`, `quiet`, `routine-step`, `curl`, `curl-with-creds` | Set output format |
| `--dry-run` | — | Preview the API request without executing it |

### Output Formats

| Value | Description |
|-------|-------------|
| `json` | Pretty-printed JSON (default) |
| `table` | Render response as a table (an array of objects; anything else falls back to JSON with a warning) |
| `quiet` | Suppress all output |
| `routine-step` | Print the YAML step definition for use in a routine instead of executing |
| `curl` | Print a `curl` command equivalent to the request (credentials omitted) |
| `curl-with-creds` | Print a `curl` command with credentials included |

An unknown format (e.g. `-o yaml`) exits 1 before any request is sent, listing the valid ones. A CLI built with `outputModes` that leaves out `table` or `quiet` rejects that format too; the CLI may also offer `--table` / `--quiet` switches (see [Building a CLI](Building-a-CLI#optional-fields)).

Tables are coloured only when written to a terminal; piped to another program or a file they are plain text, and `NO_COLOR` turns colour off. Output piped to another program arrives whole, however large, and a reader that stops early (`| head`) is not an error.

A query parameter the spec marks `required` is a required flag: a command missing it is rejected before any request is sent, including under `--dry-run`, `-o curl` and `-o routine-step`.

**Example:**

```bash
<cli> pets list -o table
<cli> -o routine-step pets create --name Buddy
<cli> pets get 1 -o curl
<cli> pets list --dry-run
<cli> pets list | jq '.[].name'
```

### Project commands and `-o`

A project command that declares a short `-o` of its own (e.g. `-o, --out <path>`) gets it: for that command, `-o` is the command's option and no output format applies. An `-o` placed *before* such a command is rejected. Put `-o routine-step` before a command (`<cli> -o routine-step pets get 1`) so it is never passed to a command by mistake.

Under `--dry-run`, `-o curl` or `-o curl-with-creds`, a project command's requests through `ctx.client` are held back. A command that doesn't declare `supportsDryRun` still runs, after a warning on stderr — see [Project Mode](Project-Mode#dry-runs--supportsdryrun).

---

## Failed commands

A command that fails exits 1 and reports the error on stderr, after anything it already printed on stdout. A failed API response is printed as one JSON object, with the body parsed when it is JSON:

```
$ <cli> pets get 999
{
  "status": 404,
  "body": {
    "error": "Pet not found"
  }
}
```

Anything else is a single `error: <message>` line (a failed connection also names the URL). A CLI may add a `hint` field or `hint:` line with advice — see [Project Mode](Project-Mode#error-hints--apijackerror-hintts). Set `APIJACK_DEBUG=1` to get the stack trace instead; an empty value, `0` and `false` leave it off.
