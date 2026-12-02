# Tokenmetry agent releases

Public binary downloads for the Tokenmetry agent (`tokenmetry`), the local collector for [Tokenmetry](https://tokenmetry.eu). Product source is maintained separately.

Install on macOS (Apple Silicon or Intel) or Linux (x86_64 or ARM64):

```sh
curl -fsSL https://tokenmetry.eu/install.sh | sh
```

The installer checks SHA-256 before installing into `~/.local/bin`, without sudo.
Release assets include four platform archives, `SHA256SUMS` and `install.sh`.
macOS binaries are not notarized; use the terminal installer. ARM64 Linux builds are cross-compiled and are not runtime-tested in CI.

After installation, run `tokenmetry setup`, then `tokenmetry login`, then `tokenmetry project init` in each repository. Approve the login code in your browser; never share a device token.

Releases before 0.2.0 were named `usage-agent`. On macOS, `tokenmetry setup` moves an existing `usage-agent` installation; on Linux it stops before changing anything and says what to do.
