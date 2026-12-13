# 10 — Alternatives and Combinations

MSIX with an `.appinstaller` is one way to ship a Windows executable. This page compares it with other options so you can choose deliberately, or combine them.

## Comparison

| Option | Install | Auto-update | Signing required | Cross-platform | Effort |
|--------|---------|-------------|------------------|----------------|--------|
| **MSIX + `.appinstaller`** | Clean, per-user | **Yes**, OS-level, background | **Yes**, trusted cert | No | Medium–high (certs, hosting) |
| **MSIX via Microsoft Store** | Clean | Yes (Store) | Store signs | No | Medium (Store process) |
| **winget** (portable zip / installer / MSIX) | `winget install` | Manual: `winget upgrade` | Not strictly required for portable/zip | No | Low–medium |
| **MSI** (WiX, cargo-wix, etc.) | Traditional installer | None built in | Recommended | No | Medium |
| **Self-updating binary** | Download or script | Your code | Recommended | **Yes** | Medium |
| **Language package managers** (cargo, pip, npm, dotnet tool) | Developer-oriented | Manual | n/a | **Yes** | Low |
| **Scoop / Chocolatey** | Package manager | Manual | n/a | No | Low |
| **Zip download** | Manual | None | n/a | **Yes** | Lowest |

## winget

- `winget upgrade` and `winget upgrade --all` upgrade installed packages. They run **when the user (or a scheduled task) invokes them**, not silently by default.
- Publishing a new version means submitting a manifest to the community repository. Community GitHub Actions based on **Komac** can automate that on each release.
- winget can install different package types. Microsoft's `winapp` CLI guide explicitly lists winget as a distribution target for an MSIX-packaged CLI.
- Good as a **discovery and install** channel even if you also use MSIX.

## MSI

- Mature and widely understood by enterprise tooling.
- No built-in update checking; a major-upgrade MSI replaces the old install when run.
- Tooling examples: WiX Toolset, and language-specific wrappers.
- Choose MSI if you need machine-wide installs, custom install actions, drivers or services.

## Self-updating binaries

- Your tool checks a release feed (for example GitHub Releases) and replaces itself.
- Works on every OS with the same logic.
- Libraries exist per language (for example `axoupdater` for Rust tools released with cargo-dist, whose updater is documented as experimental and tied to cargo-dist's shell/PowerShell installers; `go-selfupdate` style libraries for Go; Squirrel/Velopack for .NET). Evaluate maintenance status before adopting.
- You own the security: verify signatures or hashes before replacing the binary.

## Release helpers

Some language ecosystems have release tools that generate installers, CI workflows and updaters (for example cargo-dist for Rust, GoReleaser for Go). They commonly target winget, Scoop, Homebrew and zips rather than MSIX. You can still use them for the non-MSIX channels.

## Microsoft Store

- Handles signing, distribution and updates.
- Needs a developer account, identity reservation and certification.
- Restricted capabilities require justification.
- Good for consumer-facing apps. Evaluate whether your CLI fits Store policy.

## Combining channels (common pattern)

| Audience | Channel |
|----------|---------|
| Windows users who want silent updates | MSIX + `.appinstaller` |
| Developers / power users | winget, Scoop, language package manager |
| Cross-platform scripts and CI | Zip/tarball download or release installer script |
| Managed enterprise fleets | MSIX or MSI deployed via Intune / MDM |

Keep **one build pipeline** that produces the binaries, then add a thin packaging step per channel.

## Decision questions

1. Do users need updates without taking action? → MSIX + feed, or Store.
2. Can you obtain and distribute a trusted certificate? → If no, avoid MSIX outside the Store.
3. Do you need Linux and macOS too? → Add a cross-platform channel.
4. Do you need machine-wide install, drivers or services? → MSI.
5. Do your users already have winget? → Add it as a channel regardless.
