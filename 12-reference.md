# 12 — Reference

## Glossary

| Term | Meaning |
|------|---------|
| **MSIX** | Windows app package format (`.msix`); a signed zip containing a manifest and files |
| **MSIX bundle** | `.msixbundle`; groups several packages (for example per-architecture) |
| **`AppxManifest.xml`** | Package manifest: identity, entry points, capabilities, extensions |
| **Package identity** | `Name` + `Publisher` + `Version` (+ architecture) that uniquely identify a package |
| **Package Family Name** | Identity derived from `Name` and `Publisher`; appears in alias folder paths |
| **`.appinstaller`** | XML file pointing to the current package and defining update behavior |
| **App Installer** | Windows component that opens `.msix`/`.appinstaller` files and performs installs and updates |
| **Execution alias** | Manifest extension that puts a command name on the user's PATH |
| **Full trust** | Desktop app running as a normal process (not in an app container); requires `runFullTrust` |
| **Restricted capability** | Capability needing justification in the Store (`runFullTrust`, `unvirtualizedResources`) |
| **Virtualization** | Redirecting some file/registry writes (AppData, HKCU) to private per-app storage |
| **Sideloading** | Installing a package from outside the Store |
| **`makeappx` / `signtool`** | Windows SDK tools for packing and signing |
| **`winapp`** | Microsoft's Windows App Development CLI (public preview) |
| **Trusted People** | Certificate store where self-signed package certificates are trusted for sideloading |

## Verification status

What was checked against Microsoft documentation (via web search, December 2026) and what was not.

| Claim | Status |
|-------|--------|
| `winapp` CLI exists, is in public preview, has Rust and CLI packaging guides, `manifest generate` / `pack` / `cert generate` commands | Verified |
| Execution alias syntax (`uap5:AppExecutionAlias`, `uap5:ExecutionAlias`), console `Subsystem` attribute, min Windows 10 1709 | Verified |
| `.appinstaller` `MainPackage`/`MainBundle` values must match the manifest; only one of the two | Verified |
| Update settings: `OnLaunch`, `AutomaticBackgroundTask` (8 hours, no UI), `HoursBetweenUpdateChecks`; version minimums | Verified |
| 2017/2 schema lacks `ShowPrompt`, `UpdateBlocksActivation`, `HoursBetweenUpdateChecks`; VS generates 2017/2 by default | Verified |
| MIME types, Content-Length and byte-range requirements | Verified |
| `ms-appinstaller:` disabled by default since December 2023 | Verified |
| UNC/share support from Windows 10 1803; `file` scheme allowed | Verified |
| AppData write virtualization, removal on uninstall, `unvirtualizedResources`, `FileSystemWriteVirtualization`, Windows 11 folder exclusions | Verified |
| MSIX Packaging Tool converts installers via capture; has CLI and package editor | Verified |
| `winget upgrade --all` is user-invoked; Komac-based GitHub Actions automate manifest updates | Verified |
| The Store re-signs packages | Stated in Microsoft's `winapp` guide |
| `makeappx` / `signtool` flags, PowerShell certificate commands, MSIX zip contents | Standard practice from general knowledge; **not re-verified** here |
| Exact `makeappx bundle` versioning switches (for example `/bv`) | **Unverified**: run `makeappx bundle /?` |
| `OnLaunch` update behavior when started via an execution alias | **Unverified**: test |
| Whether updates are delayed or block while the app is running | **Unverified**: test (one forum report suggests force-closing) |
| UNC path syntax vs `file:` URI in `.appinstaller` `Uri` | **Unverified**: test |
| Background update task behavior with network shares and mapped drives | **Unverified**: test |
| Whether GitHub Releases (redirecting asset URLs) works as a feed host | **Unverified**: test |
| Whether `winapp` generates `.appinstaller` files | **Not found** in the docs reviewed |
| Visual Studio packaging project with a non-.NET exe | **Unverified** |
| Microsoft's cloud signing service is "Artifact Signing" with a GitHub Action (Windows runners only) | Verified (name and action); eligibility and pricing **unverified** |
| `releases/latest/download/<asset>` link form for release assets | Verified (GitHub docs) |
| GitHub Pages/Static Web Apps may need explicit MIME configuration for MSIX types | Verified (Microsoft troubleshooting guide) |
| `Content-Length` required on GET and HEAD | Verified (Microsoft troubleshooting guide) |
| `microsoft/setup-winapp` GitHub Action exists | Seen in a skill listing; **confirm** in its repo |
| Whether App Installer follows GitHub Releases redirects and accepts its headers | **Unverified**: run the test in [13](13-github-releases.md) |
| GitHub Pages serves `.msix` / `.appinstaller` with the right `Content-Type` | **Unverified**: `curl -I` test |
| "Latest release" excludes drafts and prereleases; drafts are not public | Standard GitHub behavior; not re-verified here |
| Windows ARM64 hosted runners exist | Seen in runner-images listing; confirm availability for your plan |
| Changing the `.appinstaller` URI between versions redirects to the old URI | From a 2019 MSDN Magazine article; **not re-verified** |
| EV certificates no longer bypass SmartScreen | Microsoft distribution notes |
| Language-specific build flags (Section 11) | General knowledge; verify with your toolchain |

## Open questions to answer with a test

1. Does the background update task reach your share or host as a normal user?
2. What happens when an update arrives while a long-running CLI process is open?
3. Does `OnLaunch` fire when the app starts from a terminal via the alias?
4. Where do your app's config and cache files end up, and do other tools need to see them?
5. Does your hosting provider send the right headers (and handle range requests)?
6. How will you renew the certificate without changing the subject?

## Links

Microsoft documentation:

- MSIX overview: https://learn.microsoft.com/windows/msix/overview
- MSIX Packaging Tool: https://learn.microsoft.com/windows/msix/mpt-overview
- App Installer file overview: https://learn.microsoft.com/windows/msix/app-installer/app-installer-file-overview
- Create an App Installer file manually: https://learn.microsoft.com/windows/msix/app-installer/how-to-create-appinstaller-file
- App Installer update settings: https://learn.microsoft.com/windows/msix/app-installer/update-settings
- App Installer schema reference: https://learn.microsoft.com/uwp/schemas/appinstallerschema/schema-root
- Installing apps from a web page / MIME types: https://learn.microsoft.com/windows/uwp/packaging/installing-uwp-apps-web
- Troubleshooting App Installer issues: https://learn.microsoft.com/windows/msix/app-installer/troubleshoot-appinstaller-issues
- MSIX troubleshooting guide: https://learn.microsoft.com/windows/msix/msix-troubleshooting-guide
- Distribution feature status (`ms-appinstaller`, schema notes): https://learn.microsoft.com/windows/apps/package-and-deploy/distribution-feature-status
- Flexible virtualization: https://learn.microsoft.com/windows/msix/desktop/flexible-virtualization
- `uap5:AppExecutionAlias`: https://learn.microsoft.com/uwp/schemas/appxpackage/uapmanifestschema/element-uap5-appexecutionalias
- Activation via command line (execution aliases): https://devblogs.microsoft.com/insidemsix/activation-via-command-line/
- `winapp` CLI: https://learn.microsoft.com/windows/apps/dev-tools/winapp-cli/
- `winapp` CLI packaging guide: https://learn.microsoft.com/windows/apps/dev-tools/winapp-cli/guides/packaging-cli
- `winapp` CLI repository: https://github.com/microsoft/winappcli
- winget upgrade: https://learn.microsoft.com/windows/package-manager/winget/upgrade

GitHub and CI:

- Linking to releases (`latest/download`): https://docs.github.com/en/repositories/releasing-projects-on-github/linking-to-releases
- Microsoft sample CI/CD for desktop apps with GitHub Actions: https://github.com/microsoft/github-actions-for-desktop-apps
- Artifact Signing GitHub Action: https://github.com/Azure/artifact-signing-action
- Auto-update and repair settings (newer builds): https://learn.microsoft.com/windows/msix/app-installer/auto-update-and-repair--overview

Other:

- cargo-dist installers and updater docs: https://axodotdev.github.io/cargo-dist/book/installers/updater.html
- Komac-based winget updater action: https://github.com/marketplace/actions/winget-updater

## Maintaining this wiki

- Re-check the `winapp` pages when its version changes; it is a preview.
- When you answer an "unverified" item with a test, update the table above and the relevant page.
- Add your organization's specifics (certificate subject, feed URL, share path, alias name) to [06](06-folder-structure.md) or a new "Our setup" page.
