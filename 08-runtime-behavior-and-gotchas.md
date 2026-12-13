# 08 — Runtime Behavior and Gotchas

How a packaged app behaves differently from a traditionally installed one. Read this before you ship.

## 1. The install directory is read-only

Files from the package are installed under a protected location (`C:\Program Files\WindowsApps\<package>\...`). Your app cannot modify or add files there.

- Do not write logs, caches, databases or config next to the exe.
- Do not assume `current_exe()`/`argv[0]` paths are user-writable or stable across versions. The folder name includes the package version and changes on update.
- Do not hard-code the install path anywhere (config, shortcuts, other tools).
- Do not rely on the exe's directory to find your data files; use paths relative to it only for **read-only** resources.

## 2. File system virtualization

Packaged desktop apps get **write virtualization for `%LOCALAPPDATA%` and `%APPDATA%`** (documented by Microsoft):

- New files and folders your app creates under the user's AppData are written to a **private, per-user, per-app location**, and merged at runtime so your app sees them in the normal place.
- Files in the virtualized location are **visible only to your app**. Other programs (including other tools, scripts, or an unpackaged version of your app) do not see them.
- On **uninstall, virtualized AppData content is removed**.
- Writes **outside AppData** (for example `Documents`, `%USERPROFILE%`, other drives) are *not* virtualized. The app can write wherever the user has permission.
- Reads of real files that already exist in the real AppData location fall through to the real file until the app modifies them (details in Microsoft's docs).

### Why this matters for CLIs and tools

- A CLI that **shares config or cache** with other tools, an IDE, or a different install method will not see the same files.
- A tool that **stores user data** in AppData will lose it on uninstall.
- Scripts that **inspect AppData** to find your tool's config will not see the virtualized files.

### Options

1. **Accept it.** Fine when only your app uses the data and losing it on uninstall is acceptable.
2. **Store user data outside AppData** (for example a well-defined folder under the user profile or Documents), chosen deliberately.
3. **Opt out of virtualization** with the restricted capability and manifest properties:

```xml
<!-- namespaces: desktop6 and rescap must be declared -->
<Properties>
  <desktop6:FileSystemWriteVirtualization>disabled</desktop6:FileSystemWriteVirtualization>
</Properties>
<Capabilities>
  <rescap:Capability Name="unvirtualizedResources" />
</Capabilities>
```

- Disabling means data **persists after uninstall** and is visible to other programs.
- On **Windows 11 and later**, you can instead exclude **specific AppData folders** from virtualization rather than disabling it entirely.
- Registry writes have a similar virtualization story (`RegistryWriteVirtualization`).
- `unvirtualizedResources` is a restricted capability; Store submissions need justification.

**Recommendation:** decide this on day one and document it. Changing it later changes where users' data lives.

## 3. Execution aliases

- The alias is created per user when the package is registered for that user.
- Aliases live in `%LOCALAPPDATA%\Microsoft\WindowsApps\`, which is normally on PATH. **Open a new terminal** after installing.
- Only one package can own a given alias name at a time. Pick a distinctive name.
- Declare `Subsystem="console"` for CLIs so output and input work properly.
- Launching a console exe via Start menu activation (instead of the alias) opens a window that closes immediately when the program ends, swallowing output. Keep `AppListEntry="none"` so users do not do this by accident.
- When the package is removed, the alias is removed.

## 4. Updates

- Updates replace the package folder as a unit, and the install path changes with the version.
- A **running process** from the old version can delay or conflict with an update. Behavior with long-running CLIs or services is **unverified**; test it.
- `OnLaunch` update checks are designed around launching through the shell. Behavior via an alias is **unverified**. Prefer `AutomaticBackgroundTask` (every 8 hours, no UI).
- Each update must carry a **higher version**.
- Changing the **Publisher** (for example via a new certificate subject) creates a **different identity**, not an update.

## 5. PATH and other tools

- Tools that need your executable's real path (for example IDE integrations) should call the alias name instead of a hard-coded path.
- Administrator contexts: aliases are per-user. A service or another user account will not see them unless the package is registered for that user.

## 6. Admin and all-users installs

- MSIX registers a package **per user** by default. Installing for all users ("provisioning") is possible for administrators (DISM / `Add-AppxProvisionedPackage`), but that is outside the scope of this page. Check Microsoft's docs if you need it.
- Standard users can usually install per-user packages without elevation, provided the certificate is trusted on the machine.

## 7. Services and background processes

- Packaged apps can declare services and startup tasks in the manifest in specific ways. This is more involved than a plain exe. If your app needs to run as a Windows service, research the supported manifest extensions before choosing MSIX.

## 8. Things that still work as usual

- Normal Win32 APIs, networking, reading user files, environment variables.
- Child processes and spawning other executables from within the package folder (they inherit package context).
- Command-line arguments, exit codes, stdin/stdout/stderr through the alias.

## 9. Testing checklist

- [ ] Install, run from a **new** terminal, confirm the alias works
- [ ] Config and cache files: where do they go? Do other tools need them?
- [ ] Uninstall: what disappears?
- [ ] Update: install v1, run, publish v2, confirm update and that data survives
- [ ] Update while the app is running
- [ ] Standard (non-admin) user install
- [ ] Clean VM with only your certificate trusted
