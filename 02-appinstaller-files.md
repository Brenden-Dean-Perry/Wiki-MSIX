# 02 — The `.appinstaller` File

## What it is

An `.appinstaller` file is an XML document that:

1. Tells Windows **where the current MSIX (or bundle) is**.
2. Declares **how and when to check for updates**.
3. Optionally lists dependencies, optional packages and related packages.

When a user installs *through* the `.appinstaller`, the installed app is associated with that file. To ship an update you publish a new package and edit the `.appinstaller` to point at it. Windows then updates installed copies according to the update settings.

## What it is not

- **Not the package.** It contains no application files.
- **Not a server.** It is a static file. No update server logic is needed.
- **Not optional for auto-update outside the Store.** Installing a bare `.msix` by double-click gives no update association.
- **Not a trust mechanism.** The MSIX signature is what Windows verifies.

## Minimal example (untested, adapted from Microsoft docs)

```xml
<?xml version="1.0" encoding="utf-8"?>
<AppInstaller
    xmlns="http://schemas.microsoft.com/appx/appinstaller/2021"
    Version="1.0.0.0"
    Uri="https://downloads.example.com/mytool/mytool.appinstaller">

  <MainPackage
      Name="Contoso.MyTool"
      Publisher="CN=Contoso, O=Contoso, C=US"
      Version="1.2.0.0"
      ProcessorArchitecture="x64"
      Uri="https://downloads.example.com/mytool/releases/1.2.0.0/MyTool_1.2.0.0_x64.msix" />

  <UpdateSettings>
    <OnLaunch HoursBetweenUpdateChecks="12" />
    <AutomaticBackgroundTask />
  </UpdateSettings>
</AppInstaller>
```

### Key rules

- **Top-level `Uri`** is the location of the `.appinstaller` file itself. **Top-level `Version`** is the version of the `.appinstaller` file. The major part cannot be `0`.
- **`MainPackage` values must match the manifest** inside the package: `Name`, `Publisher`, `Version`, `ProcessorArchitecture` (and `ResourceId` if used). A mismatch breaks install and update.
- **`ProcessorArchitecture` is mandatory** for non-bundle packages.
- Use **either** `MainPackage` **or** `MainBundle`, not both.
- Use `MainBundle` for multi-architecture releases (one `.msixbundle`).
- The file must be **UTF-8 with no non-ASCII characters** and no escape characters.
- Hosted URLs must **exactly match** the real locations, including path and filename.
- `Uri` values can be 1–2084 characters.

## Schema versions

| Namespace | Notes |
|-----------|-------|
| `.../appinstaller/2017` | Original (Windows 10 1709). |
| `.../appinstaller/2017/2` | What Visual Studio generates by default. Lacks `ShowPrompt`, `UpdateBlocksActivation`, `HoursBetweenUpdateChecks`. |
| `.../appinstaller/2021` | Recommended. Supports the full set of update settings. Using newer schemas can prevent older Windows 10 builds from parsing the file, so match your minimum supported OS. |

## Update settings

| Element | Behavior | Min Windows 10 |
|---------|----------|----------------|
| `OnLaunch` | Checks for updates when the app is launched through the shell. Can show UI. | 1709 |
| `OnLaunch HoursBetweenUpdateChecks="N"` | Limits how often the launch check runs. | 1803 |
| `OnLaunch ShowPrompt="true"` | Show UI when an update is found at launch. | 2021 schema |
| `OnLaunch UpdateBlocksActivation="true"` | Update must finish before the app starts. | 2021 schema |
| `AutomaticBackgroundTask` | Checks in the background every 8 hours, regardless of whether the app is launched. Cannot show UI. | 1803 |
| `ForceUpdateFromAnyVersion` | Allows updating (or downgrading) from any version. | 2021 schema |

### Choosing settings for a command-line tool

- `OnLaunch` was designed around apps launched from the shell. How it behaves when the app is started through an **execution alias** from a terminal is **unverified**. Do not rely on it.
- `AutomaticBackgroundTask` does not depend on launch, so it is the safer choice for CLIs and services.
- Updates cannot replace a running app. One forum report says an update force-closed a running app; that is **unverified**, so test with long-running processes.

## Bundles and multiple architectures

```xml
<MainBundle
    Name="Contoso.MyTool"
    Publisher="CN=Contoso, O=Contoso, C=US"
    Version="1.2.0.0"
    Uri="https://downloads.example.com/mytool/releases/1.2.0.0/MyTool_1.2.0.0.msixbundle" />
```

Create the bundle with `makeappx bundle` (see [03](03-creating-a-package.md)).

## Optional elements

- `Dependencies`: packages that must be present (for example runtime framework packages).
- `OptionalPackages`: extra packages the user may install.
- `RelatedPackages`: related but not installed automatically.
- `UpdateUris` and `RepairUris`: alternate locations for updates and repair.

These are rarely needed for a simple executable.

## How users get associated with the file

1. User opens the `.appinstaller` (double-click, browser download, or PowerShell).
2. **App Installer** (a Windows component) reads it and installs the main package.
3. Windows records the association and uses the update settings from then on.

If a user installs the bare `.msix` instead, there is no association and no auto-update.

## Release procedure in one sentence

Build and sign a new MSIX with a higher version → upload it → edit the `.appinstaller` `MainPackage` `Version` and `Uri` → publish both. See [07](07-ci-and-release-automation.md) for scripts.
