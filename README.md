# Reah MCP

Connect AI assistants to Reah with read-only access by default and optional
locally signed financial operations. Sign in with your Reah account in the
browser, choose one or more businesses, and authorize the connection. Use the
[local Go client](#connect-with-the-local-client) with desktop AI apps that
support command-based MCP. For remote connectors, use the
[hosted read-only connection](#connect-for-read-access).

**Default environment: production.** All packaged MCP
configurations use:

```text
https://platform.reah.com/mcp
```

The Gateway runs the MCP service and executes predefined GraphQL reads through
existing business resolvers. This repository distributes client configurations,
installation instructions, an optional analysis skill, and an optional
[local Go client](docs/local-client.md). The hosted connection requires
no local runtime, Agent credential, or manually configured bearer token. The
optional local client also supports explicitly authorized transfer and execution
when the matching server features are enabled; see its signing boundary.
Financial access is optional, requires explicit browser registration, and never
expands the authorizing user’s existing permissions.

The local client is written in Go and distributed as a standalone executable.
It handles stdio MCP, OAuth, secure credential storage and local signing.
Build from source or use a published GitHub binary release; no Node.js or npm
runtime is required. Official binary releases support signed automatic updates
that activate on the next MCP connection. See [local installation](docs/local-client.md)
and [release setup](docs/releases.md).

## Connect for read access

Use a client with remote Streamable HTTP MCP and OAuth support. Add the MCP URL
in the client, then complete the Reah browser login and authorization page. The
client discovers the authorization endpoints and registers itself automatically.
Do not open the authorization endpoint directly: it requires parameters supplied
by the client's OAuth flow.

### Codex

Use Codex when you select **ChatGPT** in Reah's app picker.

```sh
codex mcp add reah --url https://platform.reah.com/mcp
```

Follow the authorization URL shown by Codex if the browser does not open. To
start sign-in again for an existing entry:

```sh
codex mcp login reah
```

Restart the chat or reload its MCP connection if tools added during the chat do
not appear yet.

### Claude Code

```sh
claude mcp add --transport http reah https://platform.reah.com/mcp
```

Open `/mcp` in Claude Code and authenticate the Reah connection. See the
[Claude Code MCP documentation](https://code.claude.com/docs/en/mcp).

### Claude custom connector

In Claude's connector settings, add a custom connector with the URL above and
follow the sign-in flow. If asked for an OAuth registration method, choose
automatic registration. Availability depends on the client's plan and workspace
policy. See [Claude's remote connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

### Cursor

Merge the following into your project's `.cursor/mcp.json` or your user-level
`~/.cursor/mcp.json`, then authenticate the connection in Cursor:

```json
{
  "mcpServers": {
    "reah": {
      "url": "https://platform.reah.com/mcp"
    }
  }
}
```

See the [Cursor MCP documentation](https://cursor.com/docs/mcp). The packaged
configuration is also available in [examples/production.mcp.json](examples/production.mcp.json).

### Gemini CLI

```sh
gemini mcp add --transport http reah https://platform.reah.com/mcp
```

Run `/mcp auth reah` in Gemini CLI and complete the browser sign-in.
See the [Gemini CLI MCP guide](https://github.com/google-gemini/gemini-cli/blob/main/docs/tools/mcp-server.md).

### GitHub Copilot

In VS Code, run **MCP: Add Server** from the Command Palette. Choose **HTTP**,
enter `https://platform.reah.com/mcp`, and name the server `reah`. Start the
server from **MCP: List Servers** and complete the browser sign-in when prompted.
See the [VS Code MCP guide](https://code.visualstudio.com/docs/agent-customization/mcp-servers#add-a-server-by-url-or-command).

### Grok Bot

Send this message in a Grok Bot chat:

> Add the Reah MCP server at https://platform.reah.com/mcp and show me the
> connection card to authorize access.

Choose **Authorize** or **Authenticate** on the card and complete the browser
sign-in. To add the server manually, open **Connect apps**, choose **Add a
custom connector**, and enter the MCP URL as a **Remote HTTPS** connector.
See the [Grok Bot connector guide](https://docs.grok.com/grok-bot/computer-and-apps#connect-an-app).

### Windsurf / Devin Desktop

For Devin Local, run these commands with Devin CLI from the project that will
use Reah, then complete the browser sign-in:

```sh
devin mcp add reah https://platform.reah.com/mcp
devin mcp login reah
```

Devin Local uses the same MCP configuration as the CLI. See the
[Devin MCP configuration guide](https://docs.devin.ai/cli/extensibility/mcp/configuration#via-command-line).

On older Windsurf versions with Cascade, choose **Open MCP config file** in
Cascade's MCP settings and merge this entry into the existing configuration:

```json
{
  "mcpServers": {
    "reah": {
      "serverUrl": "https://platform.reah.com/mcp"
    }
  }
}
```

Refresh the MCP servers in Cascade and complete the browser sign-in.

### OpenCode

In OpenCode V2, run these commands from the project that will use Reah:

```sh
opencode mcp add reah --url https://platform.reah.com/mcp
opencode mcp auth reah
```

Complete the browser sign-in. See the [OpenCode MCP guide](https://opencode.ai/docs/mcp-servers/).

### n8n

1. In the workflow editor, attach an **MCP Client Tool** to the **AI Agent**
   node's **Tools** input.
2. Set **Server Transport** to **HTTP Streamable** and **Endpoint** to
   `https://platform.reah.com/mcp`.
3. Choose **MCP OAuth2** for **Authentication** and create a credential. Keep
   **Register Client Automatically** enabled. Older n8n versions label this
   **Use Dynamic Client Registration**.
4. Connect the credential, then sign in to Reah and authorize your businesses
   in the browser.

See the [n8n MCP credentials guide](https://docs.n8n.io/integrations/builtin/credentials/mcp#using-oauth2).

## Connect with the local client

Ask an agent with terminal access on the machine that will run the MCP client:

> Follow https://github.com/ReahPlatform/reah-mcp#connect-with-the-local-client.
> Install the Go client if needed and check my existing connection first. Pause
> for browser consent so I can choose Write if I need it. Verify the access I
> chose.

1. Check `reah-mcp --help`. If the client is missing, use Go 1.25 or newer to
   [install it from the public repository](docs/local-client.md#install). Run
   setup on the same machine that will host the stdio MCP process and its OS
   credential store.
2. Run `status --check` for the server and profile below. Reuse an
   existing connection that already has the requested access. To finish Write
   setup, follow `nextAction` if it offers `enroll-key`. For a new
   profile, run `login` as shown. Ask before running `login` to replace an
   existing grant. Resolve a failed connectivity check before choosing a login
   action.
3. In the browser, select businesses and leave **Write** unchecked for read
   access. For financial access, select **Write** and confirm registration for
   eligible businesses. See [agent login handoff](docs/local-client.md#agent-login-handoff)
   if the agent needs to hand off any commands.
4. After setup, repeat the live status check and add the local client to the AI app. Use an
   absolute executable path if the app cannot find `reah-mcp` on its `PATH`.
   Report the verified access for each business.

```sh
reah-mcp status --check --server https://platform.reah.com/mcp --profile reah
reah-mcp login --enroll-key --policy-profile financial-operations-v1 --server https://platform.reah.com/mcp --profile reah
codex mcp add reah-local -- reah-mcp serve --server https://platform.reah.com/mcp --profile reah
```

Other stdio clients use the same `reah-mcp serve` command and arguments. Available
actions depend on each business's permissions and the production tool catalog.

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

The Go client separates OAuth consent from user-confirmed credential
registration. Agents can use `login --no-browser --json` for labeled continuation
URLs, `enroll-key` to resume the same connection, and `status --check` or the
always-available local `reah_local_connection_status` diagnostic to verify read
access and each enrolled business's signing binding before claiming readiness.
