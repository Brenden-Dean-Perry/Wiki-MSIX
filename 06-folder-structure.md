# 06 — Recommended Folder Structure

Three separate layouts matter: the **source repository**, the **package staging** folder, and the **published feed**. Keeping them separate makes builds repeatable and the feed predictable.

## 1. Repository layout

Keep packaging inputs next to your source, but out of the way of application code:

```
myapp/
├─ src/                          # application source (any language)
├─ packaging/
│  └─ msix/
│     ├─ AppxManifest.template.xml   # manifest with placeholders (version, arch)
│     ├─ appinstaller.template.xml   # feed template with placeholders
│     ├─ Assets/                     # logos referenced by the manifest
│     │  ├─ StoreLogo.png
│     │  ├─ Square44x44Logo.png
│     │  └─ Square150x150Logo.png
│     └─ README.md                   # how to run the packaging scripts
├─ scripts/
│  ├─ build-package.ps1          # stage → manifest → pack → sign
│  ├─ new-test-cert.ps1          # dev certificate (never committed output)
│  └─ publish-feed.ps1           # upload MSIX + appinstaller
├─ .github/workflows/release.yml # or your CI equivalent
├─ dist/                         # build output (gitignored)
│  ├─ stage/
│  │  ├─ x64/
│  │  └─ arm64/
│  └─ out/
│     ├─ MyApp_1.2.0.0_x64.msix
│     ├─ MyApp_1.2.0.0_arm64.msix
│     ├─ MyApp_1.2.0.0.msixbundle
│     └─ myapp.appinstaller
└─ .gitignore                    # dist/, *.pfx, *.cer (test certs), secrets
```

Rules of thumb:

- **Templates in git, generated files not.** Fill in version and architecture at build time.
- **Never commit** `.pfx` files, passwords or private keys.
- **One source of truth for the version.** Derive the MSIX four-part version from your app version (for example `1.2.3` → `1.2.3.<build>`), rather than editing manifests by hand.

## 2. Package staging layout

What goes *inside* the package (one folder per architecture):

```
dist/stage/x64/
├─ AppxManifest.xml      # generated from the template
├─ myapp.exe             # your binary (any language)
├─ (DLLs, runtime files, data your app needs)
└─ Assets/
   ├─ StoreLogo.png
   ├─ Square44x44Logo.png
   └─ Square150x150Logo.png
```

Do not include:

- Files the app must write to (the install directory is read-only)
- Debug symbols, test files or source code
- Anything with secrets

## 3. Published feed layout

The same layout works on a web host or a network share:

```
<feed root>/                       e.g. https://downloads.example.com/myapp/
│                                  or  \\server\share\myapp\
├─ myapp.appinstaller              # always the current release; upload last
└─ releases/
   ├─ 1.1.0.0/
   │  ├─ MyApp_1.1.0.0.msixbundle
   │  └─ myapp.appinstaller        # optional archived copy of the feed for that release
   └─ 1.2.0.0/
      ├─ MyApp_1.2.0.0.msixbundle
      └─ myapp.appinstaller
```

Why versioned folders:

- **No overwritten files.** A client mid-download never gets half of an old file and half of a new one.
- **Rollback and audit.** Old versions stay available.
- **Simple retention.** Delete old folders on a schedule.

The `MainPackage` / `MainBundle` `Uri` in the root `myapp.appinstaller` points into the newest `releases/<version>/` folder. Keep the **top-level `Uri` attribute** pointing at the root `myapp.appinstaller`, and never rename or move that file after users have installed from it.

### GitHub Releases as the feed

When using GitHub Releases (see [13](13-github-releases.md)), each release is the "versioned folder":

```
Release v1.2.3
├─ MyApp_1.2.3.45.msixbundle
├─ myapp.appinstaller          # fetched via .../releases/latest/download/myapp.appinstaller
└─ SHA256SUMS.txt
```

## 4. Naming conventions

| Item | Convention |
|------|-----------|
| Package file | `<Name>_<Version>_<arch>.msix` (for example `MyApp_1.2.0.0_x64.msix`) |
| Bundle file | `<Name>_<Version>.msixbundle` |
| Feed file | Lowercase, stable: `myapp.appinstaller` |
| Package `Name` | `Company.Product` style, never changes |
| Filenames | Letters, digits, `.`, `_`, `-` only. No spaces or special characters, to keep URLs simple |

## 5. Network share permissions

| Principal | Access |
|-----------|--------|
| Users / Domain Users | Read |
| Release pipeline account | Write (to the feed root only) |
| Everyone else | None |

## 6. Multi-product repositories

If one repo ships several apps, give each its own packaging folder, identity `Name`, feed folder and alias:

```
packaging/
├─ tool-a/msix/...
└─ tool-b/msix/...
```

and use separate feed folders (`/tool-a/`, `/tool-b/`).
