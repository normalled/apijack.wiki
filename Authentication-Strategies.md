# Authentication Strategies

apijack has a pluggable authentication system. When you call `createCli`, you pass an `auth` option that determines how credentials are gathered during `setup` and how requests are authenticated on every subsequent CLI run.

Three built-in strategies cover the most common API auth patterns. For APIs that require session cookies or CSRF tokens, see [Session Auth](Session-Auth). For anything else you can implement the `AuthStrategy` interface directly.

---

## BasicAuthStrategy

Encodes `username:password` as Base64 and sends it as an `Authorization: Basic ...` header. Credentials entered during `setup` are cached and restored on every run — no token expiration applies.

```typescript
import { createCli, BasicAuthStrategy } from "@apijack/core";

const cli = createCli({
  name: "mycli",
  description: "My API CLI",
  version: "1.0.0",
  specPath: "/v3/api-docs",
  auth: new BasicAuthStrategy(),
});

await cli.main();
```

`setup` prompts for a username and password. Those values are stored and replayed on every request via the `Authorization` header.

---

## BearerTokenStrategy

Calls a user-supplied async function to obtain a bearer token, then sends it as `Authorization: Bearer <token>`. Supports token expiration: if the cached session has an `expiresAt` timestamp that has passed, `restore` returns `null` to force re-authentication.

**Constructor**

```typescript
new BearerTokenStrategy(
  getToken: (config: ResolvedAuth) => Promise<string>
)
```

- `getToken` — receives `{ baseUrl, username, password }` and must return the raw token string. This is where you'd call a `/token` or `/oauth/token` endpoint.

**Example**

```typescript
import { createCli, BearerTokenStrategy } from "@apijack/core";

const cli = createCli({
  name: "mycli",
  description: "My API CLI",
  version: "1.0.0",
  specPath: "/v3/api-docs",
  auth: new BearerTokenStrategy(async (config) => {
    const res = await fetch(`${config.baseUrl}/auth/token`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        username: config.username,
        password: config.password,
      }),
    });
    const { access_token } = await res.json();
    return access_token;
  }),
});

await cli.main();
```

`BearerTokenStrategy` also implements `refresh`, which simply calls `getToken` again and returns a fresh session. This is invoked automatically when `expiresAt` has passed.

---

## ApiKeyStrategy

Sends a static API key in a custom request header. Credentials never expire, so `restore` always returns the cached session unchanged.

**Constructor**

```typescript
new ApiKeyStrategy(headerName: string, apiKey: string)
```

- `headerName` — the header to set (e.g. `"X-API-Key"`)
- `apiKey` — the key value to send

**Example**

```typescript
import { createCli, ApiKeyStrategy } from "@apijack/core";

const cli = createCli({
  name: "mycli",
  description: "My API CLI",
  version: "1.0.0",
  specPath: "/v3/api-docs",
  auth: new ApiKeyStrategy("X-API-Key", process.env.MY_API_KEY!),
});

await cli.main();
```

---

## The OpenAPI Spec Does Not Configure Auth

apijack does **not** read the `components.securitySchemes` section of the OpenAPI spec. `generate` uses the spec for types, client methods, and commands only; the auth strategy is always chosen explicitly (see [OpenAPI Compatibility](OpenAPI-Compatibility) for the full list of unsupported spec features).

How the strategy is chosen:

- **`createCli()`** — the required `auth` option is the strategy (see [Building a CLI](Building-a-CLI)).
- **Shared `apijack` binary** — resolved in order: a default export from `.apijack/auth.ts` (see [Project Mode](Project-Mode#custom-auth--apijackauthts)), then an `authType` of `bearer` or `apiKey` in the active environment's `config.json` entry (`apiKey` also reads `authHeader`, default `X-API-Key`, and `apiKey` from the same entry; nothing writes `authType` for you — it is set by hand), then `BasicAuthStrategy`.

A spec that declares `type: http, scheme: bearer` (or an OAuth2 flow, or nothing at all) has no effect on which strategy runs. If your API rejects Basic credentials, pick the matching strategy above rather than inspecting the spec's security section.

---

## Custom Strategies

Implement the `AuthStrategy` interface to support any auth pattern not covered by the built-in strategies:

```typescript
interface AuthStrategy {
  authenticate(config: ResolvedAuth): Promise<AuthSession>;
  restore(cached: AuthSession, config: ResolvedAuth): Promise<AuthSession | null>;
  refresh?(session: AuthSession, config: ResolvedAuth): Promise<AuthSession>;
}
```

Supporting types:

```typescript
interface ResolvedAuth {
  baseUrl: string;
  username: string;
  password: string;
}

interface AuthSession {
  headers: Record<string, string>;
  expiresAt?: number;   // Unix ms timestamp; triggers refresh when past
  data?: Record<string, unknown>; // arbitrary extra state
}
```

### Method responsibilities

**`authenticate(config)`**

Called during `setup` (or whenever a fresh login is needed). Receives the credentials the user entered. Must return an `AuthSession` containing the headers to inject into every API request. Optionally set `expiresAt` (Unix ms timestamp) if the session has a limited lifetime.

**`restore(cached, config)`**

Called on every subsequent CLI run before making any request. Receives the `AuthSession` that was persisted from the last `authenticate` call. Return the session to reuse it, or return `null` to force a new `authenticate` call.

**`refresh(session, config)` (optional)**

Called automatically when the current session has an `expiresAt` value that is in the past. If this method is not implemented, apijack falls back to calling `authenticate` again. Return a fresh `AuthSession`.

---

## Token Refresh Lifecycle

If an `AuthSession` includes `expiresAt`, apijack checks it before each request:

1. If `Date.now() > session.expiresAt`, apijack calls `refresh()` if it is defined, otherwise calls `authenticate()` again.
2. The resulting session replaces the cached session and is persisted for the next run.
3. If `expiresAt` is absent the session is considered permanent and no refresh check is performed.

This means strategies that issue short-lived tokens should set `expiresAt` to enable transparent renewal without user interaction.

---

## Example: Session-Based Login

This custom strategy POSTs credentials to a `/login` endpoint and stores the returned session token in a cookie-style header.

```typescript
import type { AuthStrategy, AuthSession, ResolvedAuth } from "@apijack/core";
import { createCli } from "@apijack/core";

class SessionAuthStrategy implements AuthStrategy {
  async authenticate(config: ResolvedAuth): Promise<AuthSession> {
    const res = await fetch(`${config.baseUrl}/login`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({
        username: config.username,
        password: config.password,
      }),
    });

    if (!res.ok) {
      throw new Error(`Login failed: ${res.status} ${res.statusText}`);
    }

    const { sessionToken, expiresIn } = await res.json();

    return {
      headers: { Authorization: `Session ${sessionToken}` },
      expiresAt: Date.now() + expiresIn * 1000,
      data: { sessionToken },
    };
  }

  async restore(cached: AuthSession): Promise<AuthSession | null> {
    // Let the refresh lifecycle handle expiration via expiresAt.
    // Return null only if the session is missing required data.
    if (!cached.data?.sessionToken) return null;
    return cached;
  }

  async refresh(_session: AuthSession, config: ResolvedAuth): Promise<AuthSession> {
    // Re-authenticate to get a fresh session token.
    return this.authenticate(config);
  }
}

const cli = createCli({
  name: "mycli",
  description: "My API CLI",
  version: "1.0.0",
  specPath: "/v3/api-docs",
  auth: new SessionAuthStrategy(),
});

await cli.main();
```

Key points in this example:

- `expiresAt` is set using `expiresIn` (seconds) returned by the API, converted to a Unix ms timestamp.
- `data.sessionToken` is stored so `restore` can verify the cached session is valid before returning it.
- `refresh` simply delegates back to `authenticate`, which is the right choice when there is no separate refresh endpoint.
