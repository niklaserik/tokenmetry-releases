# AI Usage Ledger agent releases

Public binary downloads for the AI Usage Ledger local collector. Product source is maintained separately.

Install on macOS (Apple Silicon or Intel) or Linux (x86_64 or ARM64):

```sh
curl -fsSL https://usage-ledger.h6s.eu/install.sh | sh
```

The installer checks SHA-256 before installing into `~/.local/bin`, without sudo.
Release assets include four platform archives, `SHA256SUMS` and `install.sh`.
macOS binaries are not notarized; use the terminal installer. ARM64 Linux builds are cross-compiled and are not runtime-tested in CI.

After installation, run `usage-agent login`, `usage-agent setup`, then `usage-agent project init` in each repository. Approve the login code in your browser; never share a device token.
