# 03 — Creating a Package for a Plain `.exe`

This page applies to any language. It assumes you already produce a Windows executable (and any DLLs or data files it needs).

## Overview

```
1. Build the exe for each target architecture
2. Stage the files in a folder
3. Create AppxManifest.xml and Assets
4. Pack  → .msix
5. Sign  → signed .msix
6. (Optional) Bundle multiple architectures → .msixbundle
7. Test-install
```

Two ways to do steps 3–5:

- **Path A: `winapp` CLI** (recommended starting point; public preview)
- **Path B: manual** with `makeappx` and `signtool` from the Windows SDK

---

## Step 1: Build and stage

Produce a release build per architecture (x64, and ARM64 if you support it) and copy everything the app needs into a staging folder:

```
stage/x64/
  mytool.exe
  (any DLLs, data files)
```

Guidelines:

- Prefer **self-contained** binaries (statically linked or bundled runtime) so the package does not depend on machine-wide runtimes.
- Do **not** stage files that your app needs to modify. The install directory is read-only.
- Keep the package small: only ship what the app uses.

## Step 2: The manifest

Every package needs an `AppxManifest.xml` at the root of the staged folder.

### Minimal manifest for a command-line tool (untested)

```xml
<?xml version="1.0" encoding="utf-8"?>
<Package
  xmlns="http://schemas.microsoft.com/appx/manifest/foundation/windows10"
  xmlns:uap="http://schemas.microsoft.com/appx/manifest/uap/windows10"
  xmlns:uap5="http://schemas.microsoft.com/appx/manifest/uap/windows10/5"
  xmlns:uap10="http://schemas.microsoft.com/appx/manifest/uap/windows10/10"
  xmlns:rescap="http://schemas.microsoft.com/appx/manifest/foundation/windows10/restrictedcapabilities"
  IgnorableNamespaces="uap uap5 uap10 rescap">

  <Identity Name="Contoso.MyTool"
            Publisher="CN=Contoso, O=Contoso, C=US"
            Version="1.0.0.0"
            ProcessorArchitecture="x64" />

  <Properties>
    <DisplayName>MyTool</DisplayName>
    <PublisherDisplayName>Contoso</PublisherDisplayName>
    <Logo>Assets\StoreLogo.png</Logo>
  </Properties>

  <Dependencies>
    <TargetDeviceFamily Name="Windows.Desktop"
                        MinVersion="10.0.17763.0"
                        MaxVersionTested="10.0.22621.0" />
  </Dependencies>

  <Resources>
    <Resource Language="en-us" />
  </Resources>

  <Applications>
    <Application Id="MyTool" Executable="mytool.exe"
                 EntryPoint="Windows.FullTrustApplication">
      <uap:VisualElements
          DisplayName="MyTool"
          Description="My command-line tool"
          BackgroundColor="transparent"
          Square150x150Logo="Assets\Square150x150Logo.png"
          Square44x44Logo="Assets\Square44x44Logo.png"
          AppListEntry="none" />
      <Extensions>
        <uap5:Extension Category="windows.appExecutionAlias">
          <uap5:AppExecutionAlias uap10:Subsystem="console">
            <uap5:ExecutionAlias Alias="mytool.exe" />
          </uap5:AppExecutionAlias>
        </uap5:Extension>
      </Extensions>
    </Application>
  </Applications>

  <Capabilities>
    <rescap:Capability Name="runFullTrust" />
  </Capabilities>
</Package>
```

> **Compare with generated output.** Generate a manifest with `winapp manifest generate` (below) and diff it against this sample. Treat the tool's output as the reference.

### Manifest fields that matter

| Field | Guidance |
|-------|----------|
| `Identity/Name` | Stable forever. Changing it makes a different app. |
| `Identity/Publisher` | Must exactly match the certificate subject. |
| `Identity/Version` | Four parts; increase every release. |
| `Identity/ProcessorArchitecture` | One package per architecture. |
| `TargetDeviceFamily MinVersion` | `10.0.17763.0` is Windows 10 1809, the minimum noted in Microsoft's CLI packaging guide. |
| `EntryPoint="Windows.FullTrustApplication"` + `runFullTrust` | Lets a normal Win32 exe run outside an app container. |
| `AppListEntry="none"` | Hides the app from the Start menu (right for CLIs). |
| Execution alias | Puts a command on the user's PATH. See below. |

### Execution alias (for CLIs)

- Declared with `uap5:Extension Category="windows.appExecutionAlias"` and `uap5:ExecutionAlias Alias="name.exe"`.
- The alias must end in `.exe`.
- Add `uap10:Subsystem="console"` (or `desktop4:Subsystem`) so Windows treats it as a console app.
- Minimum OS for this schema: Windows 10 1709.
- When installed, a stub appears under `%LOCALAPPDATA%\Microsoft\WindowsApps\<PackageFamilyName>\`, and the `WindowsApps` folder is normally on the user's PATH.
- Several packages can declare the same alias, but **only one can exist in the alias directory**. Choose a distinctive name.
- A GUI-less app launched from the Start menu would open and close a console window immediately, which is why `AppListEntry="none"` plus an alias is the right pattern for CLIs.

### Capabilities

- `runFullTrust` is a restricted capability. It is allowed for outside-the-Store sideloading and for Store submissions that justify it.
- Add `unvirtualizedResources` only if you truly need to disable AppData virtualization (see [08](08-runtime-behavior-and-gotchas.md)).

## Step 3: Assets

The manifest references logo images. Even a CLI needs placeholders:

| File | Typical size |
|------|--------------|
| `Assets/StoreLogo.png` | 50×50 |
| `Assets/Square44x44Logo.png` | 44×44 |
| `Assets/Square150x150Logo.png` | 150×150 |

`winapp` can generate placeholder assets (and update them from an image).

---

## Path A: Using the `winapp` CLI

`winapp` is Microsoft's open-source Windows App Development CLI. It is in **public preview**, so commands may change. Pin the version in CI.

Install:

```powershell
winget install Microsoft.winappcli --source winget
```

Typical flow (command names from Microsoft's CLI packaging guide):

```powershell
# 1. Generate a base manifest and assets for your executable
winapp manifest generate --executable .\mytool.exe

# 2. Add the execution alias (and any edits) to the generated manifest by hand

# 3. Create a development certificate for local testing
winapp cert generate --if-exists skip

# 4. Pack (and sign if a certificate is provided)
winapp pack .\stage\x64 --output MyTool_1.0.0.0_x64.msix --cert .
```

Notes:

- `winapp pack` takes an input folder of prepared application files and can auto-detect the manifest.
- Run `winapp --help` and `winapp pack --help` for current options. The CLI is changing.
- Microsoft publishes a general CLI-packaging guide and framework guides (including Rust); the approach applies to any exe.
- If you publish to the Microsoft Store, the Store signs the package, so you do not need to sign before submission.

## Path B: Manual with the Windows SDK

`makeappx.exe` and `signtool.exe` ship with the Windows SDK (and are preinstalled on GitHub's `windows-latest` runners).

```powershell
# Pack the staged folder (must contain AppxManifest.xml)
makeappx pack /d stage\x64 /p out\MyTool_1.0.0.0_x64.msix

# Sign
signtool sign /fd SHA256 /f cert.pfx /p $env:CERT_PASS `
  /tr http://timestamp.digicert.com /td SHA256 out\MyTool_1.0.0.0_x64.msix
```

Always **timestamp** signatures so they remain valid after the certificate expires.

### Bundles (multi-architecture)

Put all architecture packages in one folder and bundle them:

```powershell
makeappx bundle /d bundle_input /p out\MyTool_1.0.0.0.msixbundle
```

Then sign the bundle with the same `signtool` command. (Verify the exact switches with `makeappx bundle /?`; bundle versioning options exist.) With a bundle, the `.appinstaller` uses `MainBundle`.

Recent `winapp` releases added bundling support; check its docs if you prefer to stay in one tool.

## Step 4: Test-install

On a test machine that trusts your certificate (see [04](04-signing-and-trust.md)):

```powershell
# Direct install of the package
Add-AppxPackage .\out\MyTool_1.0.0.0_x64.msix

# Or install via the appinstaller, to test the update association
Add-AppxPackage -AppInstaller .\mytool.appinstaller
```

Then verify:

```powershell
Get-AppxPackage Contoso.MyTool          # package registered?
mytool --version                        # alias works from a new terminal?
Remove-AppxPackage <PackageFullName>    # clean uninstall
```

Open a **new** terminal after install so PATH and the alias folder are picked up.

## Checklist before shipping

- [ ] `Publisher` matches the signing cert subject exactly
- [ ] Version increased
- [ ] Alias name is unique and ends in `.exe`
- [ ] Console subsystem set on the alias (for CLIs)
- [ ] Config and cache paths tested under AppData virtualization
- [ ] Package signed and **timestamped**
- [ ] Install, update and uninstall tested on a clean machine
