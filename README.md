# MSIX and `.appinstaller` Wiki

A practical, language-agnostic guide to packaging a plain Windows executable (`.exe`) as an **MSIX** package and keeping it up to date with an **`.appinstaller`** feed.

> **Status:** Written December 2026. Facts were checked against Microsoft documentation where noted. Anything marked **(untested)** or **(unverified)** should be confirmed on a real Windows machine before you rely on it. See [12-reference.md](12-reference.md) for a verification table.

## Who this is for

Teams shipping a command-line tool, service helper, or desktop app built in **any** language (Rust, Go, Python, C#/.NET, C/C++, Node, Java) who want:

- A clean install and uninstall
- Optional automatic updates
- A single, signed, distributable file

You do **not** need Visual Studio or .NET to produce MSIX.

## Pages

| # | Page | What it covers |
|---|------|----------------|
| 01 | [What MSIX is (and is not)](01-what-is-msix.md) | Concepts, anatomy, benefits, limits |
| 02 | [The `.appinstaller` file](02-appinstaller-files.md) | What it is and is not, schema, update settings |
| 03 | [Creating a package](03-creating-a-package.md) | Manifest, assets, `winapp` CLI, manual `makeappx` |
| 04 | [Signing and trust](04-signing-and-trust.md) | Certificates, test vs production, trust |
| 05 | [Hosting and distribution](05-hosting-and-distribution.md) | Web, network share, Store, install commands |
| 06 | [Recommended folder structure](06-folder-structure.md) | Repo, staging, output, and feed layouts |
| 07 | [CI and release automation](07-ci-and-release-automation.md) | Scripts and a pipeline skeleton |
| 08 | [Runtime behavior and gotchas](08-runtime-behavior-and-gotchas.md) | Virtualization, aliases, updates, uninstall |
| 09 | [Troubleshooting](09-troubleshooting.md) | Common errors and diagnostics |
| 10 | [Alternatives](10-alternatives.md) | winget, MSI, self-update, Store |
| 11 | [Language-specific notes](11-language-notes.md) | Rust, Go, Python, .NET, C/C++, Node, Java |
| 12 | [Reference](12-reference.md) | Glossary, links, verification status, open questions |
| 13 | [GitHub Releases and automated deployment](13-github-releases.md) | Tag-to-update pipeline with GitHub Actions and Releases, hosting options, a test to run first |

## The 60-second summary

- **MSIX** is a signed package format (a zip with a manifest) that Windows installs, updates and removes cleanly.
- The **`.appinstaller`** is a small XML file that points to your MSIX and tells Windows how to check for updates. It is *not* the installer itself.
- A plain `.exe` can be packaged as a "full trust" desktop app. For a command-line tool, add an **execution alias** so users can type the command name.
- Packages **must be signed**, and the machine must trust the certificate. This is usually the hardest part.
- Updates come from hosting the `.appinstaller` and MSIX at a stable location: an HTTPS site or a network share.
- Microsoft's **`winapp` CLI** (public preview) can generate the manifest, create a dev certificate and pack the MSIX for any language.

## Decision guide

```
Do you need silent, OS-managed background updates on Windows?
  ├─ Yes → MSIX + .appinstaller (this wiki), or Store distribution
  └─ No  → Consider winget / MSI / self-updater (see 10-alternatives.md)

Can you get a certificate that your users' machines trust?
  ├─ Yes (CA cert, cloud signing, Store, or internal CA via policy) → proceed
  └─ No → MSIX outside the Store will not install for users
```
