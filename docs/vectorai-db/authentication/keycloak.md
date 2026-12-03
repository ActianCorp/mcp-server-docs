---
title: Keycloak Setup Guide
description: Step-by-step guide to configure Keycloak as the OAuth identity provider for the Actian MCP Server.
---

# Configuring Keycloak

This guide shows how to create and configure a Keycloak Realm, Client, and Audience Mapper. With them, the Actian MCP Server can authenticate users through OAuth 2.0 and OpenID Connect (OIDC).

This guide also shows how to get the values for the `oauth` block in `conf.json`. For the full configuration reference and shared concepts such as TLS, user impersonation, and security practices, see [Authentication Overview](index.md).

!!! info "Generic OIDC provider"
    FastMCP uses a generic OIDC provider. It has no dedicated Keycloak class, so the server uses the `OIDCProxy` provider, which works with any OIDC-compliant identity provider.


## Quick Start

The checklist below is the whole procedure in brief. Use it if you are already familiar with the Keycloak Admin Console. Otherwise, work through the numbered steps that follow, which give the full navigation for each item.

1. **Create a realm** (or use an existing one).
2. **Create a client** with _Client authentication_ enabled and record the **Client ID** and **Client Secret**.
3. **Add an audience mapper** using the **Included Custom Audience** field to add the audience string to the token's `aud` claim. 

    !!! warning
        If you skip this step, the MCP Server rejects tokens with `audience mismatch`.

4. **(Optional)** Add a sub override mapper so that the `sub` claim contains the username instead of a UUID.
5. **Create an `mcp:write` client scope** and attach it to the client as **Optional**, if `query_mode` is `read-write`. See [Step 5](#step-5-add-the-write-scope-read-write-deployments-only).
6. **Create users** in the realm.
7. **Fill `conf.json`** with the values from [Step 1](#step-1-create-a-keycloak-realm) to [Step 3](#step-3-add-the-audience-mapper-required).
8. **Start the server** with `--transport sse` or `http` / `streamable-http`.


## Prerequisites

- A running Keycloak instance (version 22 or higher) that the MCP server can reach.
- Admin access to the Keycloak Admin Console.
- The Actian MCP Server is installed and ready for deployment.

!!! note "Keycloak version"
    This guide targets Quarkus-based Keycloak (v22+). A WildFly-based version (v17 or older) has a significantly different UI and URL structure.

!!! warning "Default admin credentials"
    If the Keycloak instance uses the default `admin` / `admin` credentials, change them through **Users** > **admin** > **Credentials** in the `master` realm.


## Step 1: Create a Keycloak Realm

A Realm is an isolated container for managing users, credentials, and roles.

1. Sign in to the Keycloak Admin Console at `http://<keycloak-host>:8080/admin`.
2. In the top-left drop-down (displaying `master`), select **Create Realm**.
3. Fill the form as follows:

    | Field | Value | Notes |
    |-------|-------|-------|
    | **Realm name** | `actian-mcp` | Any descriptive name; it appears in all OIDC URLs |
    | **Enabled** | `On` | A disabled realm rejects all logins and token requests for every client and user in it. Leave this `On`. |

4. Select **Create**.

### Output of Step 1

| Config Field | Where to find it |
|---|---|
| `FASTMCP_SERVER_AUTH_CONFIG_URL` | `http://<keycloak-host>:8080/realms/actian-mcp/.well-known/openid-configuration` |


## Step 2: Create a Keycloak Client

The client represents the MCP server’s OAuth credentials and holds `client_id` and `client_secret`.

1. In the Admin Console, select your realm from the drop-down.
2. Select **Clients** in the left panel.
3. Select **Create client**.
4. Fill the form as follows:

    | Field | Value | Notes |
    |-------|-------|-------|
    | **Client type** | `OpenID Connect` | Default |
    | **Client ID** | `actian-mcp` | Becomes both `FASTMCP_SERVER_AUTH_CLIENT_ID` and `FASTMCP_SERVER_AUTH_AUDIENCE` (after audience mapper) |

5. Select **Next**.
6. On the **Capability config** screen, configure the following values:

    | Setting | Value | Notes |
    |---------|-------|-------|
    | **Client authentication** | `On` | Makes the client _confidential_ and generates a client secret |
    | **Authorization** | `Off` | Not needed for basic OAuth |
    | **Standard flow** | Checked | Required for browser sign-in |
    | **Direct access grants** | Checked | Required for testing only |

    !!! warning "Disable direct access grants in production"
        The `password` grant (direct access grants) is not secure enough for production. Use it only for local debugging with `curl`.

7. Select **Next**.
8. On the **Login settings** screen, configure the following values:

    | Setting | Value | Notes |
    |---------|-------|-------|
    | **Root URL** | `https://<mcp-server-host>:8000` | MCP server's external URL |
    | **Valid redirect URIs** | `https://<mcp-server-host>:8000/*` | Must match the server's external URL |
    | **Web origins** | `https://<mcp-server-host>:8000` | For CORS |

9. Select **Save**.

### Get Client Secret {#get-the-client-secret}

1. After creating the client, select the **Credentials** tab.
2. Copy the **Client secret** value.

### Output of Step 2

| Config Field | Where to find it in Keycloak |
|---|---|
| `FASTMCP_SERVER_AUTH_CLIENT_ID` | **Client ID**, for example, `actian-mcp` |
| `FASTMCP_SERVER_AUTH_CLIENT_SECRET` | Clients > your client > **Credentials** tab |
| `FASTMCP_SERVER_AUTH_BASE_URL` | MCP server's external URL, for example, `https://<mcp-server-host>:8000` |


## Step 3: Add Audience Mapper (Required) {#step-3-add-the-audience-mapper-required}

!!! danger "This step is critical"
    Without the Audience Mapper, Keycloak does not include the Client ID in the token's `aud` (audience) claim, and the MCP server rejects tokens with an `audience mismatch` error.

By default, Keycloak tokens include only internal audiences such as `account`. The MCP server checks that the token's `aud` claim matches the configured `FASTMCP_SERVER_AUTH_AUDIENCE` value. You must configure Keycloak to include the audience string in the token.

!!! warning "Included Client Audience versus Included Custom Audience"
    The Audience mapper uses two audience fields:

    - **Included Client Audience** - Resolves the selected client name to its internal UUID, for example, `16f502e4-483e-4b0d-adbd-4d20e6e33e73`. It does not match the audience string that the MCP server expects and causes `audience mismatch` errors.
    - **Included Custom Audience** - Inserts the literal string, for example, `actian-mcp`. The MCP server requires it, and it is the recommended option.

1. Navigate to **Clients** and select your client, for example, `actian-mcp`.
2. Select the **Client scopes** tab.
3. Select the **`actian-mcp-dedicated`** link (listed as "Dedicated"). If you do not see the dedicated scope, check the **Mappers** tab directly.
4. Select **Configure a new mapper** or **Add Mapper**.
5. Select **Audience** (not **Audience Resolve**) from the list.

    !!! note "Audience versus Audience Resolve"
         "Audience Resolve" is a different mapper that resolves audiences dynamically. It does not hardcode the audience into `aud`. Select the **Audience** mapper.

6. Configure the following fields:

    | Field | Value | Notes |
    |-------|-------|-------|
    | **Name** | `audience-mapping` | Provide a descriptive name. |
    | **Included Client Audience** | _(leave empty)_ | Do not use this field. It resolves to an internal UUID. |
    | **Included Custom Audience** | `actian-mcp` | The literal string that must match `FASTMCP_SERVER_AUTH_AUDIENCE` in the `conf.json` file. |
    | **Add to ID token** | `Off` | This field is not required. |
    | **Add to access token** | `On` | **Required** - the MCP server checks the access token. |

7. Select **Save**.

### Verification

After adding the mapper, request a new token and decode it. The `aud` claim includes the audience string:

```bash
# Request a token
TOKEN=$(curl -s -X POST \
  "http://<keycloak-host>:8080/realms/actian-mcp/protocol/openid-connect/token" \
  -d "grant_type=client_credentials" \
  -d "client_id=actian-mcp" \
  -d "client_secret=<your-secret>" | python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

# Decode and inspect the aud claim
echo "$TOKEN" | cut -d. -f2 | base64 -d 2>/dev/null | python3 -m json.tool | grep aud
```

Expected output:
```json
"aud": ["actian-mcp", "account"]
```

!!! note "Token caching"
    If you still see a UUID instead of `actian-mcp` in the `aud` claim, the token may be an old cached one. Wait for it to expire (default 5 minutes). Or go to **Sessions** in the Keycloak Admin Console and sign out all sessions for the service account to force a new token.


## Step 4 (Optional): Add Sub Override Mapper {#step-4-optional-add-the-sub-override-mapper}

By default, Keycloak sets the `sub` claim to a UUID. You can override it to contain the login name, which the call log then shows when a token carries no other user claim.

1. Navigate to **Clients** > your client > **Client scopes** tab.
2. Select the **`actian-mcp-dedicated`** link.
3. Select **Configure a new mapper** > **User Property**.
4. Configure the following fields:

    | Field | Value | Notes |
    |-------|-------|-------|
    | **Name** | `sub-override` | Acts as a label |
    | **Property** | `username` | Maps the login name |
    | **Token Claim Name** | `sub` | Overwrites the standard `sub` field |
    | **Claim JSON Type** | `String` | NA |
    | **Add to ID token** | `On` | NA |
    | **Add to access token** | `On` | NA |

5. Select **Save**.

### Verification

After adding the mapper, the token contains the following:

```json
{
  "sub": "jdoe",
  "iss": "http://<keycloak-host>:8080/realms/actian-mcp",
  "aud": ["realm-management", "account", "actian-mcp"],
  "preferred_username": "jdoe",
  "scope": "openid email profile"
}
```

!!! warning "OIDC spec trade-off"
    The OIDC specification expects `sub` to be a stable, unique identifier (such as a UUID). You can override it with a username for internal tools such as the MCP Server, but then the claim changes when a user renames the account.

!!! tip "Alternative: use preferred_username"
    Instead of overriding `sub`, you can rely on the `preferred_username` claim (included by default when the `profile` scope is present). The MCP server checks `preferred_username` before `sub` when it looks for a username, so this works without any mapper changes.


## Step 5: Add Write Scope (Read-Write Deployments Only) {#step-5-add-the-write-scope-read-write-deployments-only}

Skip this step if `query_mode` is `read-only`. A read-only server never requests the `mcp:write` scope.

When `query_mode` is `read-write`, the server requests `mcp:write` and rejects any write whose token does not carry it. For more information, see [Write support](../write-support.md).

### Step 5.1: Create Client Scope {#step-51-create-the-client-scope}

1. Navigate to **Client scopes** in the left sidebar and select **Create client scope**.
2. Configure the following fields:

    | Field | Value | Notes |
    |-------|-------|-------|
    | **Name** | `mcp:write` | Must match exactly. This is the value the server requests. |
    | **Description** | `MCP database write access` | Acts as a label |
    | **Type** | `None` | You attach it to the client in Step 5.2 |
    | **Protocol** | `openid-connect` | NA |
    | **Include in token scope** | `On` | Puts the scope in the token's `scope` claim, where the server reads it |

3. Select **Save**.

### Step 5.2: Attach Scope to Client as Optional {#step-52-attach-the-scope-to-the-client-as-optional}

1. Navigate to **Clients** > your client, for example `actian-mcp`, and select the **Client scopes** tab.
2. Select **Add client scope**.
3. Select `mcp:write`, then select **Add** > **Optional**.

!!! warning "Add it as Optional, not Default"
    Keycloak issues an optional scope only when the caller asks for it. The MCP server asks for it when `query_mode` is `read-write`. If you add `mcp:write` as a default scope instead, every token that Keycloak issues to this client carries write access, whether or not the caller requested it. The scope then no longer distinguishes read-only callers from write-capable ones.

### User Eligibility

In Keycloak, a client scope is attached to a client, not to a user. Any user who signs in through this client and requests `scope=openid mcp:write` receives it. Keycloak roles do not change that, because the server authorizes writes from the token's `scope` claim, not from roles.

!!! important "Every user of this client can obtain `mcp:write`"
    Keycloak cannot limit an optional client scope to particular users, so do not rely on it to decide who can write. VectorAI DB has no per-user privileges to fall back on either, because the engine sees only the server's API key. A user who gets `mcp:write` can write to every collection that the server exposes. The approval prompt is the only other check. See [Write support](../write-support.md#authorizing-a-write).

    In Auth0, by contrast, you assign the permission through a role, and users without that role cannot get it at all. To withhold the scope per user, use a separate Keycloak client for read-only callers and attach `mcp:write` only to the client that writers use.

### Verification

Confirm that the realm advertises the scope:

```bash
curl -s https://<keycloak-host>:8443/realms/actian-mcp/.well-known/openid-configuration \
  | grep -o '"scopes_supported":\[[^]]*\]'
```

The output contains `mcp:write`. Then, on the client's **Client scopes** tab, confirm `mcp:write` is listed with the **Optional** assigned type.


## Step 6: Create Keycloak Users

!!! note "No database accounts on VectorAI DB"
    The engine sees only the server's API key, so no Keycloak user needs a matching database account. Create the Keycloak users that your people sign in with. [User Impersonation](index.md#user-impersonation) describes which name the server records for each of them in the call log.

1. Navigate to **Users** in the left panel.
2. Select **Add user**.
3. Fill the form as follows:

    | Field | Value | Notes |
    |-------|-------|-------|
    | **Username** | `jdoe` | The login name; the call log shows it |
    | **Email** | `jdoe@example.com` | Optional but recommended |
    | **First Name** | `John` | Optional |
    | **Last Name** | `Doe` | Optional |
    | **Enabled** | `On` | A disabled user cannot sign in or receive tokens, even with correct credentials. Leave this `On`. If the Keycloak version does not show this field on the Add User form, the account is enabled by default. You can still find it and toggle it later on the user's Details tab. |

4. Select **Create**.
5. Navigate to the **Credentials** tab > **Set password** > enter a password > toggle **Temporary** to `Off` > **Save**.

!!! note "`profile` scope is required"
    Keycloak's userinfo endpoint returns `preferred_username` only when the token includes the `profile` scope. Without it, the endpoint returns only the `sub` claim (a UUID by default).

!!! important "Keycloak does not produce a `username` claim automatically"
    The MCP server looks for a username in this order: `username`, `preferred_username`, email prefix, sanitized `sub`. Keycloak does not produce a `username` claim by default. The claim appears only if you configure a User Attribute mapper. In practice, `preferred_username` (second in the order) is the reliable choice for Keycloak. It works automatically when the `profile` scope is present.

!!! note "Federated identity (LDAP / Social login)"
    With `user_impersonation: true`, the server records a user by the `sub` claim (a UUID by default) when Keycloak federates that user from an external Lightweight Directory Access Protocol (LDAP) or social provider and the user arrives without `preferred_username` or an email. Set `preferred_username` for the federated users, or add the sub-override mapper ([Step 4](#step-4-optional-add-the-sub-override-mapper)).


### Keep Self-Registration Off {#keep-self-registration-off}

Only an administrator should create accounts in the realm, whether or not you use user impersonation.

1. Navigate to **Realm settings** > **Login** tab.
2. Make sure **User registration** is off. When it is on, the login page offers a registration link, and anyone who reaches it can create an account.
3. If you add **Identity providers** for brokered sign-in, Keycloak creates an account the first time someone signs in through one. Add only providers whose users should reach this server.

## Step 7: Assemble Final Configuration {#step-7-assemble-the-final-configuration}

### Mapping Summary

| `conf.json` Field | Keycloak Source | Example Value |
|---|---|---|
| `FASTMCP_SERVER_AUTH_CONFIG_URL` | `http://<keycloak-host>:8080/realms/<realm>/.well-known/openid-configuration` | `http://<keycloak-host>:8080/realms/actian-mcp/.well-known/openid-configuration` |
| `FASTMCP_SERVER_AUTH_CLIENT_ID` | Clients > your client > **Client ID**| `actian-mcp` |
| `FASTMCP_SERVER_AUTH_CLIENT_SECRET` | Clients > your client > **Credentials**| (your secret) |
| `FASTMCP_SERVER_AUTH_BASE_URL` | MCP server's external URL | `https://<mcp-server-host>:8000` |
| `FASTMCP_SERVER_AUTH_AUDIENCE` | Value from **Included Custom Audience** in the audience mapper | `actian-mcp` |
| `user_impersonation` | No | `true` (the default) or `false`. It decides where the server looks for the caller's name for the call log. VectorAI DB has no per-user identity either way. See [User Impersonation](index.md#user-impersonation) |

!!! info "Audience in Keycloak versus Auth0"
    In Auth0, the audience is a separate API Identifier (often a URL). In Keycloak, you define the audience string through the **Included Custom Audience** field in the audience mapper ([Step 3](#step-3-add-the-audience-mapper-required)). A common convention is to set it to the Client ID, for example, `actian-mcp`. If you omit `FASTMCP_SERVER_AUTH_AUDIENCE` from the configuration, the server uses `CLIENT_ID`.

### Example `conf.json`

```json
{
    "host": "0.0.0.0",
    "port": 8000,
    "query_mode": "read-write",
    "write_confirmation": true,
    "vectorai": { "url": "http://host.docker.internal:6573" },
    "embedding": { "provider": "openai", "model": "BAAI/bge-m3", "base_url": "http://embedding:80/v1" },
    "collections": [
        { "name": "documents", "description": "Product manuals, one chunk per point" }
    ],
    "ssl_certfile": "/app/server.crt",
    "ssl_keyfile":  "/app/server.key",
    "oauth": {
        "FASTMCP_SERVER_AUTH_CONFIG_URL": "http://<keycloak-host>:8080/realms/actian-mcp/.well-known/openid-configuration",
        "FASTMCP_SERVER_AUTH_CLIENT_ID": "actian-mcp",
        "FASTMCP_SERVER_AUTH_CLIENT_SECRET": "<your-client-secret>",
        "FASTMCP_SERVER_AUTH_BASE_URL": "https://<mcp-server-host>:8000",
        "FASTMCP_SERVER_AUTH_AUDIENCE": "actian-mcp",
        "user_impersonation": false
    }
}
```

!!! note
    `vectorai.url` is the engine's address as the container sees it: the Docker host's name or IP (`host.docker.internal` on Docker Desktop), or the engine container's network alias. Do not use `localhost` or `127.0.0.1`, which refer to the container itself. The `embedding` and `collections` blocks are described on the [overview](../index.md).

    `embedding.base_url` in this example is the address of the compose sidecar. A container started with a plain `docker run` cannot resolve `embedding`: deploy with the compose file ([Step 3](index.md#step-3-deploy-the-docker)), or point `base_url` at an endpoint the container can reach, such as `http://host.docker.internal:11434/v1` for Ollama on the host.

For TLS setup details (certificate generation, Docker deployment, trusting self-signed certificates), see [HTTPS / TLS for Remote Deployments](index.md#secure-remote-deployments-with-https-and-tls).

For security best practices (file permissions, `.gitignore`, secrets management), see [Security Best Practices](index.md#security-best-practices).


## Trust Keycloak Certificate {#trust-the-keycloak-certificate}

Skip this step if Keycloak is served over HTTP, or over HTTPS with a certificate from a public certificate authority (CA).

The server connects to Keycloak to read its discovery document and signing keys. If Keycloak's certificate is self-signed or issued by a private CA, the container does not trust it, and these connections fail with a certificate verification error such as `CERTIFICATE_VERIFY_FAILED`. Mount the CA certificate, in PEM format, into the container, and set `SSL_CERT_FILE` to its path in the container:

```bash
docker run -p 8000:8000 \
  -e SSL_CERT_FILE=/app/keycloak.crt \
  -v /path/to/keycloak-ca.crt:/app/keycloak.crt:ro \
  -v /path/to/conf.json:/app/conf.json:ro \
  -v /path/to/server.crt:/app/server.crt:ro \
  -v /path/to/server.key:/app/server.key:ro \
  actian/vectorai-mcp-server:1.2.0
```

With Docker Compose, add the same setting and mount to the server's service:

```yaml
    environment:
      SSL_CERT_FILE: /app/keycloak.crt
    volumes:
      - /path/to/keycloak-ca.crt:/app/keycloak.crt:ro
```

!!! warning "`SSL_CERT_FILE` replaces the default list of trusted CAs"
    While `SSL_CERT_FILE` is set, the server trusts only the certificates in that file for its HTTPS connections. If the server also connects to a service with a publicly issued certificate, for example a hosted embedding provider, an engine with a publicly issued certificate, or a service an extension calls, add Keycloak's CA certificate to a copy of your system's CA bundle and mount that file instead:

    ```bash
    cat /etc/ssl/certs/ca-certificates.crt keycloak-ca.crt > mcp-ca-bundle.crt
    ```

    The location of the system bundle depends on the operating system. `/etc/ssl/certs/ca-certificates.crt` is the location on Debian and Ubuntu.

## Verify Setup End-to-End {#verify-end-to-end}

After starting the MCP server container with OAuth configured:

1. Open a browser and go to the server's `/mcp` endpoint, for example, `https://<mcp-server-host>:8000/mcp`.
2. The browser redirects you to the Keycloak sign-in page.
3. Sign in with a Keycloak user, for example, `jdoe`.
4. After you sign in, Keycloak redirects you back to the MCP server with a valid token.
5. Call a tool from the MCP client, for example `list_collections`, and look at the container log: the [call log](../index.md#call-log) record for the call has the caller's name in `user`, or `null` when `user_impersonation` is `false` and the token carries no user claim.


## Troubleshooting

### Verify OIDC Discovery Endpoint {#verify-oidc-discovery-endpoint}

```bash
curl http://<keycloak-host>:8080/realms/actian-mcp/.well-known/openid-configuration \
  | python3 -m json.tool
```

### Verify Token Contents (Development Only)

```bash
curl -s -X POST \
  http://<keycloak-host>:8080/realms/actian-mcp/protocol/openid-connect/token \
  -d "grant_type=password" \
  -d "client_id=actian-mcp" \
  -d "client_secret=your-secret" \
  -d "username=jdoe" \
  -d "password=secret" \
  -d "scope=openid email profile" \
  | python3 -m json.tool
```

Decode the `access_token` at [jwt.io](https://jwt.io) and verify the following:

- `aud` contains Client ID, for example, `actian-mcp`.
- `sub` contains the username (if you added the sub override mapper) or a UUID.
- `preferred_username` contains the login name.

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `audience mismatch` | Audience string not in the token's `aud` claim. | [Step 3](#step-3-add-the-audience-mapper-required) - add the audience mapper using **Included Custom Audience** (not Included Client Audience, which resolves to a UUID). |
| `invalid_client` | Wrong `client_id` or `client_secret`. | Re-copy from Clients > Credentials tab. |
| `invalid_grant` | Wrong username/password, or user disabled. | Check that the user exists and is enabled. |
| `KeyError` on startup (for example, `CLIENT_SECRET`) | Some OAuth fields are present but others missing. | Provide all required fields or remove `oauth` entirely. |
| `Could not extract username` | No usable username claim in token. | Add sub-override mapper ([Step 4](#step-4-optional-add-the-sub-override-mapper)). Confirm that `preferred_username` is present, or set `user_impersonation: false`. |
| `unauthorized` / 401 on every request | OAuth misconfigured or token expired. | Check server logs and verify the OIDC discovery URL is reachable. |
| `Client not enabled` / `Realm not found` | Realm or client is disabled. | Confirm that both the realm and the client are enabled in the Admin Console. |
| `ValueError: Issuer URL must be HTTPS` | OAuth without TLS configured. | Add `ssl_certfile`/`ssl_keyfile` and use `https://` for `BASE_URL`. |
| `ValueError: BASE_URL must start with https://` | SSL configured but `BASE_URL` still uses `http://`. | Update `BASE_URL` to `https://`. |
| `ssl.SSLError: PEM lib` | Missing certificate and key environment variables before Docker starts. | Mount the certificate and key as volumes when you start the container (see [Docker deployment](index.md#step-3-deploy-the-docker)). |
| `ERR_TLS_CERT_ALTNAME_INVALID` | Certificate missing SAN. | Regenerate with `-addext "subjectAltName=IP:<ip>"`. |
| `TypeError: fetch failed` (VS Code) | Self-signed certificate not trusted by `Node.js`. | Trust certificate and set `NODE_EXTRA_CA_CERTS`. |
| Token validation behaves unexpectedly | OIDC endpoint is unreachable at startup. | The server falls back to default verification without `TokenCapturingJWTVerifier`. `user_impersonation` then does not work, even though the server appears to be running. Restart the server after the endpoint is reachable. |

### Token Expiration

Keycloak tokens have a configurable lifetime:

1. Navigate to **Realm Settings** > **Tokens** tab.
2. Review these key settings:

    | Setting | Default | Notes |
    |---------|---------|-------|
    | **Access Token Lifespan** | 5 minutes | Increase for long-running MCP sessions, for example, 1 hour |
    | **SSO Session Idle** | 30 minutes | How long before an idle session expires |
    | **SSO Session Max** | 10 hours | Maximum session duration |

3. Adjust as needed and select **Save**.


## Keycloak Versus Auth0: Key Differences

| Aspect | Auth0 | Keycloak |
|--------|-------|----------|
| **Provider class** | Dedicated Auth0 support in FastMCP | Generic `OIDCProxy` (standard OIDC) |
| **Audience** | Separate API Identifier (often a URL) | Configured through **Included Custom Audience** in the audience mapper (typically set to the Client ID) |
| **`sub` claim** | `auth0\|<id>` or `google-oauth2\|<id>` | UUID by default (can override to username) |
| **`preferred_username`** | Not always present | Always present by default |
| **Discovery URL format** | `https://<domain>/.well-known/openid-configuration` | `http://<host>/realms/<realm>/.well-known/openid-configuration` |
| **Self-hosted** | No (SaaS only) | Yes (self-hosted or cloud) |
| **Token lifetime config** | API Settings > Token Expiration | Realm Settings > Tokens|
| **`mcp:write` model** | An API permission granted through a role, so it can be withheld from individual users | An optional client scope attached to the client, so any user of that client can request it. Use a separate client for read-only callers |


## Staging Versus Production

| Environment | Recommendation |
|---|---|
| **Development** | Enable direct access grants for `curl`-based testing. |
| **Staging / Production** | Deploy Keycloak behind HTTPS. Always use HTTPS for `CONFIG_URL`, `BASE_URL`, and callback URLs. Use a strong `CLIENT_SECRET`. **Disable direct access grants**. Change default admin credentials. |



