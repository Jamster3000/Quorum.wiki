# Client API

This page documents `$lib/api` - the client's API layer. This is the only place svelte frontend talks to the Rust/Tauri backend: every function wraps a Tauri `invoke` call to a Rust commmand (`src-tauri/`), which in turn talks to the Quorum server (See [[API-Reference]] for the HTTP endpoints).

---

## Structure

All these API functions are organised into multiple `.ts` files. There are no particular structure of each of these files, though expected for them to include **only** imports and functions.

### `index.ts`
The only file in `/$lib/api` that isn't actually part of the api `.ts` files is `index.ts` this imports all the API files and all functions within each one.

This is intentional to reduce the friction of a developer having to find or just **know** where an API function is located for the purpose of being able to import it.

Normally this would require something like `import {login} from "$lib/api/auth.ts"` - which of course it may not be obvious a particular API function is specificially in `auth.ts` for example. Instead, we can import `index` directly which retrospectively imports all APIs to use directly. Example: `import * as api from "$lib/index"` We can then use this import to call any API function as follows `api.login("username", "12345Password"`

## Adding a API function

### API function to existing file

If you are adding an API function to an existing `.ts` file, there is nothing extra that needs adding besides that function and anything else it might need.

### API function to new file

If you are creating a new `.ts` file in `/api` there is one extra line you need to add in `index.ts`
The line will follow the rest of the import lines in index:
```TypeScript
import * from "./yourTsScriptHere"
```