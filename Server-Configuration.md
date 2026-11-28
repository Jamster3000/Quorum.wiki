# Server Configuration

The server's configuration lives in a single encrypted file: `secrets.enc` (AES-256-GCM). it is created on first server start and decrypted with the admin's passphrase at every startup. 

Configuration is **schema-driven** in the same way commands are **table-driven**. Every config field is declared exactly once - as a row in the `define_config_schema!` table in `quorum-core/src/untility/config_schema.rs` and everything else is generated from that row. 

## What configs are

Configs in `config_schema.rs` are the source of truth for what configuration of any server should look like. Any `secrets.enc` file that is missing any keys that are expected to be in config will automatically write.

## Where configuration lives

| File | Responsibility |
| --- | --- |
| `server/quorum-core/src/utility/config_schema.rs` | The schema. Single source of truth — the `define_config_schema!` table. |
| `server/quorum-core/src/utility/config.rs` | Runtime logic: loading, hot-reload, updating. Never lists fields itself. |
| `server/quorum-core/src/cli/commands/config.rs` | Shared handlers for `config`, `config:reload` and `config:reset`. Fully schema-driven. |
| `server/quorum-core/src/utility/secrets.rs` | Encryption/decryption of `secrets.enc`, passphrase prompting, first-run setup wizard. |

## The schema row

Each config is one line inside the `define_config_schema!` call.

> `define_config_schema!` includes `#[rustfmt:skip]` to stop FMT from trying to format this into a mess.

```rust
server_port, u16, 3000, "Server", false, "HTTP port the server binds to (e.g. 3000)",
jwt_secret, String, "default-insecure-secret".to_string(), "Authentication", true, "Secret key used to sign and verify JWT tokens",
```

| Field | Meaning |
| --- | --- |
| `name` | Rust field name on `ConfigFields`, and the key used in commands (e.g. `server_port`). |
| `type` | Any type implementing `FromStr + Serialize + Deserialize` (`u16`, `bool`, `String`, ...). |
| `default` | Default value or expression. Used when `secrets.enc` is created, and by `config:reset`. |
| `section` | Grouping shown in `config show` / `config keys`. Sections appear in first-appearance order. |
| `sensitive` | `true` masks the value in `config show` and `config <key>` (first 4 characters only). |
| `description` | Shown by `config keys` and `config <key>`, and becomes the field's doc comment. |
