---
title: Auth0 Setup Guide
description: Step-by-step guide to configure Auth0 as the OAuth identity provider for the Actian MCP Server.
---

# Configuring Auth0

Set up an Auth0 application and API to enable OAuth 2.0 and OpenID Connect (OIDC) authentication for your Actian MCP Server. After you complete these steps, you can see the credentials required for the `oauth` block in the `conf.json` configuration file.

For details on shared security concepts like TLS and user impersonation, see [Authentication Overview](index.md).


!!! info "Reference"
    [FastMCP Auth0 Integration](https://gofastmcp.com/integrations/auth0)


## Quick Start

The checklist below is the whole procedure in brief. Use it if you are already familiar with the Auth0 Dashboard. Otherwise, work through the numbered steps that follow, which give the full navigation for each item.

1. **Create an API:** Navigate to **Applications** > **APIs** > **Create API**. The **Identifier** serves as the `FASTMCP_SERVER_AUTH_AUDIENCE`.
2. **Create an Application:** Navigate to **Applications** > **Applications** > **Create Application**. Select **Machine to Machine**. Authorize it for the API when prompted. Copy the **Client ID** and **Client Secret**.
3. **Authorize the Application:** In your API's **Application Access** tab, select the permissions your application needs under both **User-Delegated Access** and **Client Access**. Select `mcp:write` for a single-database deployment. Select the per-target permissions for a multi-target deployment.

    !!! warning
        If you skip this step, Auth0 returns an `invalid_request` error.

4. **Enable Authorization Code Grant:** In **Advanced Settings** > **Grant Types**, select **Authorization Code**.
5. **Set Callback URLs:** Add `<BASE_URL>/auth/callback` to **Allowed Callback URLs**.
6. **Add write permissions**, if `query_mode` is `read-write`: use `mcp:write` for the single-database `/mcp` endpoint. For target URLs, define and grant per-target permissions. See [Step 1.1](#step-11-add-the-write-scope-read-write-deployments-only) and [Multi-Target Deployments: Per-Target Permissions](#multi-target-deployments-per-target-permissions).
7. **Update Configuration:** Add your Auth0 domain and credentials to `conf.json`.
8. **Start the server:** Launch the server using the `--transport sse` or `http` / `streamable-http` flag.

!!! tip "Multi-target deployments"
    If your configuration has a `targets` registry, configure the [per-target permissions](#multi-target-deployments-per-target-permissions). A target URL needs a matching per-target grant for reads and writes. `mcp:write` does not authorize writes to a target URL.


## Prerequisites

- An Auth0 account ([sign up free](https://auth0.com/signup)).
- An Auth0 **Tenant** (created automatically on sign-up, for example, `dev-abc123`). Every API, Application, and user you create below lives inside this tenant, and its domain (for example, `dev-abc123.us.auth0.com`) becomes part of the `FASTMCP_SERVER_AUTH_CONFIG_URL` you set in `conf.json`.
- Actian MCP Server installed and ready to run.


## Step 1: Create an Auth0 API

The **API** represents the Actian MCP Server as a protected resource in Auth0. Tokens issued by Auth0 include the API's identifier as the `audience` claim.

1. Log in to the [Auth0 Dashboard](https://manage.auth0.com/).
2. In the left sidebar, navigate to **Applications** > APIs**.
1. Select **+ Create API**.
4. Fill the form as follows:

     | Field | Value | Notes |
     |-------|-------|-------|
     | **Name** | `Actian MCP Server` | Display name (any descriptive string). |
     | **Identifier (Audience)** | `https://<mcp-server-host>:8000/mcp` | Logical identifier (may not be a reachable URL). This becomes your `FASTMCP_SERVER_AUTH_AUDIENCE`.  |
     | **Signing Algorithm** | `RS256` | Default, leave the value as is. |

5. Select **Create**.
6. On the new API, select the **Settings** tab and scroll to **RBAC Settings**.
7. Enable both of the following:

     | Setting | Why it is needed |
     |---------|------------------|
     | **Enable RBAC** | Auth0 evaluates role and permission assignments during login. |
     | **Add Permissions in the Access Token** | Auth0 adds the granted permissions to the access token, in the `permissions` claim, where the server reads them. This option is available only after you enable RBAC. |

8. Select **Save**.

You need these settings for the `mcp:write` scope and for per-target scopes in a multi-target deployment. They do not affect a read-only, single-database deployment. Enable them now so you do not have to return to this page later.

### Output of Step 1

| Config Field | Where to find it |
|---|---|
| `FASTMCP_SERVER_AUTH_AUDIENCE` | The **Identifier** that you entered, for example, `https://<mcp-server-host>:8000/mcp`. |

### Step 1.1: Add Write Scope (Read-Write Deployments Only) {#step-11-add-the-write-scope-read-write-deployments-only}

Skip this step if `query_mode` is `read-only`, or if callers use target URLs in a multi-target deployment. Target URLs use per-target permissions instead. See [Multi-Target Deployments: Per-Target Permissions](#multi-target-deployments-per-target-permissions).

For a single-database deployment that uses `/mcp`, when `query_mode` is `read-write`, the server requests `mcp:write`. It rejects any write whose token does not carry that scope. For more information, see [Write support](../write-support.md).

1. Open your API, for example `Actian MCP Server`, and select the **Permissions** tab.
2. Under **Add a Permission**, enter the following and select **+ Add**:

     | Field | Value |
     |-------|-------|
     | **Permission** | `mcp:write` |
     | **Description** | `Write access` |

3. Select the **Settings** tab and scroll to **RBAC Settings**.
4. Enable both of the following:

     | Setting | Why it is required |
     |---------|--------------------|
     | **Enable RBAC** | Auth0 evaluates role and permission assignments during login. |
     | **Add Permissions in the Access Token** | Auth0 adds the granted permissions to the access token, where the server reads them. Available only after you enable RBAC. |

5. Select **Save**.

!!! note "Defining the permission does not grant it"
    At this point `mcp:write` exists on the API, but no user holds it yet. Assign it to users through a role in [Step 4.3](#step-43-grant-the-write-scope-read-write-deployments-only).


## Step 2: Create an Auth0 Application

The **Application** represents the MCP server's OAuth client. It holds `client_id` and `client_secret` used during the OAuth handshake.

!!! note "Why Machine to Machine?"
    The MCP server's OAuth proxy (OIDCProxy) acts as a **confidential client** — it authenticates with Auth0 using a `CLIENT_ID` and `CLIENT_SECRET` pair, which is exactly the Machine to Machine pattern. The browser-based user login flow is handled between MCP clients such as Visual Studio Code, Claude Desktop, and similar, and the OIDCProxy itself. MCP clients never talk to Auth0 directly.

!!! warning "Do not use "Regular Web Application""
    Auth0 enforces PKCE validation differently for Web applications, which conflicts with the forwarding of OIDCProxy authorization requests. This causes `code_challenge: Field required` errors.

1. In the Auth0 Dashboard, navigate to **Applications** > **Applications**.
2. Select **+ Create Application**.
3. Enter the values for the following fields:

     | Field | Value |
     |-------|-------|
     | **Name** | `Actian MCP Server App` |
     | **Application Type** | Machine to Machine Applications |

4. Select **Create**.
5. When prompted, select your **Actian MCP Server** API, grant all scopes, and select **Authorize** (you can also do this later in [Step 3](#step-3-authorize-the-application-for-the-api)).
6. The application's **Quickstart** tab opens.

### Configure Application Settings

On the **Settings** tab, configure the following:

| Setting | Value | Notes |
|---------|-------|-------|
| **Allowed Callback URLs** | `https://<mcp-server-host>:8000/auth/callback` | Must exactly match `<BASE_URL>/auth/callback`. Multiple URLs can be comma-separated. |
| **Allowed Logout URLs** | `https://<mcp-server-host>:8000` | (Optional) For logout redirect |
| **Allowed Web Origins** | `https://<mcp-server-host>:8000` | (Optional) For CORS |

!!! warning "Callback URL must match exactly"
    The **Allowed Callback URLs** value must match `<FASTMCP_SERVER_AUTH_BASE_URL>/auth/callback` exactly, including scheme (`http` or `https`), host, and port. A mismatch causes Auth0 to reject the login with a `redirect_uri_mismatch` error.

Select **Save Changes**.

### Configure Grant Types

Machine to Machine applications should have **Authorization Code** enabled by default, but you should always verify since some tenants or configurations may differ.

1. On the **Settings** tab, select **Show Advanced Settings**.
2. Select the **Grant Types** tab.
3. Enable **Authorization Code** (required for the browser-based OAuth login flow).
4. Keep **Client Credentials** enabled.
5. Optionally enable **Refresh Token** for token refresh support.
6. Select **Save Changes**.

!!! warning "Authorization Code grant is required"
    Without **Authorization Code** enabled, Auth0 returns `Grant type 'authorization_code' not allowed for the client`. This grant type is enabled by default for Machine to Machine applications. If not, re-enable it.

### Output of Step 2

All values appear on the **Settings** tab of your application:

| Config Field | Where to find it in Auth0 |
|---|---|
| `FASTMCP_SERVER_AUTH_CLIENT_ID` | **Client ID** (at the top of the Settings tab) |
| `FASTMCP_SERVER_AUTH_CLIENT_SECRET` | **Client Secret** (click the eye icon to reveal) |
| `FASTMCP_SERVER_AUTH_CONFIG_URL` | Constructed from **Domain**: `https://<your-domain>/.well-known/openid-configuration` |
| `FASTMCP_SERVER_AUTH_BASE_URL` | MCP server's external URL, for example, `https://<mcp-server-host>:8000`. |

!!! tip "Finding the Domain"
    The **Domain** is shown at the top of the Settings tab, for example, `dev-abc123.us.auth0.com`. The OIDC discovery URL is always `https://<domain>/.well-known/openid-configuration`.


## Step 3: Authorize Application for API {#step-3-authorize-the-application-for-the-api}

!!! warning "This step is critical"
    Auth0 requires an explicit grant between an application and an API before it issues tokens. Without this authorization, token requests fail with `invalid_request`.

!!! note "Authorizing means selecting permissions"
    Authorizing the application means selecting, from a permission checklist, which of the API's permissions the application is allowed to request. These can include `mcp:write` for a single-database deployment and the per-target permissions for target URLs. If your API defines no permissions yet, the checklist is empty and there is nothing to select. This is expected for read-only deployments.

You can authorize from either the application's APIs tab or the API's Application Access tab:

**Option A - Authorize from Application:**

1. Navigate to **Applications** > **Applications** > **your app** > **API Access** tab. For example, `Actian MCP Server App`.
2. Select your API from the list. For example, `mcp_server` with the identifier `https://<mcp-server-host>:8000/mcp`.
3. On the **User-Delegated Access** tab, select `mcp:write` for a single-database deployment, or the needed per-target permissions for target URLs, then select **Save**.
4. Switch to the **Client Access** tab and select the permissions needed by client-credentials callers, then select **Save**.

**Option B - Authorize From API:**

1. Navigate to **Applications** > **APIs** > **your API**. For example, `mcp_server`.
2. Select the **Application Access** tab.
3. Select your application from the list. For example, `mcp_server (Test Application)`.
4. Authorize both **User-Delegated Access** and **Client Access** as described in Option A, steps 3-4.

After saving, the application row on the **Application Access** tab shows a green checkmark and "1 / 1 permissions granted" under both **User-Delegated Access** and **Client Access**.

!!! important "User-Delegated Access is required for user impersonation"
    If you plan to use `user_impersonation: true`, the application must be authorized for **User-Delegated Access**. Without it, Auth0 will not issue tokens with user identity claims (email, sub) during the Authorization Code flow, and the MCP server will not be able to extract a database username.

!!! note "This is not the same as granting the scope to a user"
    Authorizing the application means it is *allowed to request* the selected permissions. It does not mean that any particular user's token carries them. With **Enable RBAC** on, you must also grant the user's `mcp:write` or per-target permissions through a role. A grant appears in the token only when you authorize the application and assign the permission to the user.


## Turn Off Self-Registration {#turn-off-self-registration}

Do this step for all deployments, also when you do not use user impersonation. While sign-ups are allowed, anyone who reaches the Auth0 login page can create an account with any email address and get a token for this server. With user impersonation, the email address can also select an existing database user. See [User Impersonation](index.md#user-impersonation).

1. Navigate to **Authentication** > **Database** and select the connection that the application uses, for example, `Username-Password-Authentication`.
2. Turn on **Disable Sign Ups**.
3. Navigate to **Applications** > **Applications** > **your app** > **Connections** tab. Turn off every social or enterprise connection, such as Google, that lets people outside the organization sign in.

Create accounts yourself, as an administrator.


## Step 4: Create Auth0 Users (If Using User Impersonation)

If `user_impersonation` is `true`, the authenticated user's identity is forwarded to the database through `SET SESSION AUTHORIZATION`. Each Auth0 user must have a matching database account. For more information, see [User Impersonation](index.md#user-impersonation).

### Step 4.1: Create User in Auth0 {#step-41-create-the-user-in-auth0}

1. In the Auth0 Dashboard, navigate to **User Management** > **Users**.
2. Select **+ Create User**.
3. Enter the values for the following fields:

     | Field | Value | Notes |
     |-------|-------|-------|
     | **Email** | `jdoe@example.com` | Value before `@` (`jdoe`) becomes the database username |
     | **Password** | A secure password | Used for Auth0 login |
     | **Connection** | `Username-Password-Authentication` | Default database connection |

4. Select **Create**.

!!! important "Database username = email prefix"
    The MCP server extracts the database username from the **email prefix** (the value before `@`). For example, `jdoe@example.com` > `jdoe`. Ensure the email prefix exactly matches the database account name.

    **Auth0 default behaviour**: Auth0's userinfo endpoint does not return a `username` or `preferred_username` claim by default. In practice, the server uses the **email prefix** as the database username. Always create database users to match this email prefix.

!!! note "Case sensitivity"
    If the database is case-sensitive, for example, `jdoe` ≠ `Jdoe`, ensure the email prefix exactly matches the database account name.

### Step 4.2: Create Matching Database User {#step-42-create-the-matching-database-user}

Auth0 handles authentication, but HCL Informix still needs the user to exist for impersonation to work:

```sql
-- Create the user account (DB password not used — Auth0 handles authentication)
CREATE USER mcpuser with password 'mcpuser' properties user 'daemon';;

-- Grant access to the database
GRANT CONNECT TO mcpuser;

-- Grant the necessary table permissions (adjust per your schema)
GRANT SELECT ON TABLE orders TO mcpuser;
GRANT SELECT ON TABLE products TO mcpuser;

-- Set session authorization to the privleged database_user passed to mcp server in conf.json
GRANT SETSESSIONAUTH ON 'mcpuser' TO 'database_user';

```

!!! note "Federated identity caveat"
    If users sign in through Google, Microsoft Entra, SAML, or corporate SSO through Auth0, the `sub` claim looks like `google-oauth2|12345`. The server removes the provider prefix, leaving `12345`, which is unlikely to match a database account. For SSO setups, set `user_impersonation` to `false` unless you can ensure the Auth0 user profile contains a matching username.

### Step 4.3: Grant Write Scope (Read-Write Deployments Only) {#step-43-grant-the-write-scope-read-write-deployments-only}

Skip this step if `query_mode` is `read-only`.

For a multi-target deployment, do not use `mcp:write` for target URLs. Grant each user's per-target permissions in the role instead, as described in [Multi-Target Deployments: Per-Target Permissions](#multi-target-deployments-per-target-permissions). Skip the numbered `mcp:write` steps below.

For a single-database deployment, defining `mcp:write` on the API in [Step 1.1](#step-11-add-the-write-scope-read-write-deployments-only) does not give it to anyone. Auth0 issues the permission only to users who hold it through a role. Grant it to each user who is allowed to write. For target URLs, grant per-target permissions as described below.

1. In the Auth0 Dashboard, navigate to **User Management** > **Roles**.
2. Select **+ Create Role**, name it, for example `MCP Writer`, and select **Create**.
3. On the role's **Permissions** tab, select **Add Permissions**.
4. Select your API, for example `Actian MCP Server`, select the `mcp:write` permission, and add it.
5. On the role's **Users** tab, select **Add Users** and assign the users who are allowed to write.

Users without this role can still read. Their tokens do not carry `mcp:write`, so the server rejects writes to the single-database endpoint. Because you grant the permission per user, a user cannot get it by asking for it. Keycloak works differently, so if you also run Keycloak, see [which users can obtain the scope](keycloak.md#user-eligibility) there.

!!! warning "The database still decides what a user can change"
    The `mcp:write` scope permits write statements in general. It does not grant table privileges. With `user_impersonation` enabled, each write also runs as that user's own database account, so grant the matching `INSERT`, `UPDATE`, and `DELETE` privileges in the database as well. See [Step 4.2](#step-42-create-the-matching-database-user).

## Multi-Target Deployments: Per-Target Permissions

When `conf.json` contains a `targets` registry, every request to a target URL needs a matching grant in the caller's access token. Target URLs use the format documented in [Multi-Target Deployments](../multi-target.md#connect-to-a-database).

```text
actian:{host}:{instance}:{database}:{read|write}
```

The host, instance, and database segments must match the target. `*` matches exactly one complete segment. A `write` permission also grants read access to that same target. Examples:

| Permission | Grants |
|---|---|
| `actian:ifx-db.example.com:ol_informix:sales:read` | Read the `sales` database on that target. |
| `actian:ifx-db.example.com:ol_informix:sales:write` | Read and write the `sales` database on that target. |
| `actian:ifx-db.example.com:ol_informix:*:read` | Read every database on that Informix instance. |

### Define Permissions {#define-the-permissions}

1. Open the Auth0 API used as `FASTMCP_SERVER_AUTH_AUDIENCE`. Add a permission for each grant you plan to issue, such as `actian:ifx-db.example.com:ol_informix:sales:read` and `actian:ifx-db.example.com:ol_informix:sales:write`.
2. Keep **Enable RBAC** and **Add Permissions in the Access Token** enabled in the API's **RBAC Settings**. Auth0 puts granted permissions in the access token's `permissions` claim.
3. For user sign-in, assign the per-target permissions to user roles. For client-credentials callers, grant them on the application's **Client Access** tab.
4. Authorize the MCP application to request the permissions on **User-Delegated Access**, **Client Access**, or both, as needed.

Auth0 issues a permission only when you define it on the API and grant it to the user or calling application. The server rejects a request on a target URL that lacks the grant. Granting `mcp:write` alone does not authorize a target URL.


## Step 5: Assemble Final Configuration {#step-5-assemble-the-final-configuration}

### Mapping Summary

| `conf.json` Field | Auth0 Source | Example Value |
|---|---|---|
| `FASTMCP_SERVER_AUTH_CONFIG_URL` | `https://<Domain>/.well-known/openid-configuration` | `https://dev-abc123.us.auth0.com/.well-known/openid-configuration` |
| `FASTMCP_SERVER_AUTH_CLIENT_ID` | Application → Settings → **Client ID** | `wNXUdrp9aBcDeFgHiJkLmN` |
| `FASTMCP_SERVER_AUTH_CLIENT_SECRET` | Application → Settings → **Client Secret** | `a1B2c3D4e5F6g7H8i9J0...` |
| `FASTMCP_SERVER_AUTH_BASE_URL` | Your MCP server's external URL | `https://<mcp-server-host>:8000` |
| `FASTMCP_SERVER_AUTH_AUDIENCE` | API → **Identifier** | `https://<mcp-server-host>:8000/mcp` |
| `user_impersonation` | Your choice | `true` or `false` |

!!! info "Audience fallback"
    If `FASTMCP_SERVER_AUTH_AUDIENCE` is omitted, the server uses `FASTMCP_SERVER_AUTH_CLIENT_ID` as the audience. This is common for Keycloak setups, but for Auth0 you should always set an explicit audience, the Client ID will not match the API Identifier.

!!! note
    The `AUDIENCE` is a logical identifier used for token validation. It may not need be a reachable HTTPS URL.

### Example `conf.json`

```json
{
    "driver": "{Ingres}",
    "server": "@<db-host>,tcp_ip,<port>",
    "database": "mydb",
    "database_user": "<database_user>",
    "database_password": "<database_password>",
    "max_connections": 10,
    "host": "0.0.0.0",
    "port": 8000,
    "query_mode": "read-write",
    "write_confirmation": true,
    "ssl_certfile": "/app/server.crt",
    "ssl_keyfile":  "/app/server.key",
    "oauth": {
        "FASTMCP_SERVER_AUTH_CONFIG_URL": "https://<your-auth0-domain>/.well-known/openid-configuration",
        "FASTMCP_SERVER_AUTH_CLIENT_ID": "<your-client-id>",
        "FASTMCP_SERVER_AUTH_CLIENT_SECRET": "<your-client-secret>",
        "FASTMCP_SERVER_AUTH_BASE_URL": "https://<your-server-host>:8000",
        "FASTMCP_SERVER_AUTH_AUDIENCE": "<your-api-identifier>",
        "user_impersonation": true
    }
}
```

!!! note
    Replace `<db-host>` with the database server address. In a Docker container, use the host's IP address or `host.docker.internal`(not `localhost` or `127.0.0.1`, which refer to the container itself).

For TLS setup details (certificate generation, Docker deployment, trusting self-signed certs), see [HTTPS / TLS for Remote Deployments](index.md#secure-remote-deployments-with-https-and-tls).

For security best practices (file permissions, `.gitignore`, secrets management), see [Security Best Practices](index.md#security-best-practices).


## Verify Setup End-to-End {#verify-end-to-end}

After starting the MCP server container with OAuth configured:

1. Open a browser and navigate to your server's `/mcp` endpoint, for example, `https://<your-server-host>:8000/mcp`.
2. You should be **redirected to the Auth0 login page**.
3. Log in with an Auth0 user, for example, the user you created in [Step 4](#step-4-create-auth0-users-if-using-user-impersonation).
4. After logging in, Auth0 redirects you back to the MCP server with a valid token.
5. Check the server logs for `Stored database username: <username>` to confirm user impersonation is active.


## Troubleshooting

### Verify OIDC Discovery Endpoint {#verify-oidc-discovery-endpoint}

```bash
curl https://dev-abc123.us.auth0.com/.well-known/openid-configuration \
  | python3 -m json.tool
```

You should see `issuer`, `authorization_endpoint`, `token_endpoint`, `jwks_uri`, and similar.

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `code_challenge: Field required` | Auth0 Application type is "Regular Web Application". | Recreate as **Machine to Machine** application. Auth0 does not allow changing app type after creation. See [Step 2](#step-2-create-an-auth0-application). |
| `Grant type 'authorization_code' not allowed` | Machine to Machine application is missing Authorization Code grant. | Enable **Authorization Code** in Advanced Settings > Grant Types. See [Configure Grant Types](#configure-grant-types). |
| `invalid_request` when requesting a token | Application not authorized for the API. | [Step 3](#step-3-authorize-the-application-for-the-api) - authorize the application. |
| `audience mismatch` | `FASTMCP_SERVER_AUTH_AUDIENCE` does not match the API Identifier. | Ensure they are identical strings. |
| `invalid_client` | Wrong `client_id` or `client_secret`. | Re-copy from Application > Settings. |
| `KeyError` on startup (for example, `CLIENT_SECRET`). | Some OAuth fields are present but others missing. | Provide **all** required fields or remove `oauth` entirely. |
| `Could not extract username` | Token lacks `username`, `preferred_username`, or `email`. | Add email/profile scopes or set `user_impersonation: false`. |
| `unauthorized` / 401 on every request | OAuth misconfigured or token expired. | Check server logs and verify OIDC discovery URL is reachable. |
| `redirect_uri_mismatch` | Callback URL does not match `<BASE_URL>/auth/callback`. | Fix **Allowed Callback URLs** in Auth0 - scheme, host, and port must match exactly. |
| `ValueError: Issuer URL must be HTTPS` | OAuth without TLS configured. | Add `ssl_certfile`/`ssl_keyfile` and use `https://` for `BASE_URL`. |
| `ValueError: BASE_URL must start with https://` | SSL configured but `BASE_URL` still uses `http://`. | Update `BASE_URL` to `https://`. |
| `ssl.SSLError: PEM lib` | Missing cert/key env vars before Docker start. | Mount cert/key as volumes when starting the container (see [Docker Deployment](index.md#step-3-deploy-the-docker)). |
| `ERR_TLS_CERT_ALTNAME_INVALID` | Certificate missing SAN. | Regenerate with `-addext "subjectAltName=IP:<ip>"`. |
| `TypeError: fetch failed` (VS Code) | Self-signed cert not trusted by `Node.js`. | Launch Visual Studio Code with `NODE_EXTRA_CA_CERTS=/path/to/server.crt code .` |
| `Client Not Registered` (VS Code) | Server's Docker container was recreated, wiping client registrations, but Visual Studio Code caches the old client ID. | Quit Visual Studio Code, then delete stale registrations from the state DB (see [Clearing Visual Studio Code OAuth cache](#clearing-visual-studio-code-oauth-cache) below) and reopen Visual Studio Code. To prevent recurrence, mount a Docker volume for `/root/.local/share/fastmcp`. |
| `Service not found: https://...` / `access_denied` | `AUDIENCE` mismatch between client request and server config (often `http` versus `https`). | Ensure `FASTMCP_SERVER_AUTH_AUDIENCE` in `conf.json` exactly matches the Auth0 API Identifier. |
| Token validation behaves unexpectedly | OIDC endpoint is unreachable at startup. | Restart server after endpoint is accessible. |

### Clearing Visual Studio Code OAuth Cache

If the MCP server's Docker container is recreated, Visual Studio Code's cached OAuth client registration becomes stale. To clear it:

1. Quit Visual Studio Code completely (Cmd+Q on macOS, or close all windows on Linux/Windows).
2. Run the appropriate command for your OS:

    === "macOS"

        ```bash
        sqlite3 ~/Library/"Application Support"/Code/User/globalStorage/state.vscdb \
          "DELETE FROM ItemTable WHERE key LIKE '%dynamicAuth%<your-server-host>%';"
        ```

    === "Linux"

        ```bash
        sqlite3 ~/.config/Code/User/globalStorage/state.vscdb \
          "DELETE FROM ItemTable WHERE key LIKE '%dynamicAuth%<your-server-host>%';"
        ```

    === "Windows"

        ```powershell
        sqlite3 "$env:APPDATA\Code\User\globalStorage\state.vscdb" `
          "DELETE FROM ItemTable WHERE key LIKE '%dynamicAuth%<your-server-host>%';"
        ```

3. Reopen Visual Studio Code. It will re-register with the server automatically.

Replace `<your-server-host>` with your server's IP or hostname, for example, `35.185.60.76`. This only clears the registration for that specific server.

!!! tip "Prevent recurrence"
    Mount a Docker volume for the server's OAuth state, so client registrations survive container recreation:
    ```bash
    docker run ... -v mcp-auth-data:/root/.local/share/fastmcp ...
    ```

### Token Expiration

Auth0 tokens have a configurable lifetime:

1. Navigate to **Applications** > **APIs** > **your API** > **Settings**.
2. Check **Token Expiration (Seconds)**. Default is 86400 (24 hours).
3. Adjust as needed.

!!! note
    Token refresh is handled automatically by the OAuth flow when using browser-based authentication.


## Staging Versus Production

| Environment | Recommendation |
|---|---|
| **Development** | Use a free Auth0 tenant. |
| **Staging / Production** | Use a dedicated Auth0 tenant or separate Application and API. Always use HTTPS for `BASE_URL` and callback URLs. |
