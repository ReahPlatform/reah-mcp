# Go client releases

Go module versions use root SemVer tags such as `v0.1.0`. Hosted plugin
manifests keep their own version; a client release does not change them.
Do not reuse a tag or overwrite a release archive after distribution.

From a clean checkout of the intended `main` commit:

```sh
make lint
make test
make build
make release-go VERSION=v0.1.0
```

Review the binaries and checksums in `dist/go/v0.1.0`. When authorized to release,
create and push the matching `v0.1.0` tag, then run **Release Go client** on main
with that existing tag. The workflow verifies the tag is on main, runs checks,
builds macOS/Linux/Windows clients for AMD64/ARM64 with CGO disabled, verifies
SHA-256 checksums, and creates a **draft** GitHub release. Review and publish the
draft separately. No release happens on an ordinary push.

Users can install from the public source with `go install`. Official binaries
become available on [GitHub Releases](https://github.com/ReahPlatform/reah-mcp/releases)
after the release owner publishes the draft.

## Signed automatic update channel

The stable update channel uses the latest published GitHub release:

```text
https://github.com/ReahPlatform/reah-mcp/releases/latest/download/update.json
```

Before the first official release, configure these GitHub Actions values:

- Repository variable `REAH_MCP_UPDATE_PUBLIC_KEY`: base64-encoded 32-byte
  Ed25519 public key, embedded in every release executable.
- Repository secret `REAH_MCP_UPDATE_SIGNING_SEED`: base64-encoded 32-byte
  Ed25519 seed generated and retained securely by the release owner. Never
  commit it, put it in build arguments, or distribute it with the client.

The workflow fails if the trust root is missing or the signing key does not
match. The private seed is available only to the manifest signing step, after
compilation. The updater downloads published release assets anonymously. The
local MCP service continues to work while no update is available.

For a local release build with updates enabled, export the public key and
`REAH_MCP_UPDATE_URL` set to the channel URL above, then run `make release-go`.
Run `go run scripts/sign_update.go dist/go/v0.1.0` in an environment with the
signing seed and matching public key. Without this configuration, local builds
remain usable but do not auto-update. Do not distribute those builds as official
automatically updating releases.

Release artifacts include six archives, six raw executable assets, SHA256SUMS,
`update-manifest.json` and signed `update.json`. The envelope base64-encodes the payload and signature. The signature covers the exact
decoded payload bytes with the `reah-mcp-update-v1` domain prefix. Metadata binds
a stable version, publication/expiry times, and each platform's immutable HTTPS
URL, byte size and SHA-256 digest. New downloads require a valid signature and
unexpired metadata; cache activation rechecks authenticity and executable bytes.
The signer verifies the same schema and validity rules as the client.

Review the **draft** release and publish it as GitHub's latest stable release
only after all assets are present. Never overwrite executables for an existing
version or mark an older version as latest. Release metadata expires after 30
days; if no new client release is planned, refresh only the publication and
expiry timestamps in `update-manifest.json`, re-sign with the same key, and
replace only those two metadata assets on the latest release before expiry.
Never change its version, executable URLs, hashes or sizes during refresh.
Existing cached binaries keep working offline after expiry. Changing the trust
root requires users to manually install a newly trusted launcher; this updater
does not implement automatic key rotation.
