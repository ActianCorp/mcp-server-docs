---
title: Write Support
description: Enable data-modifying SQL on the Actian MCP Server with query_mode, and understand the scope check and human approval that authorize every write.
---

# Write Support

By default, the Actian MCP Server permits only read queries. Set `query_mode` to `read-write` in `conf.json` to also allow Data Manipulation Language (DML) statements, that is `INSERT`, `UPDATE`, `DELETE`, and `MERGE`.

Write support remains off until it is enabled. Existing read-only deployments are not affected.

Extensions can write too, through the same authorization checks described below. See [Extensions](extensions/index.md).

For which tools accept a write, and how, see [Zen tools](tools/index.md). The `query_mode` setting and the authorization checks described below apply the same way regardless of which tool performs the write.

!!! note "How Zen Routes Writes"
    On Zen, `execute_query` never performs a write, even when `query_mode` is `read-write`. Writes
    go to `execute_write_query` and to `orm_operation`, and enabling write mode also removes
    `blob_operation` and `database_manage` from the registered [tools](tools/index.md). Zen also
    counts the rows a conditional `UPDATE`/`DELETE` matches and shows that number in the approval
    prompt.

## Enabling Write Mode

Set `query_mode` in the `conf.json` file:

| Value | Behavior |
|-------|----------|
| `read-only` | Default. Only read queries are permitted. |
| `read-write` | Read queries plus `INSERT`, `UPDATE`, `DELETE`, and `MERGE` are permitted. |

```json
{
  "query_mode": "read-write"
}
```

!!! note "Data Definition Language is always blocked"
    Enabling write mode does not permit Data Definition Language (DDL) or administrative statements. `CREATE`, `ALTER`, `DROP`, and `GRANT` are rejected, and so are `SET`, `ENABLE`, `DISABLE`, and `SELECT ... INTO`. This is not configurable. Use the database's native tools for schema changes.

## Authorizing a Write

Writes require `"query_mode": "read-write"` in `conf.json`. In that mode, every DML statement must pass two independent checks before it reaches the database. Either one can reject it.

| Check | What it requires | When it applies |
|-------|------------------|-----------------|
| `mcp:write` scope | The access token must carry the `mcp:write` scope. | Only when OAuth is enabled. A read-only server never requests or requires this scope. |
| Human approval | A person must approve the statement in the connected client. | Always, unless disabled with `write_confirmation`. |

The scope is checked first, so a caller without it is rejected before anyone is asked to approve anything. A write counts as not approved if the person declines, does not answer before the timeout, or the client cannot display the prompt at all.

```mermaid
%%{init: {'theme': 'default', 'themeVariables': {'fontSize': '18px', 'fontFamily': 'arial'}}}%%
sequenceDiagram
    participant User as User
    participant Client as MCP Client
    participant Server as MCP Server
    participant DB as Database

    Client->>Server: Write request (INSERT / UPDATE / DELETE / MERGE)
    Server->>Server: Check mcp:write
    alt Scope missing
        Server-->>Client: Rejected (authorization error)
    else Scope present
        Server->>Client: Request approval
        Client->>User: Show statement, table, and database
        alt User approves
            User-->>Client: Approve
            Client-->>Server: Approved
            Server->>DB: Run statement
            DB-->>Server: Rows affected
            Server-->>Client: Success
        else Not approved
            Client-->>Server: Not approved
            Server-->>Client: Rejected (write not approved)
        end
    end
```

The approval prompt uses the Model Context Protocol (MCP) elicitation capability, which not every client implements. If the connected client cannot display the prompt, the write is rejected, exactly as if a person had declined it. See [Connecting MCP Clients](../mcp-clients/index.md#elicitation-support-for-write-approval) for which clients support it.

To configure the `mcp:write` scope in the identity provider, see [Auth0](authentication/auth0.md) or [Keycloak](authentication/keycloak.md).

## Write Details in Server Log {#write-details-in-the-server-log}

!!! warning "Approved and rejected writes are logged with part of the data"
    When the server asks a person to approve a write, it also writes a summary of the write to the server log. It logs at `INFO` when the write is approved or declined, and at `WARNING` when the write is rejected because the prompt timed out or the client cannot show it. On Zen, the summary contains data from the request:

    - `execute_write_query`: the first 100 characters of the SQL statement, including any literal values.
    - `batch_operation`: the `WHERE` clause of a batch update or delete.
    - `orm_operation`: a preview of the statement, including the column values.

    Anyone who can read the server log can read these values.

**Workaround:** set `log_level` to `ERROR` in `conf.json`, then restart the server:

```json
{
  "log_level": "ERROR"
}
```

- `WARNING` is not enough. A write rejected because the prompt timed out, or because the client cannot show the prompt, is logged at `WARNING` with the same summary.
- `ERROR` applies to the whole server. It also hides informational messages, such as start-up and request lines, and every other warning, including the `WRITE EXECUTED WITHOUT CONFIRMATION` entries. Errors are still logged.
- `log_level` does not turn off the [call log](index.md#call-log).
- Do not set `write_confirmation` to `false` to avoid these entries. That removes the approval step for every write.

Where writes are not needed, keep `query_mode` at `read-only`. Restrict who can read the server log, for example with `docker logs` or in a log collection system.

## Skipping Approval Prompt {#skipping-the-approval-prompt}

Some clients cannot display the approval prompt. For those deployments, set `write_confirmation` to `false` in `conf.json` to run the server's built-in write tools without asking for approval:

```json
{
  "query_mode": "read-write",
  "write_confirmation": false
}
```

!!! warning "This removes human oversight of every write"
    With `write_confirmation` set to `false`, the server runs `INSERT`, `UPDATE`, `DELETE`, and `MERGE` statements as soon as they are requested. Nobody is asked first. Use it only when the client cannot prompt and unattended writes by the AI agent are acceptable.

    The `mcp:write` scope check still applies. Disabling the prompt does not grant write access to callers that lack the scope.

    This setting covers the built-in write tools only. An extension that asks for approval itself always prompts, whatever this is set to. See [Extensions](extensions/index.md#extension-security-controls).

The server records what it skipped. At startup it logs a warning banner stating that write confirmation is disabled, and it logs a warning for each write that ran without approval. Those entries name the tool only. They never include the statement text or the row values.

## Next Steps

<div class="grid cards" markdown>

- :material-database: **[Zen configuration](index.md#configuration-reference)**  
  The `query_mode` and `write_confirmation` fields for Actian Zen, which registers a different tool set per mode.

- :material-shield-check: **[Authentication](authentication/index.md)**  
  Set up the `mcp:write` scope in Auth0 or Keycloak.

- :material-connection: **[MCP clients](../mcp-clients/index.md#elicitation-support-for-write-approval)**  
  Which clients can display the write approval prompt.

</div>
