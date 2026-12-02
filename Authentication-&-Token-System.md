This page documents Quorum's token-based authentication system. This covers how tokens are used, both refresh and access tokens, how they're ussued, refreshed, rotated and revoked.

# Ownership model

The most important thing to understand is the server and client - they both own different tokens.

|                          | Access token                              | Refresh token                                              |
| ------------------------ | ----------------------------------------- | ---------------------------------------------------------- |
| **What it is**           | A JWT proving "who you are"               | A JWT proving "you once logged in"                         |
| **Lifetime**             | Short (default 15 minutes)                | Long (default 7 days)                                      |
| **Stored server-side?**  | **No** — completely stateless             | **Yes** — SHA-256 hash stored in the `refresh_tokens` table |
| **Held by client?**      | Yes                                       | Yes                                                        |
| **Sent with normal requests?** | Yes — `Authorization: Bearer <access_token>` | **Never** — only to `/auth/refresh` and `/auth/logout` |
| **Purpose**              | Authenticate each API request cheaply     | Obtain new token pairs without re-entering a password      |

The server can verify an access token purely from its signature - it never stores that access token. The refresh token is the opposite: the server keeps state for it, because it is the thing that decides whether a long-running session is still allowed to exist.

# Token anatomy

Both tokens are HS256 JWTs generated in server/quorum-public/src/utility/jwt.rs` with these claims:

| Claim        | Meaning                                                              |
| ------------ | -------------------------------------------------------------------- |
| `sub`        | User ID (SurrealDB record ID)                                        |
| `username`   | Username at time of minting                                          |
| `exp`        | Expiry (Unix seconds)                                                |
| `iat`        | Issued-at (Unix seconds)                                             |
| `token_type` | `"access"` or `"refresh"` — endpoints reject the wrong type          |
| `jti`        | 12 random bytes, hex-encoded                                         |

The `jti` makes every token generated unique, instead of the old version of quorum where two minted tokens were byte-identical.

## Lifetimes
The lifetimes of the tokens come down to config (defaults in quorum-core/src/utility/config_schema.rs`)

Currently, those defaults are:
- `jwt_access_minutes` - default `15`
- `jwt_refresh_days` - default `7`

---

# Access-token refresh

Normally how some systems work with refresh tokens and access tokens is to not refresh the access token until the user makes a request with it.

The usual run through of that is:
```
Client sends request to server -> server sees access token expired -> responds to client with 401.

Client sends request to get a new access token -> server processes and hands a new refreshed access token.

Client receives new token -> stores it -> makes the request it previously got a 401 but using the new access token
```

But this is 3 whole round trips (RTT). We can't improve network bottlenecks without the proper architecture (which usually comes down to money). So instead, Quorum tries to reduce 3 whole RTT's with a **proactive refresh** in `client/src-tauri/src/common.rs`:

- Every time the server issues tokens (login, refresh, etc.), the response's `expires_in` is stored as an absolute deadline: `access_token_expires_at = now_ms + expires_in * 1000` in the `.auth.dat` store.
- Before every protected request, `current_access_token()` does one timestamp check: if the stored token dies within `PROACTIVE_REFRESH_MS` (30 seconds), the client refreshes first, then sends the request with the refresh token. 
- Result: the "unlucky request that hit an expired token" almost never happens. The common cost is **2 RTT** instead of the three (explained above). This means a request to the server, ideally, is very rare to ever fail/return 401 **due** to an expired access token.

---

It is important to note, the previously outlined steps that tokens usually take (with 3 RTT) is still functional within Quorum because there is always a slim chance that the `access_token` expires before the client checks for expiry. 

# Refresh and Rotation

`POST /auth/refresh`
1. Verify the JWT - signature, expiry and `token_type == "refresh"`.
2. Reuse detection - see below.
3. Validate against database - the hash must exist, belong to the user, and be neither revoked nor expired.
4. Rotate:
    - Generate a new refresh token (which refreshes the 7-day expiry window) and store it.
    - Revoke the presented one.
    - Mint a new access token.

The store-then-revoke ordering is deliberate: if the server crashes between the two writes, the old token is still usable.

---

# Reuse detection

Because refresh tokens are single-use, presenting an already-revoked refresh token means it was used twice - the client's copy was rotated away, which means only a thief could still have the old one.

---

# Diagram of how the whole process flows

## Client side

<img width="687" height="1002" alt="Clientside token handling" src="https://github.com/user-attachments/assets/e218776b-6e98-477e-a989-8be8a7a61a35" />

## Server side

<img width="499" height="592" alt="server side token handling" src="https://github.com/user-attachments/assets/2ebff659-3ccf-4567-a7e2-1584d353ef8d" />
