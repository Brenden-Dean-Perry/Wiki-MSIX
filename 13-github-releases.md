# 13 — GitHub Releases and Automated MSIX Deployment

How to use **GitHub Actions** and **GitHub Releases** as the build, signing, storage and (possibly) hosting layer for an MSIX + `.appinstaller` pipeline. The goal: **push a tag → users receive the update.**

> **Read this first.** Using GitHub Releases as the *feed host* is attractive but has an open question: whether App Installer successfully follows GitHub's download redirects and accepts GitHub's response headers. Microsoft's docs require specific headers and warn that redirecting or vanity URLs have caused errors (see [05](05-hosting-and-distribution.md)). **Run the test in "Prove it first" before you commit to this design.**

## What GitHub gives you

| Piece | Role in the pipeline |
|-------|----------------------|
| **GitHub Actions** (Windows runners) | Builds binaries, runs `makeappx`/`winapp`, signs, publishes |
| **Secrets / environments** | Hold the signing certificate (or cloud-signing credentials) |
| **Releases** | Versioned storage for `.msixbundle`, `.appinstaller`, checksums, public certificate |
| **Stable "latest" URL** | `https://github.com/OWNER/REPO/releases/latest/download/<asset-name>` always resolves to that asset in the newest release |
| **GitHub Pages** (optional) | Static hosting for the `.appinstaller` feed if Releases doesn't work as a host |

GitHub documents the `releases/latest/download/<asset>` link form for assets uploaded to a release. "Latest" means the most recent published, non-draft, non-prerelease release (standard GitHub behavior).

## Three topologies

### A. Releases as storage only; feed hosted elsewhere (safest)

```
tag push → Actions builds/signs → upload to GitHub Release (archive)
                                → copy MSIX + .appinstaller to web host / share
```

- App Installer only ever talks to a host you control with correct MIME types and headers.
- GitHub Releases still gives you history, notes, checksums and a download page for humans.
- Cost: a second place to deploy to.

### B. GitHub Pages hosts the feed; Releases stores the archive

- Pages serves the `.appinstaller` (and MSIX if you choose) at a stable `https://OWNER.github.io/REPO/...` URL.
- Microsoft's own sample repo for desktop-app CI/CD publishes through GitHub Pages (`microsoft.github.io/...` as its distribution URL).
- **Caveat:** Microsoft's troubleshooting guide says MIME types for these extensions may need explicit configuration or a custom hosting solution on GitHub Pages. GitHub's docs say Pages derives MIME types from the `mime-db` project (an older doc page; current behavior **unverified**). Check headers with `curl -I` before relying on it.
- Pages has its own size and bandwidth limits; check the current terms before hosting large packages.

### C. Everything on Releases (simplest, riskiest)

```
.appinstaller top-level Uri:
  https://github.com/OWNER/REPO/releases/latest/download/myapp.appinstaller

MainBundle Uri (inside each release's appinstaller):
  https://github.com/OWNER/REPO/releases/download/v1.2.3/MyApp_1.2.3.45.msixbundle
```

- No separate hosting at all. Publishing a release **is** the deployment.
- The top-level `Uri` never changes. This matters: A 2019 MSDN Magazine article notes that when the `.appinstaller` URI differs between an installed version and a new file, deployment redirects to the *old* URI (not re-verified). A `latest/download/...` URL is stable by design.
- **Unverified risks:**
  - GitHub download URLs respond with a redirect to a different host. App Installer's handling of redirects is not documented here.
  - Response `Content-Type` is likely generic (for example `application/octet-stream`), not the MSIX types Microsoft lists. Some users report that serving `.appinstaller` as `application/octet-stream` worked for them; that is anecdotal.
  - Microsoft requires a valid `Content-Length` on both GET and HEAD responses, and HTTP/1.1 range support.
  - **Private repositories** require authentication to download assets. Plan on a public repository, or use topology A or a share.

## Prove it first (30-minute test)

1. Create a **public test repo** and a release with a tiny signed test MSIX and an `.appinstaller` whose `Uri` values are GitHub URLs.
2. Inspect what the URLs really do:

```powershell
curl.exe -sIL https://github.com/OWNER/REPO/releases/latest/download/myapp.appinstaller
curl.exe -sIL https://github.com/OWNER/REPO/releases/download/v0.0.1/Test_0.0.1.0.msixbundle
```

   Look at every hop: redirect status, `Content-Type`, `Content-Length`, `Accept-Ranges`.
3. On a clean VM that trusts your test certificate:

```powershell
# Download the appinstaller, then install from it
Invoke-WebRequest https://github.com/OWNER/REPO/releases/latest/download/myapp.appinstaller -OutFile myapp.appinstaller
Add-AppxPackage -AppInstaller .\myapp.appinstaller
```

4. Publish `v0.0.2` (higher version) and wait for the background check (every 8 hours with `AutomaticBackgroundTask`). Confirm the update arrives.
5. Also test installing **directly from the URL**, and from a user account without admin rights.

**Pass → topology C is viable. Fail at install or update → use B or A.** Record the result in [12](12-reference.md).

## Pipeline design

```
git tag v1.2.3 && git push --tags
        │
        ▼
  ┌─────────────┐   ┌──────────────────────────┐   ┌─────────────────────────┐
  │ build job   │──▶│ package job (environment │──▶│ release job             │
  │ per arch    │   │ "release": signing keys) │   │ draft → smoke test →    │
  │ x64, arm64  │   │ pack, bundle, sign,      │   │ publish                 │
  └─────────────┘   │ render .appinstaller     │   └─────────────────────────┘
                    └──────────────────────────┘
```

### Why create a **draft** first

- Drafts are not public, and are not "latest". Users and the update feed do not see them.
- Upload all assets, verify them, then **publish**. Publishing is the switch that makes the new version live for every client.
- If a smoke test fails, delete the draft. Nothing reached users.

### Version mapping

| Source | Value |
|--------|-------|
| Git tag | `v1.2.3` |
| MSIX / `.appinstaller` version | `1.2.3.<run_number>` (always increasing) |
| Release asset names | `MyApp_1.2.3.45.msixbundle`, `myapp.appinstaller` |

Use simple filenames (letters, digits, `.`, `_`, `-`). GitHub may rewrite unusual characters in asset names, which would break the URLs in your feed.

## Example workflow (untested starting point)

```yaml
name: release

on:
  push:
    tags: ['v[0-9]+.[0-9]+.[0-9]+']

permissions:
  contents: read

jobs:
  build:
    strategy:
      matrix:
        arch: [x64, arm64]
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4   # consider pinning to a commit SHA

      # --- language-specific build goes here, producing build/${{ matrix.arch }}/myapp.exe ---

      - uses: actions/upload-artifact@v4
        with:
          name: bin-${{ matrix.arch }}
          path: build/${{ matrix.arch }}/

  package:
    needs: build
    runs-on: windows-latest
    environment: release            # holds signing secrets; require reviewers here
    permissions:
      contents: write               # create releases
    env:
      GH_TOKEN: ${{ github.token }}
    steps:
      - uses: actions/checkout@v4

      - uses: actions/download-artifact@v4
        with:
          path: build

      - name: Compute version
        shell: pwsh
        run: |
          $semver = $env:GITHUB_REF_NAME.TrimStart('v')
          "VERSION=$semver.$env:GITHUB_RUN_NUMBER" | Out-File $env:GITHUB_ENV -Append -Encoding utf8

      - name: Decode signing certificate
        shell: pwsh
        run: |
          [IO.File]::WriteAllBytes("$env:RUNNER_TEMP/cert.pfx",
            [Convert]::FromBase64String($env:PFX_BASE64))
        env:
          PFX_BASE64: ${{ secrets.SIGNING_PFX_BASE64 }}

      - name: Pack and sign per architecture
        shell: pwsh
        run: |
          foreach ($arch in 'x64','arm64') {
            ./scripts/build-package.ps1 -Version $env:VERSION -Arch $arch `
              -BinaryPath "build/bin-$arch/myapp.exe" `
              -PfxPath "$env:RUNNER_TEMP/cert.pfx" -PfxPassword $env:PFX_PASSWORD
          }
        env:
          PFX_PASSWORD: ${{ secrets.SIGNING_PFX_PASSWORD }}

      - name: Bundle, sign, render feed
        shell: pwsh
        run: |
          # bundle + sign as in 07; then render the appinstaller with GitHub URLs:
          $repo = $env:GITHUB_REPOSITORY
          $tag  = $env:GITHUB_REF_NAME
          (Get-Content packaging/msix/appinstaller.template.xml -Raw) `
            -replace '{{VERSION}}',     $env:VERSION `
            -replace '{{FEED_URI}}',    "https://github.com/$repo/releases/latest/download/myapp.appinstaller" `
            -replace '{{PACKAGE_URI}}', "https://github.com/$repo/releases/download/$tag/MyApp_$env:VERSION.msixbundle" |
            Set-Content dist/out/myapp.appinstaller -Encoding utf8
          Get-FileHash dist/out/*.msixbundle, dist/out/myapp.appinstaller -Algorithm SHA256 |
            ForEach-Object { "$($_.Hash.ToLower())  $(Split-Path $_.Path -Leaf)" } |
            Set-Content dist/out/SHA256SUMS.txt

      - name: Create draft release
        shell: pwsh
        run: |
          gh release create $env:GITHUB_REF_NAME --draft --generate-notes `
            "dist/out/MyApp_$env:VERSION.msixbundle" `
            "dist/out/myapp.appinstaller" `
            "dist/out/SHA256SUMS.txt"

      # Optional: install the draft's bundle on this runner (after trusting the cert)
      # and run `mytool --version` as a smoke test.

      - name: Publish release
        shell: pwsh
        run: gh release edit $env:GITHUB_REF_NAME --draft=false

      - name: Remove certificate
        if: always()
        shell: pwsh
        run: Remove-Item "$env:RUNNER_TEMP/cert.pfx" -ErrorAction SilentlyContinue
```

Things to adapt:

- Replace the build step with your language's build (see [11](11-language-notes.md)).
- Reuse `build-package.ps1` from [07](07-ci-and-release-automation.md).
- If you adopt topology A or B, replace "Create draft release" with an upload to your host, **uploading the `.appinstaller` last**.
- Windows ARM64 runners exist but are a separate runner image. Cross-compiling from an x64 runner is usually enough for the packaging steps.

## Signing in Actions

| Approach | Notes |
|----------|-------|
| **PFX in an environment secret** | Simple. The key is exposed to the job. Restrict who can run it. |
| **Azure Artifact Signing** (Microsoft's cloud signing service) | A GitHub Action exists (`Azure/artifact-signing-action`). Windows runners only; Windows ARM runners were not supported. Check eligibility and pricing. Keeps the private key out of your repo and runner. |
| **Store-signed** | If you publish to the Store, the Store signs. No certificate in CI. |

Hardening:

- Put signing secrets in a **GitHub environment** with **required reviewers**, so a release needs an approval click.
- Run release jobs only on **tags**, never on pull requests from forks.
- **Protect tags** so only maintainers can create `v*` tags.
- **Pin third-party actions** to a full commit SHA.
- Keep `permissions:` minimal; grant `contents: write` only to the job that publishes.
- Never print secrets; delete the decoded `.pfx` after use.
- Do not reuse or move tags, and avoid overwriting release assets (`--clobber`). A changed file under the same version breaks the "one version = one content" assumption and caches.

## Using `winapp` in Actions

Microsoft provides a `microsoft/setup-winapp` GitHub Action that installs the `winapp` CLI on hosted runners. Its packaging command accepts multiple input folders (one per architecture) and a certificate, according to the skill documentation I found. Command spelling differs across docs (`pack` and `package` both appear), so run `winapp --help` and pin the version, since the tool is in public preview.

## Combining with other channels

The same release can drive more than one channel:

| Channel | How it hooks in |
|---------|-----------------|
| **winget** | A Komac-based GitHub Action can submit a manifest update on each release (verified to exist). A winget manifest for an MSIX package has its own requirements (for example a signature hash); check winget's manifest docs. |
| **Direct downloads** | The release page itself, plus `SHA256SUMS.txt` |
| **Self-updater** | If your binary also self-updates from GitHub Releases, choose one mechanism per install method; don't run both on the same install. |
| **Microsoft Store** | Use a separate submission job; the Store signs the package. |

## Users: first install

Publish a short install page (README or Pages) with:

1. A link to the `.appinstaller` (`.../releases/latest/download/myapp.appinstaller`), **not** an `ms-appinstaller:` link (disabled by default).
2. Instructions to install your **public certificate** if the package is not signed by a publicly trusted CA (this should be a managed-fleet step via policy, not something you ask individual users to do).
3. A note that updates happen automatically.

## Rollback and recovery

| Situation | Action |
|-----------|--------|
| Bad release found before publishing | Delete the draft |
| Bad release already published | Publish a **new higher-version** release with the fix, or mark the bad release as a prerelease / delete it so `latest` points to the previous one. Installed machines that already updated stay on the bad version until a higher one arrives. |
| Certificate expired or revoked | Sign a new release with a certificate that has the **same subject**; otherwise the identity changes (see [04](04-signing-and-trust.md)) |
| GitHub outage | Installs and updates wait; installed apps keep working |

## Checklist

- [ ] Public repo (or an alternative host if private)
- [ ] Tag protection + environment with required reviewers
- [ ] `curl -sIL` test done on feed and package URLs; results recorded
- [ ] Install-from-URL and background-update tests passed on a clean VM
- [ ] Release is created as **draft**, verified, then published
- [ ] `.appinstaller` top-level `Uri` is stable and never changes
- [ ] Versions strictly increase; tags never reused
- [ ] Asset names are simple; checksums published
- [ ] Certificate subject unchanged across renewals
