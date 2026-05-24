# AGW Client — Release Binaries

Public release host for **AGW Client** (Electron desktop app for Claude Code, Codex, and Claude Cowork wiring) and **`@tvps/agw-client-cli`** (npm package for interactive setup).

The application source lives in a private repository. This repo holds only built installers + install/uninstall scripts for end-user installation.

## Install

### macOS — one-liner

```bash
curl -fsSL https://github.com/if414013/agent-gateway-releases/releases/latest/download/install.sh | bash
```

Installs to `/Applications/AGW Client.app`. Requires `sudo` once (the script will prompt). Re-run to update in place — your login is preserved.

### Windows — one-liner (PowerShell)

```powershell
irm https://github.com/if414013/agent-gateway-releases/releases/latest/download/install.ps1 | iex
```

Installs to `C:\Program Files\AGW Client` (per-machine scope). Requires one UAC prompt. Re-run to update in place.

### CLI (all platforms) — npm

For interactive virtual-key setup (Claude Code + Codex):

```bash
npx @tvps/agw-client-cli@latest
```

### Manual download

If you'd rather not pipe a script, grab the installer directly from the [latest release](https://github.com/if414013/agent-gateway-releases/releases/latest):

- `agw-client-X.Y.Z-mac-arm64.dmg` — macOS Apple Silicon
- `agw-client-X.Y.Z-mac-x64.dmg` — macOS Intel
- `agw-client-X.Y.Z-win-x64.exe` — Windows x64 NSIS installer

Verify integrity against `sha256.txt` from the same release:

```bash
# macOS
shasum -a 256 -c sha256.txt

# Windows (PowerShell)
Get-FileHash agw-client-X.Y.Z-win-x64.exe -Algorithm SHA256
```

## Uninstall

### macOS

```bash
curl -fsSL https://github.com/if414013/agent-gateway-releases/releases/latest/download/uninstall.sh | bash
```

### Windows (PowerShell)

```powershell
irm https://github.com/if414013/agent-gateway-releases/releases/latest/download/uninstall.ps1 | iex
```

Both scripts support a reset path that wipes app data (login, settings) in addition to the binary; the in-place path keeps user data intact.

## Release manifest

Each release tag (`vX.Y.Z`) carries 9 assets:

| Asset | Purpose |
|---|---|
| `agw-client-X.Y.Z-mac-arm64.dmg` | macOS Apple Silicon installer (unsigned) |
| `agw-client-X.Y.Z-mac-x64.dmg` | macOS Intel installer (unsigned) |
| `agw-client-X.Y.Z-win-x64.exe` | Windows x64 NSIS installer (unsigned, per-machine) |
| `sha256.txt` | SHA-256 hashes for the 3 binaries |
| `org-plugins-manifest.json` | Vendored Claude org-plugins shipped with this release |
| `install.sh` / `install.ps1` | One-liner installers (macOS / Windows) |
| `uninstall.sh` / `uninstall.ps1` | One-liner uninstallers (macOS / Windows) |

## Unsigned binaries — Gatekeeper / SmartScreen

Binaries ship **unsigned** in v0.x and v1.x. Both Gatekeeper (macOS) and SmartScreen (Windows) will warn on every install AND every update — the warnings recur because each new binary has a different hash. The install scripts handle the first-run bypass; for manual installs:

- **macOS:** right-click the DMG → **Open**, or run `xattr -d com.apple.quarantine ~/Downloads/agw-client-*.dmg` before opening.
- **Windows:** SmartScreen → **More info** → **Run anyway**.

Managed Windows devices (Smart App Control, WDAC, MDM, S-mode) may block execution entirely with no user-side override. Signing is planned for v2.

## Migrating from v0.1.0 (Homebrew or winget)

Homebrew Cask (`if414013/tap`) and winget (`Tvps.AGWClient`) installations from v0.1.0 are **deprecated as of v0.2.0**. To migrate:

```bash
# macOS — uninstall the cask, then re-install via the one-liner
brew uninstall --cask agw-client
brew untap if414013/tap
curl -fsSL https://github.com/if414013/agent-gateway-releases/releases/latest/download/install.sh | bash
```

```powershell
# Windows — uninstall via winget, then re-install via the PowerShell one-liner
winget uninstall Tvps.AGWClient
irm https://github.com/if414013/agent-gateway-releases/releases/latest/download/install.ps1 | iex
```

The deprecated channels will not receive further updates.

## Publisher

`tvps.tech` — Issues: [report here](https://github.com/if414013/agent-gateway-releases/issues)
