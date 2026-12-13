# 11 — Language-Specific Notes

The packaging steps in [03](03-creating-a-package.md) are the same for every language: produce an exe (plus any files it needs) per architecture, add a manifest, pack, sign.

What differs is **how you build a self-contained, relocatable executable**. Notes below are general guidance. Verify commands against your toolchain versions.

## Common principles

- **Self-contained is best.** Avoid depending on machine-wide runtimes you cannot guarantee.
- **Read-only install dir.** Write user data to AppData, Documents or another deliberate location.
- **Build per architecture.** x64 always; ARM64 if your users have ARM PCs.
- **Use the alias** (not a hard-coded path) when other tools call your executable.
- **Know what your runtime writes at startup** (temp extraction, caches, bytecode). Make sure it works from a read-only folder.

---

## Rust

- Build with the **MSVC targets**: `x86_64-pc-windows-msvc` and `aarch64-pc-windows-msvc`.
- Output is a single `.exe` in `target/<triple>/release/`.
- To avoid requiring the Visual C++ runtime on user machines, consider static CRT linking (`-C target-feature=+crt-static` or a `.cargo/config.toml` entry).
- `std::env::current_exe()` returns a path inside the versioned package folder. Do not store it.
- Microsoft's `winapp` documentation has a Rust guide, including adding an execution alias to console apps.
- Optional: use `cargo-dist` or similar for non-MSIX channels (zips, installers, updaters).

## Go

- Cross-compile: `GOOS=windows GOARCH=amd64` (or `arm64`) `go build`.
- With `CGO_ENABLED=0` you get a fully static binary with no runtime dependency.
- Embed assets with `embed` where possible instead of reading files beside the exe.
- Go binaries are larger than C ones; consider `-ldflags "-s -w"` to strip symbols.

## C# / .NET

- Visual Studio's **Windows Application Packaging Project** makes MSIX easy, but the same output can be produced from the command line.
- Use `dotnet publish -r win-x64 --self-contained` (and `win-arm64`) so the package carries its runtime. Single-file or trimmed publish is optional; test both.
- Framework-dependent apps require a runtime on the machine. MSIX does not install the .NET runtime for you.
- Native AOT yields a small, self-contained exe suited to CLIs.
- WinUI/WPF apps: follow Microsoft's app-specific guidance. This wiki covers plain executables.

## Python

- Python scripts need to be **frozen** into an executable first (PyInstaller, Nuitka, cx_Freeze or similar).
- Prefer **one-directory** builds (an exe plus support files) over **one-file** builds. One-file executables unpack themselves to a temp directory on every launch, which is slower and can trip security software.
- Package the whole output directory in the MSIX `stage` folder.
- Make sure bundled data files are read from the (read-only) package location and user data is written elsewhere.
- Test native extension modules (DLLs) on both architectures if you target ARM64; some wheels may not exist for `win-arm64`.

## C / C++

- Build with MSVC (or clang-cl) per architecture; CMake works well in CI.
- Link the CRT statically (`/MT`) or ship the VC++ runtime DLLs in the package folder. Microsoft's packaging docs also describe framework dependency packages for the runtime; evaluate what suits you.
- `winapp` documentation covers C++/CMake projects.

## Node.js / Electron

- Electron apps are a directory of files plus `app.asar`. Package the whole output directory.
- `winapp` offers an npm package and Electron-specific guidance (including adding package identity for debugging).
- Electron has its own auto-updaters (Squirrel, electron-updater, etc.). Choose **one** update mechanism. Do not combine an in-app updater with MSIX auto-updates.
- Plain Node CLIs: use `pkg`, `nexe`, Node SEA (single executable applications) or a bundled `node.exe` to create a self-contained binary.

## Java

- `jpackage --type app-image` produces a folder with a launcher exe and bundled runtime (`jlink`). Use that folder as the stage folder.
- Keep the app from writing next to the JRE or launcher.

## Dart / Flutter, Zig, Nim, Deno, Bun

- Anything that compiles to a Windows exe plus support files follows the same flow. Deno and Bun can compile standalone executables.

---

## Language-agnostic checklist

| Question | Why it matters |
|----------|----------------|
| Does the build produce a self-contained folder or exe? | Avoids missing-runtime errors on user machines |
| Does the app write beside its binary at runtime? | Will fail in the read-only install dir |
| Where does it store config, cache, logs? | AppData virtualization (see [08](08-runtime-behavior-and-gotchas.md)) |
| Does it re-launch itself or spawn helpers by path? | Package folder paths include the version and change on update |
| Does it have its own updater? | Avoid two update systems fighting each other |
| Which architectures do you need? | One package per architecture; use a bundle for several |
| Does it need elevation or services? | MSIX has constraints; read [08](08-runtime-behavior-and-gotchas.md) |
