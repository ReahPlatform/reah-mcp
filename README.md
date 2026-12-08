# Reah MCP

Connect your AI agent to Reah with read access and optional Write access.

## Connect Reah

Send your agent this message:

> Follow https://github.com/ReahPlatform/reah-mcp and connect to Reah MCP.

For the agent handling setup:

1. Identify the AI app and where it runs. Check for an existing Reah
   connection and reuse it if it meets the user's needs.
2. Use the [local client](#connect-with-the-local-client) when the app supports
   stdio and the MCP host has a working OS credential store. It offers
   optional **Write** during Reah authorization. Use the
   [hosted read-only connection](#connect-for-read-access) when local setup
   is unavailable and the app supports remote MCP with OAuth.
3. Configure the connection using the app's current MCP settings. Hand off
   any UI steps you cannot perform, including Reah sign-in and consent.
   Verify access by listing the authorized businesses.

Use `https://platform.reah.com/mcp` by default. If the user supplies another
Reah endpoint or connection name, use the requested endpoint, name, and
profile throughout setup. Keep connections and credentials for different
environments separate.

## Connect with the local client

1. Check for `reah-mcp` on the machine and OS account that will run it. If
   needed, [install the prebuilt binary](docs/local-client.md#install).
2. Run the live status check below with the intended server and profile.
   Reuse a connection with the requested access for the intended businesses.
   If `nextAction` offers `enroll-key` and the user wants Write, resume
   registration with the same profile. If the user left **Write** unchecked
   and now wants it, start fresh consent using a separate profile and MCP
   entry to preserve their current access. Get the user's agreement before
   running login on an existing profile, which revokes its previous grant.
   Resolve connectivity errors before retrying.
3. For a new connection, run the login command below. Have the user sign in,
   select their businesses, and choose whether to tick **Write**. If prompted,
   have them complete signing registration in the browser. See the
   [agent login handoff](docs/local-client.md#agent-login-handoff) for browser
   or terminal steps that need the user.
4. Repeat the live status check. Add `reah-mcp serve` to the app's stdio MCP
   configuration and reload the connection. Use the executable's absolute
   path if the app cannot find it on `PATH`. Report the verified access for
   each business.

```sh
reah-mcp status --check --server https://platform.reah.com/mcp --profile reah
reah-mcp login --enroll-key --policy-profile financial-operations-v1 --server https://platform.reah.com/mcp --profile reah
```

Pass these arguments to the executable in the app's MCP configuration:

```text
serve --server https://platform.reah.com/mcp --profile reah
```

## Connect for read access

Add `https://platform.reah.com/mcp` to the app as a remote **Streamable HTTP**
MCP server with **OAuth**. Use automatic OAuth client registration if the app
asks. Start authorization from the app and have the user sign in to Reah and
authorize their businesses in the browser. If the app requires UI setup, use
its current MCP guide to give the user the steps for adding this connection.
Verify the connection with `reah_list_entities`.

## Authorization and business selection

The browser authorization page shows the requesting application, the businesses
available to your account, the read scope, and the access duration. Select one or
more businesses and approve once. Each connection belongs to the authorizing
user and client; existing business permissions still apply to reads.

The client stores and refreshes OAuth credentials. Access tokens last at most
15 minutes, capped by the connection's expiry. The selected access duration
bounds the whole connection, including refresh tokens. Refreshing rotates the
refresh token and does not extend that duration or expand access. After expiry,
authorize a new connection. Disconnecting the connection in Reah revokes its
access and refresh tokens. Removing a local client configuration alone does not
revoke the server-side grant.

The assistant first calls `reah_list_entities` to get authorized business names
and IDs. With one business, it uses that ID without asking. With several, it
chooses the business named in the request, or asks if the choice is ambiguous.
Every business tool requires `entityId`, including when only one is available.
The user does not need to copy or type that ID.

For example: “Show the balances for Acme” lets the assistant resolve Acme from
`reah_list_entities`, then call `reah_list_balances` with its ID. For a comparison
across authorized businesses, the assistant makes separate calls for each.

### Optional financial access

Use the [local Go client](docs/local-client.md#signing-boundary) for financial
operations; the hosted URL and packaged plugins remain read-only. The local
connection includes reads and can additionally request wallet transfers,
swaps/conversions, bank-funded USD source fiat payouts with available currencies/rails and exact-input floors or non-USD exact-output caps, supported internal Banking operations
and Smart Balance funding/Add/Withdraw with the explicit
`financial-operations-v1` profile. Availability depends on the live server catalog
and supported signing protocols.

Owners, Admins and Operators can select financial access for their businesses.
`Member` is the legacy/backend name displayed as `Operator` in Reah Web. Viewer,
Cardholder and KYB Collaborator roles cannot select financial access. The server
checks active membership, security cooldown and effective `transaction:initiate`
permission for registration and live signing bindings. The matching Turnkey user,
valid browser signing authorization and applicable suborganization policies must
also permit registration; a role label alone does not establish readiness.

Existing approval rules, transaction permissions and Agent transaction limits
continue to apply. A Member/Operator does not gain approval authority by
registering a key, and executing an operation does not approve a pending request.
Only the current business Owner can edit Agent transaction limits. OAuth
`reah.read` consent and key possession proof alone never enable financial access.

## Tools and financial values

The hosted connection exposes the read tools available on the connected server.
See the [tool reference](docs/tools.md) for names, parameters, and pagination, and
the [data contract](docs/data-contract.md) for units, normalized results, and
coverage limits. The connected server's tool schemas and `reah_catalog` are the
authoritative runtime contract.

Hosted read calls send a tool name and typed arguments to `/mcp`. Query documents
and output fields are fixed by the Gateway; arbitrary GraphQL, custom field selections,
and financial write operations are not exposed. Financial responses preserve
raw GraphQL data and include exact normalized values and coverage information.
Missing valuations are unavailable, never zero. Use normalized values without
converting them a second time.

## Optional plugin and analysis skill

Adding the MCP URL connects tools; it does not install skills. This repository
also packages the portable [`reah-mcp`](skills/reah-mcp/SKILL.md) skill for
financial analysis with read-only MCP tools.

The plugin includes the hosted production connection for read access. Choose
either plugin installation or manual MCP setup to avoid duplicate connections.

Claude Code:

```text
/plugin marketplace add ReahPlatform/reah-mcp
/plugin install reah@reah-marketplace
```

Then authenticate the plugin's Reah connection through `/mcp`.

Codex:

```sh
codex plugin marketplace add ReahPlatform/reah-mcp
```

Select Reah in `/plugins`, then authenticate its MCP connection. Cursor can use
this repository's plugin manifests; for local plugin development, copy the
checkout into `~/.cursor/plugins/local/reah` and reload Cursor.
See [Cursor's local plugin guide](https://cursor.com/docs/plugins#test-plugins-locally).

## Migrate from the local server

Version 0.3 replaces the local Go server with the hosted connection.
Remove the old `command: reah-mcp` entry before adding the URL or installing the
updated plugin. Remove its environment settings and any manually configured
Authorization header; OAuth now manages the connection. The legacy local server
and its source remain available in Git history.

The hosted API requires `entityId` and uses flat typed arguments. It includes separate card, invoice, transaction-detail and entity discovery
tools. Statement exports, `reah_query` and `reah_describe_type` are not exposed. The former `arguments` and `fields` wrappers are not valid.
Results now retain raw data under `graphql`; normalization paths start with
`/graphql/data/`. Update saved prompts or integrations that relied on the old
format using the [current contract](docs/data-contract.md).

## Validate and package

Maintainers need Go 1.25+, Python 3.12+ and Make:

```sh
make lint
make test
make build
```

Checks cover the Go client, manifests, production URLs, credential-free configuration,
skill links, and the Codex plugin mirror. Tests exercise OAuth, local signing,
MCP transport, rejected configurations and archive contents. Build writes the
local executable to `bin/reah-mcp` and `dist/reah-0.3.2.zip` with documentation,
manifests, and the analysis skill, resolving the Codex mirror's symlinks into
portable files.
It does not build or deploy a server. Runtime authentication, permissions, and
financial normalization tests belong to the Gateway and Backend services.


The optional local Go client signs Gateway-prepared approvals and verified
execution continuations using an explicitly registered device credential.
Gateway owns business schemas, transaction encoding and preparation. The client
checks fixed identity, original-argument, nonce and lifetime bindings without a
business-tool allowlist or financial protobuf descriptor. The
`approval-prepared-v1` response can include descriptive annotations such as
`financialState`; they do not change signing input or authorize an operation.
Approval payloads stay opaque; backend services validate their financial terms.
Agents follow live
schemas and descriptions to choose accounts, obtain quotes and check balances.
Existing server permissions, approvals, quotas and Hodor execution validation
still apply. Preserve original request and approval IDs; reconcile uncertain
outcomes without automatic resubmission. Client support alone does not establish
server deployment, completed execution or settlement.
See [the local client guide](docs/local-client.md).

The Go client uses one connection for reads and optional financial operations.
With `login --enroll-key`, the original browser tab continues from OAuth consent
to explicit financial registration after token storage and key possession proof.
Agents can use `login --no-browser --json` for labeled continuation URLs;
`browserContinuation: true` means the tab continues automatically, so its URL is
only needed for recovery. Use `enroll-key` to resume the same connection, and
`status --check` or the always-available local `reah_local_connection_status` diagnostic to verify read
access and each enrolled business's signing binding before claiming readiness.
