# Recommended Gitignore

When using [project mode](Project-Mode), some files in `.apijack/` should be committed (routines, extensions) and some should not (credentials, sessions, generated code).

## Recommended patterns

```gitignore
# Credentials and sessions — never commit
.apijack/config.json
.apijack/sessions/
# Written by releases before per-environment sessions; drop once the file is deleted
.apijack/session.json

# Generated CLI code — regenerate with `apijack generate`
.apijack/generated/

# Local overrides — developer-specific settings
.apijack/**/*.local*
```

## What to commit

| Path | Commit? | Why |
|------|---------|-----|
| `.apijack.json` | Yes | Project config — shared with the team |
| `.apijack/routines/` | Yes | Workflow automations — shared with the team |
| `.apijack/auth.ts` | Yes | Custom auth strategy |
| `.apijack/commands/` | Yes | Custom CLI commands |
| `.apijack/dispatchers/` | Yes | Custom dispatchers |
| `.apijack/error-hint.ts` | Yes | Advice for errors the project recognizes |
| `.apijack/skills/` | Yes | The project's Claude Code skills, installed by `skills install` |
| `.apijack/settings.json` | Yes | Framework settings (e.g. `disableCommands`) |
| `.apijack/config.json` | **No** | Contains credentials |
| `.apijack/sessions/` | **No** | One session file per environment (tokens/cookies). It also ignores itself via its own `.gitignore` |
| `.apijack/session.json` | **No** | Written by releases before per-environment sessions; no longer read or written. Delete it |
| `.apijack/generated/` | **No** | Regenerated from the API spec |
| `.apijack/**/*.local*` | **No** | Developer-specific overrides |

## Minimal gitignore

If you prefer a simpler approach, ignore just the sensitive files:

```gitignore
.apijack/config.json
.apijack/sessions/
# Written by releases before per-environment sessions; drop once the file is deleted
.apijack/session.json
```

## Full lockdown

If you don't want any `.apijack/` files committed (e.g., single-developer project where routines are personal):

```gitignore
.apijack/
```

