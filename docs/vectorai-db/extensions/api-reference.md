---
title: API Reference
description: The extension API functions that apply on a VectorAI DB server, with signatures and return values.
---

# API Reference

Everything an extension needs is importable from `actian_mcp_server.extension_api`. On a VectorAI DB server the functions to use are `get_current_user`, `get_current_scopes`, `has_scope`, and `request_write_confirmation`. The module also exports `get_database()`, the SQL facade of the SQL plugins. It has no engine behind it here, see [SQL Facade](#sql-facade).

## Module Entry Points

Define these symbols in the extension module. For more information, see [Writing the Module](index.md#writing-the-module).

| Symbol | Signature | Notes |
|--------|-----------|-------|
| `register` | `register(server, config) -> None` | Required, synchronous. Called once at startup. Register tools, resources, and prompts on `server`. `config` is the scoped settings for the extension. |
| `setup` | `setup(config)` | Optional. Open resources at startup. May be `async` or plain. |
| `teardown` | `teardown()` | Optional. Release resources at shutdown, in reverse load order. May be `async` or plain. |

## Functions

Call these functions from the extension module.

| Symbol | Signature | Returns |
|--------|-----------|---------|
| `get_current_user` | `get_current_user() -> str \| None` | The caller's name as the server resolved it, or `None` when OAuth is off or `user_impersonation` is `false`. On a VectorAI DB server the flag only decides whether the name is resolved; the engine never sees it. Treat `None` as unknown, not as an authorization decision. |
| `get_current_scopes` | `get_current_scopes() -> frozenset[str]` | The scopes on the current request's access token, as exact strings. Empty unless OAuth is enabled and the server is in read-write mode. |
| `has_scope` | `has_scope(scope: str) -> bool` | `True` if the current token carries `scope`, matched exactly. Same availability as `get_current_scopes()`. Nothing checks `mcp:write` for an extension automatically on a VectorAI DB server, so call it before a write. See [Write Scope Enforcement](index.md#write-scope-enforcement). |
| `request_write_confirmation` | `await request_write_confirmation(description: str, details: dict \| None = None, timeout: int = 60) -> bool` | `True` only on explicit approval. A decline, cancel, timeout, or missing context returns `False`. `description` and `details` are shown to the user. |

## SQL Facade

`get_database()` returns the object that extensions on the SQL plugins use to run `SELECT` statements and transactions. On a VectorAI DB server the call succeeds, but `query()` returns `{"success": false, "error": "querying is not supported for dbms 'vectorai'"}` and `transaction()` raises. Reach the engine through its REST API instead, as shown in [Reaching the Engine](index.md#reaching-the-engine).
