---
title: Authentication
description: Enable OAuth 2.0 and OpenID Connect (OIDC) authentication for the Actian MCP Server: configuration reference, user impersonation, TLS setup, and security best practices.
---

# Configuring OAuth 2.0 and OIDC Authentication

The Actian MCP Server supports OAuth 2.0 and OpenID Connect (OIDC) authentication. When you enable this feature, every client request must include a valid JSON Web Token (JWT) issued by a trusted identity provider (IdP).


!!! note "Deployment Considerations"
    - **Transport requirements**: OAuth only works with network transport such as `sse`, `http`, and `streamable-http`. You cannot use OAuth with the stdio transport, which local integrations such as Claude Desktop or Cursor use.



## Working with OAuth

The Actian MCP Server acts as an `OIDC Relying Party`. It redirects unauthenticated AI clients to the identity provider, which signs the user in and issues a token. After sign-in, the client includes this bearer token in every later request. The server validates the token and then runs the request.

```mermaid
%%{init: {'theme': 'default', 'themeVariables': {'fontSize': '18px', 'fontFamily': 'arial'}}}%%
sequenceDiagram
    participant Client as MCP Client
    participant Server as MCP Server (OIDCProxy)
    participant Browser as Browser
    participant IdP as Identity Provider (Auth0 / Keycloak)

    Client->>Server: Connect (no token)
    Server->>Browser: Redirect to IdP login
    Browser->>IdP: User enters credentials
    IdP->>Browser: Authorization code
    Browser->>Server: Callback with auth code
    Server->>IdP: Exchange code for tokens
    IdP->>Server: Access token + ID token
    Server->>Client: Session established

    loop Every request
        Client->>Server: Request + Bearer token
        Server->>Server: Validate JWT
        Server->>Client: Response
    end
```

## Configuring `oauth` Block

To enable authentication, add an `oauth` object to the `conf.json` file. The server reads these fields at startup:

| Field | Required | Description |
| :---- | :------- | :---------- |
| `FASTMCP_SERVER_AUTH_CONFIG_URL` | Yes | OIDC discovery URL, for example `https://domain/.well-known/openid-configuration`. Use `https://` in production |
| `FASTMCP_SERVER_AUTH_CLIENT_ID` | Yes | OAuth client ID provided by the identity provider |
| `FASTMCP_SERVER_AUTH_CLIENT_SECRET` | Yes | OAuth client secret |
| `FASTMCP_SERVER_AUTH_BASE_URL` | Yes | External URL of the MCP server, for example `https://<mcp-server-host>:8000`. It must start with `https://` unless `host` is `localhost`. |
| `FASTMCP_SERVER_AUTH_AUDIENCE` | Yes | Token audience |
| `user_impersonation` | No | Boolean, default `true`. VectorAI DB has no per-user identity, so this only decides where the server looks for the caller's name for the call log. In this flow, the server refuses no token for lacking a user claim. See [User Impersonation](#user-impersonation). |

### Example

```json
{
  "oauth": {
    "FASTMCP_SERVER_AUTH_CONFIG_URL": "https://dev-abc123.us.auth0.com/.well-known/openid-configuration",
    "FASTMCP_SERVER_AUTH_CLIENT_ID": "wNXUdrp9aBcDeFgHiJkLmN",
    "FASTMCP_SERVER_AUTH_CLIENT_SECRET": "a1B2c3D4e5F6g7H8i9J0kLmNoPqRsTuVwXyZ",
    "FASTMCP_SERVER_AUTH_BASE_URL": "https://<mcp-server-host>:8000",
    "FASTMCP_SERVER_AUTH_AUDIENCE": "<your-audience>",
    "user_impersonation": false
  }
}
```

!!! note "Configuration Considerations"
    You must either provide all four required OAuth fields (`CONFIG_URL`, `CLIENT_ID`, `CLIENT_SECRET`, and `BASE_URL`) or none. If you include `CONFIG_URL` and `CLIENT_ID`, and omit `CLIENT_SECRET` or `BASE_URL`, the server fails to start and throws a `KeyError`. To disable OAuth, remove the entire `oauth` block.

    These values come from the identity provider. If you have not set up [Auth0](auth0.md) or [Keycloak](keycloak.md) yet, do that first. Then return here to fill in these fields.

!!! info "Scopes"
    For read access you do not need to configure specific scopes. The server automatically requests the `openid`, `email`, and `profile` scopes.

    If you set `query_mode` to `read-write`, the server also requests the `mcp:write` scope, and a token without it cannot write. Define that scope in the identity provider first. See [Write support](../write-support.md) for how writes are authorized, and [Auth0](auth0.md) or [Keycloak](keycloak.md) for the setup steps.


## Resource-Server Mode

In the flow above, the MCP server runs the login itself. When the calling application has already signed the user in with the identity provider, the server can verify the tokens that the provider issued instead. It then runs no login of its own. This is resource-server mode. To use it, set `auth_mode` at the top level of `conf.json`, and use an `oauth` block without a client ID or secret.

```json
{
  "auth_mode": "resource-server",
  "oauth": {
    "FASTMCP_SERVER_AUTH_CONFIG_URL": "https://<idp>/realms/<realm>/.well-known/openid-configuration",
    "FASTMCP_SERVER_AUTH_AUDIENCE": "<audience>",
    "FASTMCP_SERVER_AUTH_BASE_URL": "https://<mcp-server-host>:8000",
    "user_impersonation": false
  },
  "ssl_certfile": "/app/server.crt",
  "ssl_keyfile": "/app/server.key"
}
```

| Field | Required | Description |
| :---- | :------- | :---------- |
| `auth_mode` | Yes | `resource-server`. A top-level key, next to `host` and `port`. Without it, an `oauth` block with a client ID runs the login flow described above. |
| `FASTMCP_SERVER_AUTH_CONFIG_URL` | Yes | The identity provider's OIDC discovery document, as the server reaches it. The server reads `issuer` and `jwks_uri` from it. The issuer in every token must match the discovery document exactly. |
| `FASTMCP_SERVER_AUTH_AUDIENCE` | Yes | The audience that every token must carry. This mode has no client ID to fall back to, so the field is mandatory. See [Keycloak, Step 3: Add the Audience Mapper](keycloak.md#step-3-add-the-audience-mapper-required). |
| `FASTMCP_SERVER_AUTH_BASE_URL` | Yes | The server's address as the agents see it. The server publishes it in the protected-resource metadata. It must start with `https://` unless `host` is `localhost`. |
| `user_impersonation` | No | Set it inside the `oauth` block. The engine sees only the server's API key, whoever the caller is. With the default `true`, every token must name a user (a `username`, `preferred_username`, or `email` claim). With `false`, the server also accepts a token without a user claim (a service or machine token). Either way, the server sends the token's user name, when there is one, to the [call log](../index.md#call-log). The server silently ignores a top-level key of this name. |

The server publishes its protected-resource metadata at `/.well-known/oauth-protected-resource/mcp`. The metadata names the identity provider. The server answers `401` to a request without a valid token. It never calls the provider's userinfo endpoint and never falls back to the `sub` claim for a user name.

The server checks each request's token for signature, issuer, audience, and expiry against the provider's published keys. A token that fails gets `401`, and the server log says which check failed (`issuer mismatch` or `audience mismatch`).

### Scopes

A VectorAI DB server exposes one engine, so there are no per-target grants (`actian:...` scopes do not apply). Reads need a valid token for this server's audience. Writes also need the `mcp:write` scope, as in the login flow:

| Caller | Result |
|--------|--------|
| Valid token without `mcp:write` | reads work; every write tool answers `write operations require the 'mcp:write' scope, which the access token does not carry`, before any text is embedded and without an approval prompt |
| Valid token with `mcp:write` | writes go through the approval prompt as usual |
| No token, or a token that fails verification (signature, issuer, audience, expiry) | `401`; the `WWW-Authenticate` header points at the protected-resource metadata |

The server reads scopes from the `scope`, `scp`, and `permissions` claims. Matching is exact. The identity provider issues `mcp:write`, and the calling application asks its own provider for it. The setup steps are in [Auth0](auth0.md) and [Keycloak](keycloak.md).

## User Impersonation

!!! note "There is nothing to impersonate on VectorAI DB"
    The engine authenticates the server, not the person. Every engine request carries the configured `vectorai.api_key_secret`, whoever the caller is. The OAuth token therefore protects the MCP Server. `user_impersonation` only decides where the server looks for the caller's name for the [call log](../index.md#call-log). In resource-server mode, it also decides whether a token must name a user. Set it inside the `oauth` block. The server ignores a top-level key of this name.

What the setting does depends on who runs the login. A user claim is `username`, `preferred_username`, or `email`.

| `user_impersonation` | Login flow (the server runs the login) | [Resource-server mode](#resource-server-mode) |
| :------------------- | :------------------------------------- | :-------------------------------------------- |
| `true` (default) | Every valid token is accepted. The name comes from the identity provider's userinfo endpoint, then from the token, and, as a last resort, from the token's `sub` claim. | The token itself must carry a user claim; a token without one is refused with `401`. The server does not call the userinfo endpoint and does not use `sub`. |
| `false` | Every valid token is accepted. The name comes from the token's own user claim; a token without one is logged with `"user": null`. | The server also accepts service or machine tokens without a user claim and logs them with `"user": null`. A token with a user claim is logged under that name. |

In every case, reads need a valid token for this server's audience. Writes also need the `mcp:write` scope. The server checks the scope before any embedding call, and then shows the approval prompt. An extension's own engine calls carry the key that the extension sends, not the server's. See [Extensions](../extensions/index.md#execution-identity).


### Resolving Caller Name {#which-name-goes-to-the-call-log}

The server reads the user claims in the same order everywhere: `username`, then `preferred_username`, then the part of `email` before the `@` (`jdoe@example.com` gives `jdoe`). The flowchart shows where the server looks for them and what happens when it finds none:

```mermaid
%%{init: {'theme': 'default', 'themeVariables': {'fontSize': '16px', 'fontFamily': 'arial'}}}%%
flowchart TD
    A[Request with a valid JWT] --> B{user_impersonation?}
    B -- false --> C{User claim in the token?}
    C -- found --> K[Use that name]
    C -- not found --> N[Accept the token; call log user is null]
    B -- true --> M{Who runs the login?}
    M -->|resource-server mode| R{User claim in the token?}
    R -- found --> K
    R -- not found --> X[Refuse the token with 401]
    M -->|login flow| U{User claim from the userinfo endpoint?}
    U -- found --> K
    U -- not found --> T{User claim in the token?}
    T -- found --> K
    T -- not found --> J["Sanitize sub (auth0|12345 → 12345)"]
    J --> K
    K --> L[Record the name in the call log]
    L --> E[Send the request to the engine with the server's API key]
    N --> E
```

!!! tip "Provider-Specific Behavior"
    - **Auth0**: Does not return `username` or `preferred_username` by default. The server usually takes the email prefix, so the call log shows `jdoe` for `jdoe@example.com`.
    - **Keycloak**: Returns `preferred_username` by default when the `profile` scope is present; the call log shows the Keycloak login name.
    - **Either provider, when users sign in through an upstream connection**: Auth0 and Keycloak can both accept logins from Google, Microsoft Entra, SAML, or corporate single sign-on. Such a user may arrive with no user claim at all, only a `sub` such as `google-oauth2|12345`. In the login flow with `user_impersonation: true`, the call log then shows `12345`. In resource-server mode, the server refuses the same token with `401`. Map a usable `username` in the provider's user profile if you want readable names in the log. No database account is involved on VectorAI DB.

## Secure Remote Deployments with HTTPS and TLS

OAuth 2.0 requires HTTPS. If you configure OAuth, the server requires HTTPS and refuses to start unless you provide the `ssl_certfile` and `ssl_keyfile` paths.

### Step 1: Generate a Certificate

For remote testing, generate a self-signed certificate with a Subject Alternative Name (SAN). 

```bash
openssl req -x509 -newkey rsa:4096 -keyout server.key -out server.crt \
  -days 365 -nodes \
  -subj "/CN=<your-ip-or-hostname>" \
  -addext "subjectAltName=IP:<your-ip>"
chmod 600 server.key
```

!!! note "SAN is required"
    The `-addext "subjectAltName=IP:..."` flag is required. Node.js-based MCP clients (such as VS Code and Cursor) strictly enforce SAN validation and reject certificates that use only the Common Name (CN) field.

!!! tip "Production certificates"
    For production environments, use a certificate issued by a trusted Certificate Authority (CA), such as Let's Encrypt or the corporate CA.

### Step 2: Configure TLS in `conf.json`

Add the `ssl_certfile` and `ssl_keyfile` fields to the top level of the `conf.json` file (outside the `oauth` block), and use `https://` in `BASE_URL`:

```json
{
  "ssl_certfile": "/app/server.crt",
  "ssl_keyfile": "/app/server.key",
  "oauth": {
    "FASTMCP_SERVER_AUTH_BASE_URL": "https://<your-ip-or-hostname>:8000"
  }
}
```

The `ssl_certfile` and `ssl_keyfile` values are always the fixed in-container paths shown above, not the paths to the certificate files on the host. The server reads `ssl_certfile`/`ssl_keyfile` only from `conf.json`. There is no default, and the `docker run` command cannot supply them. The host location of the certificate and key varies per deployment. You set it in [Step 3](#step-3-deploy-the-docker), which mounts them to these exact container paths.

At startup, the server checks that both paths exist. When SSL is active, it also checks that `BASE_URL` uses `https://`.

### Step 3: Deploy Docker {#step-3-deploy-the-docker}

Mount the certificate and key into the container with volume flags:

!!! note "Example"
    This example deploys the VectorAI DB container with TLS.

```bash
docker run -p 8000:8000 \
  --add-host=host.docker.internal:host-gateway \
  -v /path/to/server.crt:/app/server.crt:ro \
  -v /path/to/server.key:/app/server.key:ro \
  -v /path/to/conf.json:/app/conf.json:ro \
  actian/vectorai-mcp-server:1.2.0
```

If `conf.json` uses the embedding sidecar (`embedding.base_url` set to `http://embedding:80/v1`), deploy with the compose file from [Start Server](../index.md#start-the-server) instead. A container started on its own cannot resolve the sidecar's name. The compose file mounts the certificate and key from `SSL_CERTFILE` and `SSL_KEYFILE` to the same container paths, and `MCP_SERVER_BIND_ADDRESS=0.0.0.0` publishes the port to the network as `-p 8000:8000` does above:

```bash
CONF_FILE=./conf.json SSL_CERTFILE=/path/to/server.crt SSL_KEYFILE=/path/to/server.key \
MCP_SERVER_BIND_ADDRESS=0.0.0.0 docker compose --profile embedding up -d
```

Reference the container paths in `conf.json`:
```json
{
  "ssl_certfile": "/app/server.crt",
  "ssl_keyfile": "/app/server.key"
}
```

!!! note "Docker Key Permissions"
    If you mount the key as a volume, the container user must be able to read it:

    - **Best practice**: set the permissions of `server.key` and `conf.json` to 600.


### Step 4: Trust Certificate in MCP Client {#step-4-trust-the-certificate-in-the-mcp-client}

By default, Node.js-based MCP clients (VS Code and Cursor) reject self-signed certificates. You must explicitly trust the certificate on the development machine.

1. Securely copy the certificate to your machine:

     ```bash
       scp user@<your-vm>:/path/to/server.crt ~/server.crt
     ```

2. Configure the operating system:

=== "macOS"

    ```bash
    # Add to system keychain
    sudo security add-trusted-cert -d -r trustRoot \
      -k /Library/Keychains/System.keychain ~/server.crt

    # Ensure VS Code's Node.js runtime picks it up
    launchctl setenv NODE_EXTRA_CA_CERTS "$HOME/server.crt"

    # Fully restart VS Code (Cmd+Q, then reopen)
    ```

    !!! tip "Persist across reboots"
        Add `export NODE_EXTRA_CA_CERTS="$HOME/server.crt"` to `~/.zprofile`.

    !!! tip "Remove the certificate"
        Run `sudo security delete-certificate -c "<CN>" /Library/Keychains/System.keychain`

=== "Linux"

    ```bash
    sudo cp ~/server.crt /usr/local/share/ca-certificates/mcp-server.crt
    sudo update-ca-certificates

    # For VS Code / Node.js:
    export NODE_EXTRA_CA_CERTS="$HOME/server.crt"
    # Add to ~/.bashrc or ~/.profile to persist across sessions
    ```

=== "Windows"

    ```powershell
    # Import into Trusted Root store (run PowerShell as Administrator)
    Import-Certificate -FilePath "$env:USERPROFILE\server.crt" `
      -CertStoreLocation Cert:\LocalMachine\Root

    # For VS Code / Node.js:
    [System.Environment]::SetEnvironmentVariable(
      "NODE_EXTRA_CA_CERTS",
      "$env:USERPROFILE\server.crt",
      "User"
    )

    # Fully restart VS Code after setting the variable
    ```

## Security Best Practices

!!! danger "Protect your secrets"
    The `conf.json` file contains `CLIENT_SECRET` in plaintext. Follow these security guidelines:
    
    - **Lock down file permissions**: run `chmod 600 conf.json` on the host.

    - **Mandate HTTPS**: Always use `https://` for the `BASE_URL`. Tokens sent over plain HTTP are vulnerable to interception.


!!! danger "Restrict who can create accounts in the identity provider"
    Any account that can sign in to the identity provider can get a token for this server. Turn off self-registration (open sign-up) in the Auth0 tenant or Keycloak realm, and create accounts only as an administrator. See [Auth0](auth0.md#turn-off-self-registration) and [Keycloak](keycloak.md#keep-self-registration-off).

## Provider Setup Guides

Choose your identity provider for step-by-step setup instructions:

<div class="grid cards" markdown>

- :material-cloud: **[Auth0](auth0.md)**  
  Cloud-hosted identity provider. Ideal for teams that want a managed service with no infrastructure to maintain.

- :material-key: **[Keycloak](keycloak.md)**  
  Open-source, self-hosted identity provider. Ideal for teams that need full control over their authentication infrastructure.

</div>
