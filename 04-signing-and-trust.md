# 04 — Signing and Trust

MSIX packages **must be signed**, and the installing machine must **trust the signing certificate**. This is usually the biggest practical hurdle outside the Microsoft Store.

## The three requirements

1. The package is signed with a code-signing certificate.
2. The certificate subject exactly matches `Identity/Publisher` in the manifest.
3. The machine trusts the certificate (directly, or through a trusted root/CA).

## Options

| Scenario | Certificate source | Trust setup |
|----------|--------------------|-------------|
| **Local dev / testing** | Self-signed (`winapp cert generate` or PowerShell) | Import the certificate into **Trusted People** on the test machine |
| **Internal / enterprise** | Internal CA or self-signed, distributed by policy | Deploy the cert to Trusted People or Trusted Root via Group Policy or Intune |
| **Public, outside the Store** | Certificate from a publicly trusted CA, or a Microsoft cloud signing service (check its current name and eligibility) | Trusted automatically if it chains to a trusted root |
| **Microsoft Store** | Store re-signs your package at publication | None for users |

## Self-signed certificate for testing

`winapp cert generate` creates one and can install it locally. The manual PowerShell equivalent (standard practice, untested here):

```powershell
$cert = New-SelfSignedCertificate `
  -Type Custom `
  -Subject "CN=Contoso, O=Contoso, C=US" `
  -KeyUsage DigitalSignature `
  -FriendlyName "MyTool test signing" `
  -CertStoreLocation "Cert:\CurrentUser\My" `
  -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}")

# Export for signing
$pwd = ConvertTo-SecureString "<choose-a-password>" -AsPlainText -Force
Export-PfxCertificate -Cert $cert -FilePath .\test-cert.pfx -Password $pwd

# Export the public certificate for installing on test machines
Export-Certificate -Cert $cert -FilePath .\test-cert.cer
```

On each test machine (administrator PowerShell):

```powershell
Import-Certificate -FilePath .\test-cert.cer -CertStoreLocation Cert:\LocalMachine\TrustedPeople
```

> **Never ship a self-signed test certificate to customers.** Asking users to trust it weakens their security.

## Subject must match Publisher

If the certificate subject is `CN=Contoso, O=Contoso, C=US`, the manifest must say exactly:

```xml
<Identity Name="Contoso.MyTool" Publisher="CN=Contoso, O=Contoso, C=US" ... />
```

Copy the subject from the certificate rather than retyping it. Mismatch is one of the most common signing failures.

## Signing in CI

- Store the `.pfx` and its password as encrypted CI secrets, or use a signing service that never exposes the private key.
- Never commit certificates or passwords.
- Use a **timestamp server** so signatures stay valid after the certificate expires.
- Rotate certificates before expiry. A new certificate with a *different subject* means a different `Publisher`, which means a **different package identity** and breaks the update chain. Plan certificate renewals so the subject stays the same.

## Verifying a signature

```powershell
Get-AuthenticodeSignature .\MyTool_1.0.0.0_x64.msix
signtool verify /pa /v .\MyTool_1.0.0.0_x64.msix
```

## Cloud signing and SmartScreen

- Microsoft's cloud code-signing service is called **Artifact Signing** (formerly Trusted Signing); a GitHub Action (`Azure/artifact-signing-action`) exists for Windows runners. Check current eligibility, regions and pricing. The earlier name is from memory.
- Microsoft's distribution notes say EV certificates no longer give instant SmartScreen bypass; SmartScreen reputation is now hash-based and builds over time for OV and EV alike. Expect new releases to take time to build reputation.
- See [13](13-github-releases.md) for signing inside GitHub Actions.

## Store distribution

If you publish through the Microsoft Store, the Store signs the package. You can skip distributing your own certificate. Store submission has its own requirements (identity reservation, certification, justification for restricted capabilities such as `runFullTrust`).

## Related

- Hosting requirements: [05](05-hosting-and-distribution.md)
- Errors: [09](09-troubleshooting.md)
