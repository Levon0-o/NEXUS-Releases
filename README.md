# NEXUS Releases

Official distribution point for signed NEXUS portable Windows releases.

## Downloads

Published builds are available on the [GitHub Releases page](https://github.com/Levon0-o/NEXUS-Releases/releases).

## Integrity and authenticity

Each release includes a signed `manifest.json`. NEXUS verifies the Ed25519 signature, archive size, and SHA-256 digest before staging an update. Installation requires explicit user approval. The signing private key is kept outside this repository and is never included in the application.

## Release channels

- **Stable** — production releases.
- **Beta** — pre-release testing.
- **Development** — development snapshots.
