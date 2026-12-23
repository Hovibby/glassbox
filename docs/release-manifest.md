# Signed Release Manifest

Every Glassbox release ships a `manifest.json` alongside the binary archives.
It lists every artifact exactly once with its SHA-256 hash, size, platform, and
kind, and is signed with an Ed25519 private key held only in CI. This lets
anyone verify a release without trusting the build environment.

## Manifest format

```json
{
  "schema_version": "1",
  "version":        "v1.2.3",
  "commit":         "e3b0c44298fc1c149afb4c8996fb92427ae41e4d",
  "build_date":     "2026-01-01T00:00:00Z",
  "sbom_ref":       "glassbox-v1.2.3.spdx.json",
  "artifacts": [
    {
      "name":     "glassbox-linux-amd64.tar.gz",
      "platform": "linux/amd64",
      "sha256":   "<64-hex-chars>",
      "size":     12345678,
      "kind":     "archive"
    },
    {
      "name":     "glassbox-darwin-arm64.tar.gz",
      "platform": "darwin/arm64",
      "sha256":   "<64-hex-chars>",
      "size":     11000000,
      "kind":     "archive"
    },
    {
      "name":  "checksums.sha256",
      "sha256": "<64-hex-chars>",
      "size":  512,
      "kind":  "checksums"
    },
    {
      "name":  "version.txt",
      "sha256": "<64-hex-chars>",
      "size":  64,
      "kind":  "metadata"
    },
    {
      "name":  "glassbox-v1.2.3.spdx.json",
      "sha256": "<64-hex-chars>",
      "size":  987654,
      "kind":  "metadata"
    }
  ],
  "provenance": {
    "signer_identity": "ci-pipeline",
    "key_id":          "<fingerprint>",
    "algorithm":       "ed25519"
  },
  "build_provenance": {
    "source_repository": "https://github.com/dotandev/glassbox",
    "source_ref":        "refs/tags/v1.2.3",
    "commit_sha":        "e3b0c44298fc1c149afb4c8996fb92427ae41e4d",
    "go_version":        "go1.26.0 linux/amd64",
    "build_runner_os":   "ubuntu-24.04",
    "build_workflow":    ".github/workflows/release.yml",
    "build_run_id":      "12345678901",
    "source_date_epoch": 1767225600
  },
  "manifest_hash": "<64-hex-chars>",
  "signature":     "<128-hex-chars>",
  "public_key":    "<64-hex-chars>"
}
```

### Field reference

| Field | Description |
|-------|-------------|
| `schema_version` | Manifest format version. Currently `"1"`. |
| `version` | Semver release tag (e.g. `v1.2.3`). |
| `commit` | Full git commit SHA the release was built from. |
| `build_date` | RFC3339 UTC timestamp of the build. |
| `sbom_ref` | Filename of the SBOM artifact (`.spdx.json`, `.sbom.json`, or `.cdx.json`) if one was generated, otherwise absent. Auto-detected from the release directory when `--sbom-ref` / `SBOM_REF` is not set. The SBOM file is also listed in `artifacts[]` and hashed like every other release file. |
| `artifacts[].name` | Bare filename (no directory). Every release file appears exactly once. |
| `artifacts[].platform` | Target OS/arch in `os/arch` form. Empty for platform-independent files. |
| `artifacts[].sha256` | Lower-case hex SHA-256 of the file. |
| `artifacts[].size` | File size in bytes. |
| `artifacts[].kind` | One of `archive`, `checksums`, `metadata`, `binary`. |
| `provenance.signer_identity` | Human-readable label for the signing entity. |
| `provenance.key_id` | Opaque key identifier (fingerprint, ARN, label). |
| `provenance.algorithm` | Signing algorithm — always `"ed25519"`. |
| `build_provenance` | Optional object recording the source revision and CI environment that produced the release. Part of the signed body (covered by `manifest_hash`); omitted entirely when unset. See [Release Provenance](./release-provenance.md) for verification steps. |
| `build_provenance.source_repository` | Canonical VCS URL of the source repository. |
| `build_provenance.source_ref` | Fully-qualified git ref that was built (e.g. `refs/tags/v1.2.3`). |
| `build_provenance.commit_sha` | Full commit SHA the binaries were compiled from (mirrors top-level `commit`). |
| `build_provenance.go_version` | Go toolchain version used to compile the binaries. |
| `build_provenance.build_runner_os` | Operating system of the CI build runner. |
| `build_provenance.build_workflow` | CI workflow file that produced the release. |
| `build_provenance.build_run_id` | CI run identifier for locating build logs. |
| `build_provenance.source_date_epoch` | Unix timestamp used as `SOURCE_DATE_EPOCH` for reproducible archives. |
| `manifest_hash` | Hex SHA-256 of the canonical JSON of the manifest body (all fields above). This is the exact bytes that were signed. |
| `signature` | Hex Ed25519 signature over the raw bytes of `manifest_hash`. |
| `public_key` | Hex Ed25519 public key that produced `signature`. |

## Artifact naming conventions

Release filenames are defined by `.github/workflows/release.yml`,
`cmd/generate-release-manifest/main.go`, `internal/manifest/manifest.go`, and
`scripts/verify-release.sh`. Both users and automation can identify the target
OS, CPU architecture, and artifact kind directly from the filename and the
manifest's `platform` / `kind` fields.

### Naming patterns

| Artifact class | Pattern | `artifacts[].kind` | `artifacts[].platform` |
|----------------|---------|--------------------|------------------------|
| Raw binary (Linux/macOS) | `glassbox-<goos>-<goarch>` | `binary` | `<goos>/<goarch>` |
| Raw binary (Windows) | `glassbox-windows-<goarch>.exe` | `binary` | `windows/<goarch>` |
| Archive (Linux/macOS) | `glassbox-<goos>-<goarch>.tar.gz` | `archive` | `<goos>/<goarch>` |
| Archive (Windows) | `glassbox-windows-<goarch>.zip` | `archive` | `windows/<goarch>` |
| Checksums | `checksums.sha256` | `checksums` | _(empty)_ |
| Version metadata | `version.txt` | `metadata` | _(empty)_ |
| SPDX 2.3 SBOM | `glassbox-<version>.spdx.json` | `metadata` | _(empty)_ |
| Signed manifest | `manifest.json` | _(not listed — self-skipped)_ | — |

`<goos>` and `<goarch>` use standard Go toolchain values (`go env GOOS GOARCH`;
see `go tool dist list`). `cmd/generate-release-manifest` also recognizes
`.sbom.json` and `.cdx.json` filenames as SBOM metadata when auto-detecting
`sbom_ref`. For VS Code extension `.vsix` packaging names (`glassbox-vscode-<version>.vsix`),
see [Editor Integration — VSIX packaging artifacts](./editor-integration.md#vsix-packaging-artifacts).

### Supported platform and architecture matrix

| `GOOS` | `GOARCH` | Raw binary | Release archive | `platform` field |
|--------|----------|------------|-----------------|------------------|
| `linux` | `amd64` | `glassbox-linux-amd64` | `glassbox-linux-amd64.tar.gz` | `linux/amd64` |
| `linux` | `arm64` | `glassbox-linux-arm64` | `glassbox-linux-arm64.tar.gz` | `linux/arm64` |
| `darwin` | `amd64` | `glassbox-darwin-amd64` | `glassbox-darwin-amd64.tar.gz` | `darwin/amd64` |
| `darwin` | `arm64` | `glassbox-darwin-arm64` | `glassbox-darwin-arm64.tar.gz` | `darwin/arm64` |
| `windows` | `amd64` | `glassbox-windows-amd64.exe` | `glassbox-windows-amd64.zip` | `windows/amd64` |

`windows/arm64` is not currently part of `.github/workflows/release.yml` or
`platformFromName()` in `cmd/generate-release-manifest/main.go`.

### Platform and kind inference rules

- `platformFromName()` strips the outer extension (and trailing `.tar` for
  `.tar.gz`), lowercases the remainder, and matches the five `<os>`/`<arch>`
  pairs above. Unmatched files (such as `checksums.sha256`, `version.txt`, and
  SBOM files) receive an empty `platform` string (omitted in JSON via
  `omitempty`).
- `kindFromName()` assigns `archive` (`.tar.gz`, `.zip`), `checksums`
  (contains `checksum` or ends with `.sha256`), `metadata` (`.spdx.json`,
  `.sbom.json`, `.cdx.json`, `.txt`, `.json`), or `binary` (fallback).
- `detectArtifacts()` skips `manifest.json` and any file ending in
  `manifest.json` to avoid self-referential hashes.
- Automation resolving a target artifact performs a single $O(n)$ scan over
  `artifacts[]` (or builds an $O(n)$ index map keyed by `(platform, kind)` for
  $O(1)$ repeated lookups).

### Examples

**1. Select a platform archive from `manifest.json` (offline)**

Assumptions: Linux, macOS, or WSL; `python3` available; local `manifest.json`
present; no network access or credentials required.

```bash
TARGET_PLATFORM="linux/amd64"
python3 - "$TARGET_PLATFORM" <<'PY'
import json, sys

target = sys.argv[1]
with open("manifest.json", encoding="utf-8") as f:
    manifest = json.load(f)

matches = [
    a for a in manifest.get("artifacts", [])
    if a.get("platform") == target and a.get("kind") == "archive"
]
if len(matches) != 1:
    sys.exit(f"expected 1 archive for {target}, found {len(matches)}")
art = matches[0]
print(f"{art['name']} {art['sha256']} {art['size']}")
PY
```

Expected output:

```text
glassbox-linux-amd64.tar.gz <64-hex-chars> 12345678
```

**2. Cross-compile matching the release naming convention**

Assumptions: Go 1.26+ installed (matching `go.mod`); run from the repository
root; no network access required once module dependencies are cached;
`CGO_ENABLED=0` produces static pure-Go binaries matching
`.github/workflows/release.yml`.

```bash
# Linux amd64
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -trimpath \
  -o dist/release/glassbox-linux-amd64 ./cmd/glassbox

# Windows amd64 (note the .exe suffix)
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -trimpath \
  -o dist/release/glassbox-windows-amd64.exe ./cmd/glassbox
```

Related guides: [Release Provenance](./release-provenance.md),
[Reproducible Builds](./reproducible-builds.md),
[CI Artifacts](./ci-artifacts.md), and
[Navigation Map](./navigation-map.md).

## How signing works

1. The CI `sign-manifest` job builds `cmd/generate-release-manifest` from
   source.
2. It scans `dist/release/`, hashes every file, and serialises the
   `ReleaseManifest` struct to canonical JSON using `json.MarshalIndent`
   (`ordered`, `""`, `"  "`): 2-space indentation, Go struct field order,
   HTML-escaped strings, and a lexicographically sorted artifact list.
3. SHA-256 of that canonical JSON becomes `manifest_hash`.
4. The PKCS#8 PEM Ed25519 private key stored as the `MANIFEST_SIGNING_KEY`
   repository secret signs the raw `manifest_hash` bytes with `ed25519.Sign`.
5. `scripts/sign-manifest.sh` re-reads the written file and re-verifies it
   in-process (`generate-release-manifest --verify`). The CI `sign-manifest`
   job then runs `scripts/verify-manifest.sh` — the offline verifier documented
   below — before `manifest.json` is uploaded as a release artifact.

The private key is **never written to disk** by any script and is **never
embedded** in the manifest or repository.

## Component, license, and dependency findings

A signed release also carries machine-readable supply-chain data so
maintainers and customers can locate component, license, and dependency
findings without reading build logs:

| Finding | Where to look |
|---------|---------------|
| Component inventory (Go modules, Cargo crates, npm packages) | The SPDX 2.3 SBOM named by `sbom_ref` (e.g. `glassbox-v1.2.3.spdx.json`). It is hashed and listed in `artifacts[]` like every other release file, so its integrity is covered by the manifest signature. |
| SBOM structure and manifest coverage | `scripts/verify-sbom.sh <sbom.spdx.json> --manifest manifest.json` — requires only bash and python3. See [CI artifacts](./ci-artifacts.md). |
| Dependency additions, removals, version and license changes between releases | `scripts/sbom-diff.sh <old.spdx.json> <new.spdx.json>`; worked example in [Compatibility matrix](./compatibility-matrix.md). |
| License policy (allowed and prohibited licenses) | [License policy](./license-policy.md) backed by `license-policy.json` at the repository root. |
| Known vulnerabilities in dependencies | `scripts/sbom-vuln-scan.sh` (osv-scanner against Go, Rust, and npm lockfiles); see [Vulnerability scanner](./vulnerability-scanner.md). |

`sbom_ref` is populated automatically when `generate-release-manifest` finds a
`.spdx.json`, `.sbom.json`, or `.cdx.json` file in the release directory, or
explicitly via the `--sbom-ref` flag / `SBOM_REF` environment variable. It is a
pointer only — the SBOM's integrity comes from its own `artifacts[]` entry.

## Offline verification

No Go installation, no `glassbox` binary, and no CI access are required.
You only need **bash** and **python3**; the
[`cryptography`](https://pypi.org/project/cryptography/) Python package is
additionally required for the Ed25519 signature step. Steps 1–4 run without
it — see [Prerequisites](#prerequisites).

### Prerequisites

Hash verification (steps 1–4 of the script) needs only tools that ship with
every mainstream operating system:

| Tool | Purpose | Pre-installed on |
|------|---------|-----------------|
| `bash` 3.2+ | Run the verification script | Linux, macOS, WSL |
| `sha256sum` or `shasum` | Compute artifact hashes | Linux (`sha256sum`), macOS (`shasum -a 256`) |
| `python3` | Parse `manifest.json` | Linux, macOS, most CI images |
| `curl` | Download release files | Linux, macOS, Windows (PowerShell alias) |

Step 5 (Ed25519) additionally requires the Python
[`cryptography`](https://pypi.org/project/cryptography/) package:

```bash
pip install cryptography
```

`openssl` 3.0+ is **not** invoked by `scripts/verify-manifest.sh`; it is only
used by the [manual procedure](#manual-ed25519-verification-without-python3-cryptography)
further down. Without `cryptography` the script still runs steps 1–4, then
stops at step 5 with exit status `2` — the step-5 `[SKIP]` line and the final
`Result:` summary are not printed.

`verify-manifest.sh` exits `0` only when every check passes. A non-zero status
means a check failed (`1`, including a SHA-256 mismatch that stops the run at
step 3) or that step 5 stopped because `cryptography` is unavailable (`2`).

### Environment check

Run this before the verifier so the environment you verified in can be recorded
next to the checksum and signature results — see
[Verification record](#verification-record).

Assumptions: Linux, macOS, or WSL; `bash` 3.2+; no network access, no
credentials, and no `glassbox` binary required.

```bash
uname -sm                      # e.g. Linux x86_64
bash --version | head -1       # e.g. GNU bash, version 5.2.15
python3 -V 2>/dev/null || echo "python3 MISSING"
python3 -c 'import cryptography; print(cryptography.__version__)' 2>/dev/null || \
  echo "cryptography MISSING — run: pip install cryptography"
command -v sha256sum || command -v shasum || echo "sha256 tool MISSING"
```

Expected output on a host that can complete verification:

```text
Linux x86_64
GNU bash, version 5.2.15(1)-release (x86_64-pc-linux-gnu)
Python 3.12.3
42.0.5
/usr/bin/sha256sum
```

`cryptography MISSING` means step 5 cannot complete: install the package with
`pip install cryptography`, or use the
[manual openssl procedure](#manual-ed25519-verification-without-python3-cryptography).

### Hash verification vs signature verification

These two steps protect against different threats and must not be conflated:

| Step | What it checks | Threat it catches |
|------|---------------|-------------------|
| **SHA-256 per artifact** (step 3) | Each downloaded file matches the hash recorded in `manifest.json` | File corrupted in transit or silently replaced on the CDN after signing |
| **Ed25519 signature** (step 5) | `manifest.json` itself was signed by the CI private key and has not been altered since | The manifest was tampered with after CI produced it |

The SHA-256 checks can only be as trustworthy as the manifest file they read
from. The Ed25519 signature is what proves the manifest came from CI and was
not modified afterward. Run both steps for a complete verification.

### Quick start

Assumptions: Linux, macOS, or WSL with `bash`, `python3`, and `curl`; network
access to `github.com` (no credentials); `pip install cryptography` must be
permitted in your environment, otherwise use the
[manual openssl procedure](#manual-ed25519-verification-without-python3-cryptography).
The verifier is kept in `tools/` rather than `.` because check 4 fails on any
file in the artifact directory that the manifest does not list.

```bash
# 1. Download the release artifacts for your platform, plus the manifest
VERSION=v1.2.3
BASE="https://github.com/dotandev/glassbox/releases/download/${VERSION}"

curl -LO "${BASE}/glassbox-linux-amd64.tar.gz"
curl -LO "${BASE}/checksums.sha256"
curl -LO "${BASE}/version.txt"
curl -LO "${BASE}/manifest.json"

# 2. Download the verification script (no build tools needed) into tools/
mkdir -p tools
curl -o tools/verify-manifest.sh \
  "https://raw.githubusercontent.com/dotandev/glassbox/main/scripts/verify-manifest.sh"

# 3. Install the Ed25519 library (once)
pip install cryptography

# 4. Run offline verification
bash tools/verify-manifest.sh manifest.json .
```

Expected output when every artifact listed in the manifest is present locally
(the excerpt shows a three-artifact manifest; a real release lists more files —
see the note below):

```
Verifying release manifest: manifest.json
Artifact directory:         .

1. Validating manifest structure ...
  [PASS] field present: manifest_hash = 4f3e2a1b9c8d7e6f...
  [PASS] field present: signature = 9c8d7e6f0a1b2c3d...
  [PASS] field present: public_key = 1a2b3c4d5e6f7081...
  [PASS] field present: version = v1.2.3...
  [PASS] schema_version=1

2. Checking artifact presence ...
  [PASS] glassbox-linux-amd64.tar.gz present
  [PASS] checksums.sha256 present
  [PASS] version.txt present
  [PASS] 3 artifact(s) listed in manifest

3. Verifying artifact SHA-256 hashes ...
  [PASS] glassbox-linux-amd64.tar.gz
  [PASS] checksums.sha256
  [PASS] version.txt

4. Checking for unlisted artifacts ...
  [PASS] no unlisted artifact files found

5. Verifying Ed25519 signature ...
  [PASS] manifest_hash matches re-derived hash
  [PASS] Ed25519 signature valid

Result: all manifest verification checks passed.
```

The manifest lists **every** file that was in `dist/release/` when it was
signed, including the raw binaries, which are not uploaded to the GitHub
Release page. A partial download therefore reports the files you skipped as
`[FAIL] … missing or empty` in checks 2 and 3 — expected for a subset, not a
corrupted artifact. For a clean end-to-end run, verify a complete
`dist/release/` directory (see [Integration with CI](#integration-with-ci)).

Without the `cryptography` package, steps 1–4 run unchanged but the run then
stops at step 5 with exit status `2`: neither the step-5 result lines nor the
final `Result:` summary are printed. The signature library is therefore
required for a complete verification — install it with `pip install
cryptography`, or use the
[manual openssl procedure](#manual-ed25519-verification-without-python3-cryptography).

### What each check catches

| Check | What it detects |
|-------|----------------|
| Structure validation | Missing or malformed JSON fields in `manifest.json` |
| Artifact presence | A listed file was not downloaded or is empty |
| SHA-256 per file | File was silently corrupted or substituted after signing |
| No unlisted files | Files present locally but missing from the manifest (incomplete manifest) |
| Ed25519 signature | `manifest.json` itself was altered after signing; wrong public key |

### Manual Ed25519 verification (without python3 cryptography)

If you cannot install the `cryptography` package, verify the signature with
`openssl` (version 3.0+):

```bash
# 1. Extract the public key bytes from the manifest
python3 -c "
import json, binascii, sys
d = json.load(open('manifest.json'))
print(binascii.unhexlify(d['public_key']).hex())
" > pub_hex.txt

# 2. Write the DER-encoded SubjectPublicKeyInfo for the Ed25519 key
python3 -c "
import json, binascii
d = json.load(open('manifest.json'))
pub = binascii.unhexlify(d['public_key'])
# Ed25519 SPKI prefix: 30 2a 30 05 06 03 2b 65 70 03 21 00
prefix = bytes.fromhex('302a300506032b6570032100')
open('pub.der', 'wb').write(prefix + pub)
"
openssl pkey -inform DER -pubin -in pub.der -out pub.pem

# 3. Write the signature bytes
python3 -c "
import json, binascii
d = json.load(open('manifest.json'))
open('sig.bin', 'wb').write(binascii.unhexlify(d['signature']))
"

# 4. Write the message (raw hash bytes, not hex)
python3 -c "
import json, binascii
d = json.load(open('manifest.json'))
open('hash.bin', 'wb').write(binascii.unhexlify(d['manifest_hash']))
"

# 5. Verify with openssl
openssl pkeyutl -verify -pubin \
  -inkey pub.pem \
  -sigfile sig.bin \
  -in hash.bin \
  -pkeyopt digest:none
# Output: Signature Verified Successfully
```

## Verification record

Copy this table into the release PR or review ticket so every reviewer records
the same three things — environment, checksums, and signature — in the same
shape. Fill one row per verification run.

| Field | Value |
|-------|-------|
| Release version (`manifest.json` → `version`) | `v1.2.3` |
| `manifest_hash` (first 16 characters) | `<16-hex-chars>` |
| `public_key` matches the pinned key (see [Pinning a trusted public key](#pinning-a-trusted-public-key)) | yes / no |
| Checks 1–4 (structure, presence, SHA-256, no unlisted files) | pass / fail |
| Check 5 (Ed25519 signature) | pass / fail / stopped (`cryptography` missing) |
| Environment (from [Environment check](#environment-check)) | `<uname>`, `bash <ver>`, `python3 <ver>`, `cryptography <ver>` |
| Verified by / date | `<handle>` / `<YYYY-MM-DD>` |

## Key management

### Generating the signing key

```bash
# Generate an Ed25519 key pair (requires openssl 3.0+)
openssl genpkey -algorithm ed25519 -out release-key.pem

# Extract the public key for distribution / verification
openssl pkey -in release-key.pem -pubout -out release-key-pub.pem

# View public key fingerprint
openssl pkey -in release-key-pub.pem -pubin -text -noout
```

### Storing the key securely

- Store `release-key.pem` as a **GitHub Actions repository secret** named
  `MANIFEST_SIGNING_KEY` (Settings → Secrets and variables → Actions → New
  repository secret).
- **Never commit** `release-key.pem` to the repository.
- Rotate the key by generating a new pair, updating the secret, and noting the
  rotation in release notes so downstream verifiers can update their trusted key.
- The **public key** (`public_key` field in every `manifest.json`) can be
  committed to the repository or published on the project website so verifiers
  always have a known-good reference.

### Pinning a trusted public key

To automatically detect key rotation or compromise, pin the expected public key
in your verification workflow:

```bash
EXPECTED_PUB="1a2b3c4d..."   # paste the hex public key from a trusted release

ACTUAL_PUB=$(python3 -c "import json; d=json.load(open('manifest.json')); print(d['public_key'])")

if [ "${ACTUAL_PUB}" != "${EXPECTED_PUB}" ]; then
  echo "ERROR: public key mismatch — possible key rotation or tampering"
  exit 1
fi
echo "Public key matches pinned value"
```

## Failure modes

| Failure | Cause | Resolution |
|---------|-------|------------|
| `manifest_hash mismatch` | `manifest.json` was edited after signing | Re-download `manifest.json` from the official release page |
| `Ed25519 signature INVALID` | Manifest or key tampered | Obtain manifest from a trusted source; verify public key fingerprint |
| `<file> missing or empty` | Artifact not downloaded | Download the missing file from the release page |
| `[FAIL] <file>: expected <16-hex>... got <16-hex>...` | File corrupted in transit or substituted | Re-download the file and re-verify |
| `artifact not listed in manifest` | Local file not covered by manifest | Cross-check the release page; do not use uncovered files |
| Run stops at step 5 with exit status `2`, no `Result:` line | Python `cryptography` package not installed | `pip install cryptography`, or use the [manual openssl procedure](#manual-ed25519-verification-without-python3-cryptography) |
| `GLASSBOX_MANIFEST_SIGNING_KEY is not set` (CI) | `MANIFEST_SIGNING_KEY` repository secret not configured | Add the key as a repository secret in Settings → Secrets → Actions |

Steps 1, 2, and 4 continue after a failure and still print the final `Result:`
summary. A SHA-256 mismatch (step 3) or a missing `cryptography` package
(step 5) stops the run immediately instead, so the remaining steps and the
`Result:` line are not printed.

## Integration with CI

The `GLASSBOX_MANIFEST_SIGNING_KEY` environment variable (or `--signing-key`
flag) is the only credential needed. It is injected from the
`MANIFEST_SIGNING_KEY` repository secret and is never printed in logs.

Assumptions for everything below: run from the repository root; GNU make and a
Go toolchain matching `go.mod`; `GLASSBOX_MANIFEST_SIGNING_KEY` set to a
PKCS#8 PEM Ed25519 private key (file path or literal PEM); no network access
once module dependencies are cached.

The Makefile wraps both scripts — `manifest-sign` depends on `package`, so it
cross-compiles and packages first:

```bash
GLASSBOX_MANIFEST_SIGNING_KEY="$(cat ./release-key.pem)" make manifest-sign
make manifest-verify
```

To call the scripts directly from a custom pipeline:

```bash
# Build and package first
make package

# Sign (key comes from environment)
export GLASSBOX_MANIFEST_SIGNING_KEY="$(cat /path/to/release-key.pem)"
bash scripts/sign-manifest.sh dist/release

# Verify offline
bash scripts/verify-manifest.sh dist/release/manifest.json dist/release
```

For a full local replication of the release workflow, see
[Local CI Replication](./local-ci-replication.md).
