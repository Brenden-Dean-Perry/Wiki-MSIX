# 01 — What MSIX Is (and Is Not)

## What it is

MSIX is Microsoft's modern Windows app package format. Microsoft describes it as combining the best features of MSI, `.appx`, App-V and ClickOnce.

In practice, an MSIX gives you:

- **Declarative install.** Windows reads a manifest and does the install. There is no custom installer code.
- **Clean uninstall.** The OS knows every file the package placed and removes them.
- **Package identity.** The app gets a stable identity (name, publisher, version).
- **Transactional updates.** An update replaces the old version as a unit, with rollback if it fails.
- **Optional automatic updates** via an `.appinstaller` file (see [02](02-appinstaller-files.md)).
- **Mandatory signing**, which gives users and admins a trust model.

## What it is not

- **Not a language or framework feature.** It works the same for Rust, Go, Python, .NET or C++ binaries. Visual Studio's packaging project is just one convenient front end.
- **Not a sandbox by default.** A packaged classic desktop app normally runs "full trust" and can access the user's files like any exe. It *is* affected by file and registry virtualization (see [08](08-runtime-behavior-and-gotchas.md)).
- **Not the same as the `.appinstaller` file.** The package is the payload; the `.appinstaller` points to it.
- **Not a cross-platform format.** Windows only.
- **Not auto-updating on its own.** Updates require an `.appinstaller` association or the Microsoft Store.
- **Not unsigned-friendly.** An unsigned or untrusted MSIX will not install.

## Anatomy of a package

An `.msix` file is a zip archive. You can rename a copy to `.zip` to inspect it. Typical contents:

| Item | Purpose |
|------|---------|
| `AppxManifest.xml` | Identity, entry points, capabilities, extensions (e.g. execution alias) |
| Your files (`mytool.exe`, DLLs, data) | The payload, installed read-only |
| `Assets/` | Logos referenced by the manifest |
| `AppxBlockMap.xml` | Hash map of the package contents, used for integrity and differential updates |
| `[Content_Types].xml` | Zip content type declarations |
| `AppxSignature.p7x` | The digital signature (present once signed) |

A **bundle** (`.msixbundle`) wraps several packages (for example x64 and ARM64) into one file so a single download works for every architecture.

## Package identity

Every package has an identity declared in the manifest:

| Field | Notes |
|-------|-------|
| `Name` | 3–50 characters: letters, digits, period, dash. Example: `Contoso.MyTool` |
| `Publisher` | Distinguished name. **Must exactly match the signing certificate's subject.** |
| `Version` | Four-part `Major.Minor.Build.Revision`. Must increase with each release. |
| `ProcessorArchitecture` | `x86`, `x64`, `arm64`, or `neutral` |

The `.appinstaller` file must repeat the same `Name`, `Publisher`, `Version` and architecture (see [02](02-appinstaller-files.md)).

## When MSIX is a good fit

- You want clean uninstall and OS-managed updates.
- You can obtain a trusted certificate, or publish through the Microsoft Store (which signs for you).
- Your app is happy with read-only install directories and AppData virtualization.
- You mainly target Windows 10 1809 or later.

## When to think twice

- You need to write to the install directory or system-wide locations. (Not possible for installed files.)
- You must install drivers, kernel components, or deeply integrate with the system. (Limited; check restricted capabilities.)
- Your users cannot trust your certificate and you cannot use the Store.
- You need one installer for macOS, Linux and Windows. (See [10](10-alternatives.md).)

## Tooling overview

| Tool | Role |
|------|------|
| `winapp` CLI | Microsoft's cross-framework CLI: generate manifests, create dev certs, pack and sign (public preview) |
| `makeappx.exe` | Windows SDK tool: pack/unpack MSIX and bundles |
| `signtool.exe` | Windows SDK tool: sign packages |
| MSIX Packaging Tool | Converts an existing *installer* to MSIX by capturing an install; has a package editor. Not needed for a plain exe. |
| Visual Studio packaging project | GUI workflow, mostly used with .NET |
| Third-party (MSIX Hero, Advanced Installer, etc.) | GUIs for inspecting, editing and signing |
