# AGW Client — Release Binaries

Public release host for **AGW Client** (Electron desktop app for Claude Code, Codex, and Claude Cowork wiring) and **`@tvps/agw-client-cli`** (npm package for interactive setup).

The application source lives in a private repository. This repo holds only built installers for end-user installation.

## Install

### macOS — Homebrew

```bash
brew tap if414013/tap
brew install --cask agw-client
```

### Windows — winget

```cmd
winget install Tvps.AGWClient
```

### CLI (all platforms) — npm

```bash
npm install -g @tvps/agw-client-cli
```

## Releases

Each release is a tag `vX.Y.Z` with three artifacts:

- `agw-client-X.Y.Z-mac-arm64.dmg` — macOS Apple Silicon
- `agw-client-X.Y.Z-mac-x64.dmg` — macOS Intel
- `agw-client-X.Y.Z-win-x64.exe` — Windows x64 NSIS installer

Binaries are **unsigned** in v0.x. macOS Gatekeeper and Windows SmartScreen will warn on first install AND every update — the warnings recur because each new binary has a different hash. See [first-run bypass instructions](https://github.com/if414013/homebrew-tap#first-run-unsigned-warning).

Managed Windows devices (Smart App Control, WDAC, MDM, S-mode) may block execution entirely with no user-side override.

## Publisher

`tvps.tech` — Issues: [report here](https://github.com/if414013/agent-gateway-releases/issues)
