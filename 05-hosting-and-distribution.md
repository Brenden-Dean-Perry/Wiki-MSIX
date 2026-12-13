# 05 — Hosting and Distribution

An `.appinstaller` feed is just static files in a location Windows can reach. Choose the location based on who your users are.

| Option | Best for | Notes |
|--------|----------|-------|
| **HTTPS web host / CDN** | Public or remote users | Needs correct MIME types and headers |
| **Network share (UNC)** | Internal / corporate machines | Simplest setup; users need read access |
| **Microsoft Store** | Consumer distribution | Store signs and updates; no feed to host |
| **Intune / MDM / enterprise tools** | Managed fleets | Can deploy MSIX directly; see your MDM docs |

## Option 1: Web hosting

### Requirements (documented by Microsoft)

- Prefer **HTTPS**. HTTP works but is discouraged on public networks.
- The server must send correct **`Content-Type`** headers:

| Extension | MIME type |
|-----------|-----------|
| `.msix` | `application/msix` |
| `.msixbundle` | `application/msixbundle` |
| `.appx` | `application/appx` |
| `.appxbundle` | `application/appxbundle` |
| `.appinstaller` | `application/appinstaller` |

- The server must send **`Content-Length`**, and support **HTTP/1.1 byte-range requests**.
- URLs inside the `.appinstaller` must **exactly match** the real hosted locations.
- Vanity or redirecting URLs have caused errors. Microsoft's troubleshooting page notes vanity URLs are not supported. Whether redirecting hosts such as GitHub Releases work is **unverified**: test before relying on them. See [13](13-github-releases.md) for a test procedure and for GitHub Pages / Releases topologies.
- Microsoft's troubleshooting guide says GitHub Pages and Azure Static Web Apps may need explicit MIME configuration or a custom hosting solution for these file types.
- `Content-Length` must be present on **both GET and HEAD** responses.

Missing or wrong headers typically produce generic errors such as `0x80072F76` or "App installation failed."

### Install links on a web page

- The **`ms-appinstaller:` protocol is disabled by default** (since December 2023). Many old tutorials still show `ms-appinstaller:?source=...` links; they no longer work for most users.
- Link **directly to the `.appinstaller` file**. The browser downloads it and the user opens it, which launches App Installer.
- Enterprises can re-enable the protocol with the `EnableMSAppInstallerProtocol` policy (Policy CSP: DesktopAppInstaller). Note the policy wording is counter-intuitive; read the docs before setting it.

### Hosting examples

- Azure Blob Storage static site, S3 + CloudFront, or IIS all can serve the correct headers with configuration.
- IIS: add MIME map entries in `web.config`. ASP.NET Core: configure the static file content type provider.

## Option 2: Network share

Microsoft's own App Installer overview describes an IT admin putting the `.appinstaller` on a share.

- Supported from **Windows 10 1803** onward (1709 supported HTTP endpoints only).
- The URI schemes allowed in an `.appinstaller` include `http`, `https` and `file`.
- No MIME type or web server configuration is needed.

Guidance:

- Use a **UNC path** (`\\server\share\mytool\...`) rather than a mapped drive letter. Drive mappings belong to a user's logon session and may not resolve for background update tasks. (Precaution; the background-task behavior is **unverified**.)
- Confirm the exact `Uri` syntax (UNC vs `file:` URI) with a test using `Add-AppxPackage -AppInstaller`.
- Grant users **read** access; limit **write** access to the release identity.
- Updates only happen when the machine can reach the share. Off-network laptops catch up when they reconnect.
- Certificate trust still applies (deploy it via policy).

Suggested layout is in [06](06-folder-structure.md).

## Option 3: Microsoft Store

- Store distribution handles signing and updates.
- You reserve a package identity and submit for certification.
- Restricted capabilities like `runFullTrust` need justification.
- No `.appinstaller` is needed.
- Suitable if you want consumer reach and no certificate management. Review Store policies for command-line tools.

## Installing from the feed

### Interactive

Double-click the downloaded `.appinstaller` (opens App Installer).

### PowerShell

```powershell
Add-AppxPackage -AppInstaller .\mytool.appinstaller
```

A local copy of the file is the documented troubleshooting method. Installing directly from a URL or UNC path with the same cmdlet is worth testing in your environment.

### Updating

Nothing to run. Windows checks according to `UpdateSettings`. For testing, publish a higher version and wait for the next check; the exact way to trigger an immediate check was not verified.

### Uninstalling

```powershell
Get-AppxPackage Contoso.MyTool | Remove-AppxPackage
```

## Release process

1. Increase the version in the package manifest.
2. Build, pack and sign the MSIX (or bundle).
3. Upload it to a **versioned folder** (see [06](06-folder-structure.md)).
4. Update the `.appinstaller`: `MainPackage` `Version` and `Uri`.
5. Upload the `.appinstaller` **last**, so clients never see a feed that points at a missing file.
6. Smoke-test: install from the feed on a clean VM, then publish a higher version and confirm the update.

## Rollback

- Keep old versioned folders.
- To roll back, point the `.appinstaller` at an older package. Windows normally will not install an older version over a newer one unless `ForceUpdateFromAnyVersion` is set (2021 schema). The safer approach is usually to publish a **new, higher version** that contains the old code.
