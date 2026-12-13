# 07 — CI and Release Automation

Scripts and a pipeline skeleton for building, signing and publishing. **All code here is untested starting material.** Adapt paths, names and secrets to your project.

> For a full tag-to-release pipeline on GitHub (draft releases, environments, feed on GitHub), see [13](13-github-releases.md).

## Pipeline stages

```
1. Build binaries (per architecture)
2. Compute package version
3. Stage files + render manifest
4. makeappx pack (per arch) → sign
5. makeappx bundle → sign
6. Render .appinstaller
7. Upload packages, then .appinstaller
8. Smoke test (clean VM, optional)
```

Run on a **Windows** runner. The Windows SDK tools (`makeappx`, `signtool`) are preinstalled on GitHub's `windows-latest` runners; verify for other CI systems.

## Version mapping

MSIX versions have four numeric parts. A common mapping:

```
app version 1.2.3, build 45  →  1.2.3.45
```

Use a monotonically increasing build number (CI run number) so every release is strictly greater than the last.

## Build script sketch (PowerShell)

```powershell
# scripts/build-package.ps1
param(
  [Parameter(Mandatory)] [string] $Version,       # e.g. 1.2.3.45
  [Parameter(Mandatory)] [ValidateSet('x64','arm64')] [string] $Arch,
  [Parameter(Mandatory)] [string] $BinaryPath,    # built exe for this arch
  [string] $Publisher = 'CN=Contoso, O=Contoso, C=US',
  [string] $PfxPath,
  [string] $PfxPassword
)

$ErrorActionPreference = 'Stop'
$stage = "dist/stage/$Arch"
$out   = "dist/out"
New-Item -ItemType Directory -Force $stage, $out | Out-Null

# 1. Stage payload
Copy-Item $BinaryPath "$stage/myapp.exe" -Force
Copy-Item packaging/msix/Assets "$stage/Assets" -Recurse -Force

# 2. Render manifest from template
(Get-Content packaging/msix/AppxManifest.template.xml -Raw) `
  -replace '{{VERSION}}', $Version `
  -replace '{{ARCH}}', $Arch `
  -replace '{{PUBLISHER}}', $Publisher |
  Set-Content "$stage/AppxManifest.xml" -Encoding utf8

# 3. Pack
$msix = "$out/MyApp_${Version}_$Arch.msix"
makeappx pack /d $stage /p $msix /o
if ($LASTEXITCODE) { throw "makeappx failed" }

# 4. Sign + timestamp
if ($PfxPath) {
  signtool sign /fd SHA256 /f $PfxPath /p $PfxPassword `
    /tr http://timestamp.digicert.com /td SHA256 $msix
  if ($LASTEXITCODE) { throw "signtool failed" }
}
```

## Bundle and feed script sketch

```powershell
# scripts/publish-feed.ps1  (sketch)
param(
  [Parameter(Mandatory)] [string] $Version,
  [Parameter(Mandatory)] [string] $FeedRoot,        # UNC path or local upload dir
  [string] $BaseUrl                                  # public URL prefix if hosting on the web
)

$ErrorActionPreference = 'Stop'

# Bundle all arch packages for this version
$inputDir = "dist/bundle_input"
New-Item -ItemType Directory -Force $inputDir | Out-Null
Copy-Item "dist/out/MyApp_${Version}_*.msix" $inputDir -Force
$bundle = "dist/out/MyApp_$Version.msixbundle"
makeappx bundle /d $inputDir /p $bundle /o

# NOTE: the bundle's own version must line up with MainBundle Version in the
# .appinstaller. Check `makeappx bundle /?` for the bundle version switch (e.g. /bv)
# and set it explicitly rather than relying on defaults. (unverified)

# (sign the bundle here with signtool, same as packages)

# Upload into a versioned folder
$releaseDir = Join-Path $FeedRoot "releases/$Version"
New-Item -ItemType Directory -Force $releaseDir | Out-Null
Copy-Item $bundle $releaseDir -Force

# Render the feed from the template
$feedBase = if ($BaseUrl) { $BaseUrl } else { $FeedRoot }
(Get-Content packaging/msix/appinstaller.template.xml -Raw) `
  -replace '{{VERSION}}', $Version `
  -replace '{{FEED_URI}}', "$feedBase/myapp.appinstaller" `
  -replace '{{PACKAGE_URI}}', "$feedBase/releases/$Version/MyApp_$Version.msixbundle" |
  Set-Content dist/out/myapp.appinstaller -Encoding utf8

# Upload the feed LAST so clients never see a dangling reference
Copy-Item dist/out/myapp.appinstaller $FeedRoot -Force
```

> The `.appinstaller` top-level `Version` should also increase when the feed changes. Reuse the package version or keep a separate counter.

## `appinstaller.template.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<AppInstaller
    xmlns="http://schemas.microsoft.com/appx/appinstaller/2021"
    Version="{{VERSION}}"
    Uri="{{FEED_URI}}">
  <MainBundle
      Name="Contoso.MyApp"
      Publisher="CN=Contoso, O=Contoso, C=US"
      Version="{{VERSION}}"
      Uri="{{PACKAGE_URI}}" />
  <UpdateSettings>
    <OnLaunch HoursBetweenUpdateChecks="12" />
    <AutomaticBackgroundTask />
  </UpdateSettings>
</AppInstaller>
```

## GitHub Actions skeleton (untested)

```yaml
name: release
on:
  push:
    tags: ['v*']

jobs:
  package:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4

      # Build your binaries here (language-specific), producing:
      #   build/x64/myapp.exe and build/arm64/myapp.exe

      - name: Decode signing certificate
        shell: pwsh
        run: |
          [IO.File]::WriteAllBytes("cert.pfx",
            [Convert]::FromBase64String($env:PFX_BASE64))
        env:
          PFX_BASE64: ${{ secrets.SIGNING_PFX_BASE64 }}

      - name: Package x64
        shell: pwsh
        run: >
          ./scripts/build-package.ps1
          -Version "${{ vars.APP_VERSION }}.${{ github.run_number }}"
          -Arch x64 -BinaryPath build/x64/myapp.exe
          -PfxPath cert.pfx -PfxPassword "${{ secrets.SIGNING_PFX_PASSWORD }}"

      - name: Package arm64
        shell: pwsh
        run: >
          ./scripts/build-package.ps1
          -Version "${{ vars.APP_VERSION }}.${{ github.run_number }}"
          -Arch arm64 -BinaryPath build/arm64/myapp.exe
          -PfxPath cert.pfx -PfxPassword "${{ secrets.SIGNING_PFX_PASSWORD }}"

      - name: Remove certificate
        if: always()
        shell: pwsh
        run: Remove-Item cert.pfx -ErrorAction SilentlyContinue

      - uses: actions/upload-artifact@v4
        with:
          name: msix
          path: dist/out/*
```

Publishing to a network share from a cloud runner needs a self-hosted runner on the network, or a separate publish step with network access. For web hosting, add a step that uploads to your storage service, `.appinstaller` last.

## Using `winapp` in CI

`winapp` can be installed via winget or downloaded, and also has an npm package. Because it is a **public preview**, pin an exact version and review release notes before upgrading. Its `pack` command can replace the manual `makeappx` step.

## Secrets handling

- Store the certificate and password in encrypted secrets.
- Avoid echoing secrets in logs.
- Delete the decoded `.pfx` from the runner after signing.
- Prefer a cloud signing service where the private key never leaves the service.
- Restrict who can trigger release jobs.

## Checks to automate

- `makeappx` exit code and `signtool verify` pass
- Manifest `Publisher` equals the certificate subject
- Package version is greater than the last published version
- `.appinstaller` values match the manifest (`Name`, `Publisher`, `Version`, architecture)
- Required MIME types and headers on the host (a quick `curl -I` check)
