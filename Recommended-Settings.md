# Recommended Settings

## `.gitignore`

When using [project mode](Project-Mode), some files in `.apijack/` should be committed (routines, extensions) and some should not (credentials, sessions, generated code).

### Recommended patterns

```gitignore
# Credentials and sessions — never commit
.apijack/config.json
.apijack/session.json

# Generated CLI code — regenerate with `apijack generate`
.apijack/generated/

# Local overrides — developer-specific settings
.apijack/**/*.local*
```

### What to commit

| Path | Commit? | Why |
|------|---------|-----|
| `.apijack.json` | Yes | Project config — shared with the team |
| `.apijack/routines/` | Yes | Workflow automations — shared with the team |
| `.apijack/auth.ts` | Yes | Custom auth strategy |
| `.apijack/commands/` | Yes | Custom CLI commands |
| `.apijack/dispatchers/` | Yes | Custom dispatchers |
| `.apijack/config.json` | **No** | Contains credentials |
| `.apijack/session.json` | **No** | Contains session tokens/cookies |
| `.apijack/generated/` | **No** | Regenerated from the API spec |
| `.apijack/**/*.local*` | **No** | Developer-specific overrides |

### Minimal gitignore

If you prefer a simpler approach, ignore just the sensitive files:

```gitignore
.apijack/config.json
.apijack/session.json
```

### Full lockdown

If you don't want any `.apijack/` files committed (e.g., single-developer project where routines are personal):

```gitignore
.apijack/
```

## Editor Config

### VS Code

Exclude generated files from search results by adding to `.vscode/settings.json`:

```json
{
  "search.exclude": {
    ".apijack/generated/**": true
  }
}
```

### JetBrains

Mark `.apijack/generated` as excluded in Project Structure settings, or add to `.idea/misc.xml`.
