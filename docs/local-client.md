# Local MCP client

The local client is a standalone Go executable. It serves Reah's
remote catalog over stdio and keeps OAuth tokens and the P-256 private key in
the operating system credential store. Running it does not require Node.js,
npm, or an npm account. The hosted read-only connection still requires no local
program at all.

## Tool discovery snapshots

Explicit tool discovery and `reah_catalog` refresh the authenticated Gateway
tool definitions, including provider registration changes that do not alter the
local enrollment receipt. Ordinary
calls can reuse its public schema and signing-protocol metadata for up to one
minute. The snapshot is memory-only and bounded. Closing the connection clears
it immediately; changes to the saved login key, profile or enrollment invalidate
it before the next use. Normal token refresh preserves both the login key and
eligible metadata, including refresh by another process or a status check. Each
pending invocation remains bound to its original saved authorization at every
bearer selection. Browser login always creates a fresh device key, including for
read-only consent, preventing older pending calls from switching to replacement
authorization. Already selected bearers remain subject to server authorization.
Existing saved sessions continue using their validated device key without new
fields or a new login. An unknown tool triggers fresh discovery
before dispatch. Returned schemas are independent copies; a host cannot modify
the snapshot.

This snapshot grants no authority. Every invocation still authenticates at the
server, and signed calls obtain fresh signing context and exact request proofs.
Authorization, funds, prices, allowances, signing receipts and payment results
are never cached as authority. A failed or uncertain dispatched write is never
automatically resubmitted to refresh metadata.

## Install

Download the archive and `SHA256SUMS` from the same [GitHub release](https://github.com/ReahPlatform/reah-mcp/releases/latest).
Choose the archive for the OS and architecture of the machine that will run
the MCP process. `darwin` means macOS, `amd64` means x86-64, and `arm64` means
AArch64, including Apple Silicon. Verify the archive's SHA-256 hash against
its entry in `SHA256SUMS` before extracting it. Install the executable in a
stable user-owned location and check `reah-mcp --version`. The release
binary runs without Go and supports signed automatic updates.

To build from source, use Go 1.25 or newer:

```sh
go install github.com/ReahPlatform/reah-mcp/cmd/reah-mcp@main
reah-mcp --help
```

Ensure `GOBIN`, or `$(go env GOPATH)/bin` when `GOBIN` is unset, is on the
AI app's `PATH`. You can also configure the absolute executable path. To pin an
install, replace `main` with a commit or a published Go client version.

From a checkout, build the executable with:

```sh
go build -trimpath -o bin/reah-mcp ./cmd/reah-mcp
./bin/reah-mcp --help
```

See [release setup](releases.md) for how those binaries are built and signed.

## Automatic updates

Official stable release binaries contain a fixed GitHub Releases update URL and
an Ed25519 verification key. During `serve`, the client checks at most once per
24 hours, including failed attempts, downloads a newer stable version in the
background, and verifies its signed metadata, SHA-256 digest and exact size.
Checks run at startup and daily while the connection stays open, using a separate
unauthenticated HTTPS client. Background download failures are reported
on stderr and do not interrupt the running MCP service. New sessions use the newest verified
cached version; running sessions keep their original executable. Reconnect the
MCP connection to activate a downloaded update. The configured executable path
stays the same on macOS, Linux and Windows.

```sh
reah-mcp update --check     # Verify availability without downloading a binary
reah-mcp update             # Stage the latest stable release for the next start
reah-mcp serve --no-auto-update
reah-mcp serve --pin-version v0.1.0
```

`REAH_MCP_AUTO_UPDATE=off` also disables background downloads. Already staged
updates still apply. To freeze the running version, use `--pin-version` or
`REAH_MCP_VERSION` with an exact installed stable version. A pin must match the
launcher or a previously downloaded, verified release; an unavailable pin fails
explicitly. Manual installation is required for versions never cached locally.
Remove the pin before staging a new update. Source builds and `go install`
builds do not embed the official update trust root and do not auto-update;
install an official binary release to opt in.

The original binary remains a launcher. It delegates before parsing commands,
so `--version`, help, new CLI arguments and the version reported to the Gateway
all come from the selected release. Updates are shared
across credential profiles within the current OS user account. Only executable
files, signed public metadata, a timestamp and a lock are stored under the OS
user configuration directory's `Reah/mcp-updates` folder. Credentials and signing
keys remain in the OS credential store. Cached signatures and executable hashes
are checked again before each launch. A cache integrity or activation error stops
startup instead of falling back to an older executable. Repair the cache or
manually install a verified release; an explicit `--pin-version` matching the
original launcher or an intact cached release permits a deliberate rollback.
No operation is replayed if an updated
process fails.

Downloaded releases cannot roll back the highest installed signed version.
Metadata expires after 30 days by default to bound replay of an old channel;
an already installed authentic binary remains usable offline after metadata
expiry. Uninstalling the cache also removes its rollback history. For an explicit
rollback, pin a previously verified cached release. Cached executables are
retained because another MCP session may still be running them. The update
signing key is fixed in the launcher: key rotation requires a manually installed
release. See [release setup](releases.md) for the signing and publishing steps.

A desktop OS credential store is required: Keychain on macOS, an unlocked Secret
Service session on Linux, or Credential Manager on Windows. There is no
plaintext fallback. The Go keyring library uses the operating system's storage
facilities (including the system `security` helper on macOS). A first-use OS
credential-store prompt may appear; subsequent access follows the OS policy.

```sh
reah-mcp login --profile default
```

The login command registers this local client, opens Reah in your browser, and
waits up to five minutes for consent. Sign in, select one or more businesses and
an access duration, then authorize. The temporary callback listener binds only
to `127.0.0.1` on an ephemeral port. It checks state and exchanges the code with
PKCE S256 before showing success. Browser cookies and Web signing keys are never
copied into the local client.

### Agent login handoff

If an agent shell cannot install the client or write to `~/.reah-mcp-go`, run
the install or login command in your regular terminal on the machine running
the AI app. That private directory holds coordination files and locks. The
client uses the OS credential store for tokens and signing keys.

To hand browser steps to the user, append `--no-browser --json` to the login
command and keep the process running. The user's browser must be able to reach
the callback on the machine running `reah-mcp`. The user completes sign-in,
consent and credential registration. Output is
newline-delimited JSON with named stages: `oauth_consent_required` contains the
OAuth URL; `oauth_connected` confirms token storage. If `--enroll-key` was
requested and the connection includes Write, the original browser tab continues
to Write setup after local key possession proof. The
`credential_registration_required` event includes `browserContinuation: true`
and a private URL to use if that tab closes or navigation fails. Run `enroll-key`
to resume an incomplete setup on the same connection. Open the URL from that
command for the user when automatic launching is disabled.

For a Read-only result, `read_only_connected` confirms saved access without
opening the registration page. Keep the login command running until the OAuth
callback completes, and keep continuation URLs out of shared transcripts and logs.
Read access remains usable if Write setup is interrupted.

The final `local_status` event is saved progress, not proof of financial readiness.
If automatic browser launching fails, the printed URL remains usable while the
command waits; starting another login is unnecessary.

### Add the client to your AI app

Register the installed executable in your AI client's stdio configuration. Use
an absolute executable path if the host does not inherit your shell PATH:

```json
{
  "mcpServers": {
    "reah-local": {
      "command": "reah-mcp",
      "args": ["serve", "--profile", "default"]
    }
  }
}
```

The same command and argument list work with stdio-capable Codex, Claude Code
and Cursor clients. Run login before enabling the connection. Reload the MCP
connection if the host previously loaded it without credentials. Login is
separate from server startup so a browser consent step cannot exhaust the host's
MCP initialization timeout.

First ask for the authorized businesses and confirm the returned names and IDs.
The Gateway owns the live tool names, schemas, descriptions and availability.
The local client does not keep a business-tool allowlist. Legacy read-only tools
work without extra metadata; preparation and signed tools declare the supported
local protocol through tool `_meta`. Unknown protocol versions are hidden rather
than being forwarded unsigned. The supported protocols are server-prepared
approval signing (`approval-prepared-v1`) and verified execution continuations
(`turnkey-execution-v1`). The client preserves the financial `business`
discriminator selected from the live schema.

Gateway owns all business signing formats and publishes their complete Agent
input schemas, including any `preparationContext`. The client verifies connection,
entity, original arguments, nonce and lifetime before signing the prepared
approval. It does not carry financial protobuf descriptors, chain libraries or
business builders. Adding a business operation or changing its signing details
within the fixed preparation protocol requires only server updates. The existing
server-side permissions, supported routes, approvals, limits and execution
validation still apply.

The Agent follows live tool descriptions to choose accounts/networks, obtain
quotes and check balances/fees. The client does not orchestrate that workflow or
change Web/App flows. Changes to the fixed protocol, cryptography or credential
storage still require a client update.
See [the local protocol](local-protocol.md) and [tool reference](tools.md).

## Reconnect and disconnect

```sh
reah-mcp status --profile default
reah-mcp status --check --profile default
reah-mcp enroll-key --no-browser --json --profile default
reah-mcp login --profile default
reah-mcp logout --profile default
```

Status without `--check` reads only the OS credential store. It reports local
credential presence, access-token expiry, the public device key, a `phase`, and
`nextAction` with a command and argument array preserving the exact server,
profile and requested signing policy. It does not prove server readiness.

`status --check` verifies authenticated catalog access, reads credential status
and validates the live signing context for **every enrolled business**, including
the connection ID, public key, policy profile and expiry. Read access covers all
businesses authorized by OAuth; signing readiness covers only the frozen enrolled
subset (`readOnlyScope: all_authorized_businesses`,
`signingScope: enrolled_businesses`). It does not imply financial permission for
other authorized businesses. An all-read-only connection reports
`read_only_ready`, `signingStatus: read_only` and `signingScope: none` successfully.
It can refresh OAuth
but never starts or executes a payment, registers provider credentials, revokes a
grant, or generates a replacement key. The server's short registration window
can expire while already registered signing bindings remain active. The check
tests those bindings instead of treating enrollment `expired` as proof that they
are unusable. Incomplete registrations after that window closes require new
user consent; `enroll-key` cannot extend the window. A failed check retains local credentials unless refresh-token
consumption is uncertain. A failed network check is not evidence that consent
must be repeated.

`readOnlyStatus` and `signingStatus` are independent. `signing_ready` requires
verified bindings for all enrolled businesses and supported signed tools in the
live catalog. Partial registration lists each business separately. Registered
credentials with no compatible signed tools produce
`server_capability_unavailable`; reauthorizing does not enable a server feature
flag or add protocol support. Readiness is a snapshot and does not override
permissions, transaction limits, approval rules, balance or fee checks.

The local stdio catalog always includes `reah_local_connection_status`, even
before login or when remote tool discovery fails. The Agent can call it with
`{"check":true}` and follow `nextAction`. This is a local connection diagnostic,
not an additional hosted business tool. Remote catalog failures leave only this
diagnostic visible; the live check reports the error instead of presenting an
empty catalog as a successful connection. No tokens or private keys are returned.

Use `enroll-key` to resume an interrupted signing registration. It completes any
missing possession proof and opens the current connection's registration page,
preserving its grant, device key and businesses. With `--no-browser --json`, the
Agent receives a labeled URL to open for the user. Verify completion with
`status --check`; a successful `enroll-key` invocation only means the registration
page was handed off, not that the user approved it. If no selected business
supports signing, enrollment instead reports read access connected without
opening that page. Repeating enrollment does not grant business permissions.

Login disables the old local credentials and revokes the previous connection
before opening new consent. The same profile reuses its registered client ID.
All tools reload credentials on each HTTP request, so running local clients use
the new grant instead of a cached bearer token. A request already in flight may
still finish during reconnection; verify the newly authorized business list
before continuing.

Refresh is automatic, serialized across processes sharing a profile, and saves
rotated credentials in the OS vault. An interrupted refresh requires a new login;
the client never retries a refresh token whose consumption is uncertain. Logout
revokes the whole connection and removes the local credentials and device key.
If revocation cannot be confirmed, local access stays disabled and the command
directs you to disconnect the app in Reah Settings.

The default server is production: `https://platform.reah.com/mcp`. Use matching
`--server` and `--profile` arguments for every command and the host configuration.
Server URLs and profiles isolate clients, credentials and keys. Existing staging credentials are not
migrated or reused: run `reah-mcp login` to authorize production. To manage a
staging connection explicitly, pass `--server https://platform.stg.reah.com/mcp`
with its original `--profile` to every command, including `status` and `logout`.
Tokens and private keys live under the
`Reah MCP Go` OS credential-store namespace. `~/.reah-mcp-go` contains only
coordination files and locks, never credentials. The program does not read
Codex's MCP credential store. If migrating from the retired npm client, disconnect
the old connection in Reah Settings and log in once with Go. The old and new
clients use separate vaults and locks. Do not copy tokens or device private keys.

## Signing boundary

Financial access is optional. Owners, Admins and Operators (the legacy/backend
`Member` role) can select it for their businesses in Reah Web. Viewer, Cardholder
and KYB Collaborator roles cannot select it. Backend requires active membership,
no security cooldown and effective `transaction:initiate` permission; Turnkey
identity, browser credential and policy checks still apply. A role name or local
key alone does not prove signing readiness. Existing approval rules and Agent
transaction limits remain in force; only the business Owner can edit those limits.

Each login generates a fresh P-256 key for that connection and keeps its private
key in the OS vault. Ordinary login remains read-only. To opt into credential
preparation on a server that advertises support:

```sh
reah-mcp login --enroll-key --profile default
reah-mcp status --profile default
# Resume after an interrupted proof submission:
reah-mcp enroll-key --profile default
```

The public key is fixed in the OAuth request before browser consent. Backend
binds it to the authenticated user and connection. OAuth retains read access to
all selected businesses; credential proof and browser registration include only
the eligible subset. Other selected businesses remain read-only. Financial calls
check business permissions before sending signatures and explain missing signing
access. Ask a business Owner to enable the required access or check registration.
An existing signed proof never silently expands when eligibility changes. The
client checks the Hodor proof's purpose, server, client, public key, connection,
businesses and expiry, then signs its exact UTF-8 bytes using SHA-256/P-256 and
a 64-byte IEEE P1363 signature. It sends only the signature; it never sends the
private key or exposes an arbitrary signing tool. Repeated preparation uses the
same challenge and does not extend its lifetime. Financial signing authorization
is limited to 24 hours from original consent. A typed duration error recommends a
new consent for 1 hour or 1 day using the saved signing policy; read access is
retained until the user chooses to replace the grant. `status --check` never
prepares credentials or submits a possession proof, including after an interrupted
login with no saved enrollment receipt. If status explicitly reports that no
server enrollment exists, it offers `enroll-key` to resume the same grant. A
generic registration-not-ready error instead requires inspection and does not
assume that retrying enrollment will help. Business diagnostic lists are runtime
output and are never cached in the OS credential store.

**Successful possession proof means `awaiting_provider`, not an active Turnkey
credential.** When discovery advertises credential registration, login opens the
Reah registration page. An authorized Owner, Admin or Operator (Member) reviews
the connection, local public key, businesses and expiry, then explicitly selects
financial access and confirms registration for the chosen businesses. Web reuses its verified browser login key to stamp each separate
Turnkey registration request. Expired or unavailable browser verification requires
renewed verification on the Reah page; it is not bypassed. The existing per-step Passkey path remains
available as an alternative.

Ordinary OAuth consent does not require enterprise signing access. Credential
registration separately authorizes the new MCP key at Turnkey. If that page
reports `REAUTH_REQUIRED` or expired browser signing access, the Web login session
may still be readable while its signing authorization has expired. Ask the user
to renew authentication on the Reah website, then resume the **same** registration
page. The Go client cannot renew that browser verification, infer its cause from
an incomplete registration alone, or bypass it. Do not run a fresh MCP login or
ask for the user's OTP to repair this Web state. The authorizing user's
confirmation belongs in the browser; per-business protocol requests are not a reason for the Agent to
request a separate interactive verification for each business.

This separately consents to transfer initiation and execution under current
business permissions and approval policy; the OAuth `reah.read` grant alone
cannot move money. Each business has an independent MCP identity and restricted
policies. The browser login key and OTP proof never enter the local MCP program;
the MCP private key never enters the browser. Unknown registration outcomes stop
for reconciliation rather than automatically recreating identities.

After registration, the local client exposes:

- `reah_transfer`: creates a single-recipient wallet transfer approval. Supply
  source instrument-account, wallet, network and instrument IDs, source and
  recipient addresses, the canonical CAIP-19 asset, and a positive integer string
  in the asset's smallest unit. For example, 1 USDC with 6 decimals is `1000000`.
  Wallet balances support `GAS_SOURCE_FROM_WALLET` and `GAS_SOURCE_GAS_STATION`. The selected gas payer is included in the signed intent.
  Use a stable UUID `requestId` for the intended transfer.
- `reah_execution`: executes that transfer approval once its existing approval
  policy is satisfied. It does not approve a pending request. Supply `entityId`
  and the original `approvalId`. The local program verifies Hodor's signed
  request, signs its exact Turnkey body and submits the signature continuation.
  A successful request is not proof of chain settlement.

For wallet swaps, crypto converts and internal Banking transfers, create a separate explicit financial grant:

```sh
reah-mcp login --enroll-key --policy-profile financial-operations-v1 --profile convert
```

The server must support explicit profile enrollment. An authorized user must
review and register this new credential. A wallet-only credential cannot convert.
Follow the authenticated conversion schema, including its server-owned
`preparationContext`, and obtain a fresh quote, principal balance and the selected
payer's gas balance before submitting. Amounts and minimum receive are strings in
standard asset units; do not reuse transfer minor-unit amounts. Minimum-output
binds the maximum source budget and the target receipt floor. Retain the original
request and approval identities, follow normal approval policy, then execute with
`business: crypto_convert`. Request success does not prove settlement; reconcile
the original approval and actual transactions. See [the local protocol](local-protocol.md)
and the live tool schema for exact context fields and supported scope.

For internal Banking transfers, obtain a fresh quote, both owned settlement
identities and available funds for the selected gas payer. Follow the live schema
and supply its `preparationContext`. Gateway checks and encodes the exact frozen
quote, including Banking-paid fee outputs where supported. Preserve the stable
request ID, quote ID and original approval identity. Preparation and approval
creation do not prove execution or settlement.

Banking execution uses the existing Hodor private exact-request binding and
client execution continuation. The client verifies the pinned environment-specific
Hodor signature before stamping exact provider bytes. The server retains business
semantics, current credential checks, quotas, fixed approval journals and replay
protection. Unknown outcomes require reconciliation of the original operation.

The Agent never supplies private keys, signatures or provider request bodies.
Gateway owns financial protobuf schemas and encoding; the client validates the
stable outer approval envelope. See [signing schema ownership](signing-schema.md).
Building the signer does not require a TypeScript generator or business schema
regeneration. A compatible server and client release is required for the prepared
approval protocol; read-only access remains independent.

Deploy matching Hodor, Backend and Gateway contracts and migrations before
enabling their separate enrollment, provider-registration and transfer-execution
flags. All flags default off. The hosted plugin still needs no local process;
financial calls require the registered local key in addition to OAuth.

Disconnect immediately blocks new Gateway calls. Backend durably retries Hodor
revocation; Hodor rejects revoked keys before submitting or coapproving provider
requests and asynchronously removes provider credentials. Requests already
submitted cannot be undone. Neither failed submissions nor refreshes with an
unknown outcome are retried automatically. Inspect the original request/approval
before taking any recovery action; do not create a replacement transfer.

## Checks

`make lint`, `make test` and `make build` check both the hosted plugin and local
client. Local integration tests exercise browser callbacks, MCP initialization
and read calls, rotating refresh, changed business selection and revocation
against a simulated OAuth/Gateway service. Financial tests cover exact protobuf
intent signing, the two-stage execution protocol, signed provider requests,
argument tampering, missing credentials and ambiguous outcomes. They do not access your OS vault or
real financial data. A live login is a separate manual verification.

The hosted plugin must not be changed to an unpublished local executable.

## Choosing a transfer source

After credential registration, use `reah_list_entities` and `reah_list_wallets`
to select the business, wallet, blockchain account and instrument account.
The wallet read returns exact IDs, addresses, network metadata and decimals;
`normalized_values` at each instrument path supplies its reviewed `caip19`. Do
not guess internal IDs or infer native assets from missing token contracts.
For example, 15.25 USDC at 6 decimals is the integer string `15250000`.
Only identified EVM sources are listed in this version. Omitted sources are not
signable through this discovery flow; balances and gas are checked when the
transfer is prepared. Call `reah_transfer`, then `reah_execution` for its original
approval ID once the existing approval policy is satisfied.

## Network and gas selection

Use `reah_list_wallets` to select the exact wallet asset and network. If
multiple networks match and the user did not select one, ask; an EVM address
alone does not identify its network. Convert the requested amount using the
source decimals, then call `reah_estimate_transfer` with the source IDs, recipient
and amount in minor units. It uses the same fee estimator as Reah Web.

The estimate returns two gas options: wallet fees in native-token major units
with a USD equivalent, and Gas Station fees in USD dollars. Existing Reah buffers
are included. Balance checks use the standard-wallet and Gas Station snapshots also used by
Web. For native-token sends, wallet gas requires amount plus fee; Gas Station
requires enough USD balance. The Agent must request a fresh estimate for the exact transfer terms before
submission, check `assetBalance.sufficient` and the selected gas option
`sufficient`, and stop to ask the user when either is false or unavailable.
The local proxy does not issue this query automatically. These instructions are
not an authorization boundary; existing server-side preparation and execution
checks remain authoritative. These are snapshots, not
reservations or fee caps; preparation and execution check again and can reprice.
The preparation query may initialize an empty Gas Station record, like Web; it
never funds that record and is advertised as non-read-only and non-destructive. Do not silently change
the network or gas payer. Explicitly pass the selected `gasSource` to
`reah_transfer`; the local program signs it together with the transfer details.
The hosted read-only connection does not gain these credential-gated tools.

## Gateway protocol contract checks

Client CI consumes `internal/client/testdata/gateway-prepared-corpus.json`,
exported by the actual Gateway encoder and production response projection at
its documented producer revision. This is public synthetic data, not a saved
customer request. Missing or invalid corpus data fails the client contract test.
The corpus covers context-free and context-bearing approvals, context stripping,
descriptive annotations, exact opaque signature bytes and protected bindings.

Gateway candidate CI supplies a newly exported corpus through
`REAH_MCP_GATEWAY_CORPUS`, then runs this same real client validator at a fixed
reviewed client revision. It also verifies authentic synthetic execution
continuations. Neither path adds business decoding or a protocol version to the
client. The Gateway repository's `scripts/test-mcp-client-contract.sh` provides
the combined check against explicit committed repository revisions.

The committed Gateway corpus records its exact producer and additive Ledger API
source revisions plus SHA-256 in `gateway-prepared-corpus.provenance.json`. The
local consumer verifies this digest; candidate Gateway CI consumes fresh output
instead. To reproduce the bootstrap artifact, check out both recorded revisions,
use a temporary Gateway module file pointing the Ledger API module to its
recorded `api/go` checkout, and run `TestExportPreparedApprovalClientCorpus` with
`REAH_MCP_GATEWAY_CORPUS_OUT` set to the destination JSON path. No credentials or
private key are present in this synthetic artifact.
