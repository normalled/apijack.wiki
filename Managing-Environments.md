# Managing Environments

## Overview

apijack supports multiple named environments per CLI. You can configure separate environments for local development, staging, and production, then switch between them with a single command. Each environment has its own URL and credentials.

## Creating an environment

Run `apijack setup` (or `apijack login`, which is an alias) to interactively configure a new environment:

```
$ apijack setup

apijack Setup

Environment name [default]: dev
URL [http://localhost:8080]: http://localhost:3459
Username/Email: admin
Password: ********

Credentials verified.
Saved environment 'dev' to ~/.apijack/config.json
Switched to 'dev'
```

The prompts:

- **Environment name** — a label for this environment (e.g. `dev`, `staging`, `prod`). Defaults to `default`.
- **URL** — the base URL of the API.
- **Username/Email** and **Password** — credentials used for authentication.

After saving, apijack verifies the credentials by making a request to the API. If verification fails (e.g. the server is not yet running), the credentials are saved anyway and used when the server becomes available.

The new environment is immediately set as active.

In an interactive terminal where Claude Code is installed, `setup` then offers to install the CLI's [Claude Code skills](Claude-Code-Skills), unless they're installed already or you've declined before.

## Listing environments

```
$ apijack config list
* dev     http://localhost:3459     admin
  staging https://staging.example.com  deploy
  prod    https://api.example.com   deploy
```

The active environment is marked with `*`. Each line shows the environment name, URL, and username.

If no environments are configured, the command prints a prompt to run `apijack setup`.

## Switching environments

```
$ apijack config switch staging
Switched to 'staging'
```

All subsequent commands use the URL and credentials of the new active environment. If the environment name does not exist, the command prints the available environments and exits with an error.

Each environment keeps its own cached session, so switching back doesn't log you out. `config clear-session [name] [--all]` deletes a cached session when you need a fresh login.

To run a single command against another environment without switching, put `--config <name>` before the command:

```
$ apijack --config staging pets list
```

## Credential security

apijack uses different credential storage behavior depending on whether a URL is classified as local or production.

**Local URLs** — `localhost`, `127.0.0.1`, and `::1` — have credentials stored in the config file on disk.

**All other URLs** are treated as production. Attempting to save credentials for a production URL will fail with an error:

```
Production API detected (api.example.com).
Credentials cannot be stored in plaintext for non-development environments.

Options:
  1. Use environment variables: APIJACK_URL, APIJACK_USER, APIJACK_PASS
  2. Add this network to your allowed CIDRs if it's internal
  3. Pass --allow-insecure-storage to override (not recommended)
```

### Environment variables

For production environments, supply credentials at runtime via environment variables. The variable names are derived from the CLI name, uppercased, with hyphens replaced by underscores:

| Variable | Description |
|----------|-------------|
| `{CLINAME}_URL` | API base URL |
| `{CLINAME}_USER` | Username or email |
| `{CLINAME}_PASS` | Password |

For a CLI named `myapi`:

```bash
export MYAPI_URL=https://api.example.com
export MYAPI_USER=deploy
export MYAPI_PASS=secret

myapi pets list
```

For a CLI named `my-api` (hyphen in name):

```bash
export MY_API_URL=https://api.example.com
export MY_API_USER=deploy
export MY_API_PASS=secret
```

Environment variables take priority over the config file. When all three are set, they are used regardless of what is stored in `~/.apijack/config.json`.

### --allow-insecure-storage

To force plaintext credential storage for a production URL (not recommended outside of controlled environments):

```bash
apijack setup --allow-insecure-storage
```

## CIDR allowlists (for CLI developers)

If you are building a CLI with apijack and your users connect to an internal network that is not `localhost`, you can declare those IP ranges as trusted using the `allowedCidrs` option in `createCli`. IPs matching any of the listed CIDRs will be treated as local and credentials will be stored in the config file.

```ts
import { createCli } from "@apijack/core";

const cli = createCli({
  name: "mycli",
  description: "My API CLI",
  version: "1.0.0",
  specPath: "/v3/api-docs",
  auth: new BasicAuthStrategy(),
  allowedCidrs: ["10.0.0.0/8", "192.168.0.0/16", "172.16.0.0/12"],
});
```

Any IP address matching a declared CIDR will allow plaintext storage, the same as `localhost`.

## Config file format

In **global mode** (default), environments are stored at `~/.<cliName>/config.json`:

```
~/.apijack/config.json
```

In **[project mode](Project-Mode)** (when `.apijack.json` exists in the project root), the config is stored locally at `.apijack/config.json` within the project directory. Add `.apijack/` to `.gitignore` to avoid committing credentials.

Example with multiple environments:

```json
{
  "active": "dev",
  "environments": {
    "dev": {
      "url": "http://localhost:3459",
      "user": "admin",
      "password": "password"
    },
    "staging": {
      "url": "https://staging.example.com",
      "user": "deploy",
      "password": ""
    },
    "prod": {
      "url": "https://api.example.com",
      "user": "deploy",
      "password": ""
    }
  }
}
```

Production environments have an empty `password` field in the config — the actual password is provided via the `{CLINAME}_PASS` environment variable at runtime.
