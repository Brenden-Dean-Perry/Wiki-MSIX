# 09 — Troubleshooting

## First steps

1. **Install a local copy** to separate package problems from hosting problems:

```powershell
Add-AppxPackage .\MyApp_1.2.0.0_x64.msix            # package only
Add-AppxPackage -AppInstaller .\myapp.appinstaller  # feed association
```

2. Read the **event logs**: Event Viewer → Applications and Services Logs → Microsoft → Windows → **AppXDeployment-Server** (and AppXDeployment). Microsoft's troubleshooting docs also reference App Installer event logs.
3. Check the signature and certificate trust (see below).

## Symptom table

| Symptom | Likely cause | What to check |
|---------|-------------|---------------|
| "Publisher not trusted", install blocked | Certificate not trusted on this machine | Import the public cert to Trusted People (testing) or deploy trust by policy |
| Signing fails / package refuses to sign | `Publisher` in manifest ≠ certificate subject | Compare strings exactly, including spacing and order of `CN`, `O`, `C` |
| `makeappx pack` fails | Malformed or invalid manifest, missing referenced assets | Validate the XML; check that every `Assets\...` path exists |
| Package installs but command not found | Alias missing or terminal not refreshed | Open a new terminal; check `%LOCALAPPDATA%\Microsoft\WindowsApps\` for the alias folder; confirm alias ends in `.exe` |
| Alias exists but output is lost or window flashes | Alias lacks console subsystem, or launched via Start | Add `uap10:Subsystem="console"`; keep `AppListEntry="none"` |
| Another program runs instead of yours | Alias name collision | Choose a unique alias; only one package can own an alias |
| "App installation failed", `0x80072F76` or generic errors from a URL | Wrong `Content-Type`, missing `Content-Length`, no range support | Fix server headers (see [05](05-hosting-and-distribution.md)) |
| `.appinstaller` fails to parse | Schema/namespace mismatch with this Windows build, non-ASCII or escaped characters, both `MainPackage` and `MainBundle` | Use a namespace the OS supports; validate UTF-8 ASCII-only; use one main element |
| Install fails with "parameter is incorrect" | Vanity or redirected URL, unreachable files | Use direct, stable URLs; make sure every referenced file is accessible |
| Install succeeds but no auto-updates | Installed from bare `.msix`, not the `.appinstaller` | Reinstall via the feed |
| Update never arrives | `.appinstaller` not updated, version not higher, or values don't match manifest | Compare `Name`, `Publisher`, `Version`, `ProcessorArchitecture`; confirm the new package version is higher |
| Web link "ms-appinstaller protocol has been disabled" | Protocol disabled by default since December 2023 | Link directly to the `.appinstaller` file instead |
| Data "disappeared" after uninstall | AppData virtualization | See [08](08-runtime-behavior-and-gotchas.md) |
| Another tool can't see your config | AppData virtualization | Same |
| Works on one PC, not another | Older Windows build, certificate trust, App Installer component missing | Check OS version, App Installer installed, cert trust |
| Nothing happens clicking a web install link | App Installer app missing or disabled | Check Settings → Apps for App Installer |

## Windows version notes

| Windows 10 build | Notes |
|------------------|-------|
| 1607 | App Installer app introduced; `.appinstaller` not supported |
| 1709 | `.appinstaller` introduced; HTTP endpoints only; fixed 24-hour checks |
| 1803 | UNC/share locations; configurable update checks; `AutomaticBackgroundTask` |
| 1809 | Minimum used in Microsoft's CLI packaging guide |
| 21H2 / Windows 11 | Newer schema (2021) features |

## Verify the signature

```powershell
Get-AuthenticodeSignature .\MyApp_1.2.0.0_x64.msix | Format-List
signtool verify /pa /v .\MyApp_1.2.0.0_x64.msix
```

If the status is not "Valid", the machine does not trust the chain.

## Inspect a package

```powershell
# Copy and rename to .zip, then extract to look at AppxManifest.xml
Copy-Item .\MyApp.msix .\MyApp.zip
Expand-Archive .\MyApp.zip .\inspect
```

Or use a tool such as MSIX Hero or the MSIX Packaging Tool's package editor.

## Check HTTP headers on the feed

```powershell
curl.exe -I https://downloads.example.com/myapp/myapp.appinstaller
curl.exe -I https://downloads.example.com/myapp/releases/1.2.0.0/MyApp_1.2.0.0.msixbundle
```

Look for the right `Content-Type`, a `Content-Length`, and `Accept-Ranges: bytes`.

## Reset and retry

```powershell
Get-AppxPackage Contoso.MyTool | Remove-AppxPackage
```

Then reinstall from the feed. After changing a feed in place, wait for caches to clear or test with a fresh machine.

## When to ask for help

Collect: Windows build number, the exact error text or code, the `AppXDeployment-Server` log entries, the manifest `Identity`, the `.appinstaller` contents and the certificate subject. Microsoft's MSIX troubleshooting guide and the MSIX community forums are good next stops.
