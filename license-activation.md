# Jiaowu license activation

The Jiaowu application only displays its machine code and verifies activation codes. It never creates or signs a license. License codes use RSA-PSS with SHA-256; the signing private key belongs only to the offline tool or the separately hosted license API. Jiaowu receives only the public key.

## One-time key setup

Build and run the local tool:

```powershell
dotnet run --project tools/Jiaowu.LicenseTool -- keygen C:\license-keys\jiaowu-private.pem C:\license-keys\jiaowu-public.pem
```

Keep `jiaowu-private.pem` offline with restricted access. Copy `jiaowu-public.pem` to each Jiaowu server and configure:

```text
Licensing__PublicKeyPath=C:\jiaowu\secrets\jiaowu-public.pem
```

Restart Jiaowu after changing the public key. Never copy the private key to a Jiaowu application server or commit it to source control.

## Offline issuance

Open **System authorization** as a super administrator and copy the machine code. On the protected signing workstation, create a one-year code:

```powershell
dotnet run --project tools/Jiaowu.LicenseTool -- issue C:\license-keys\jiaowu-private.pem JW-ABCDEF-123456-789ABC-DEF012 annual
```

Use an integer number of years from 1 through 30 instead of `annual` for a custom term. Paste the resulting `J1.…` code into Jiaowu's activation page. Activation verifies its signature, expiry, and machine binding locally; no Internet connection is needed.

## Online license API

`src/Jiaowu.LicenseApi` is a separate ASP.NET Core service intended to sit behind HTTPS. Configure its private key and a long random API key in its secret store:

```text
Licensing__PrivateKeyPath=/run/secrets/jiaowu-private.pem
Licensing__ApiKey=<long-random-secret>
```

The service exposes `GET /health` and `POST /api/licenses/issue`. The issue endpoint requires `X-License-Api-Key` and accepts JSON such as:

```json
{"machineCode":"JW-ABCDEF-123456-789ABC-DEF012","years":1,"isAnnual":true,"maintenanceOrganization":"示例维护机构"}
```

It returns a signed activation code for the supplied machine. The optional maintenance organization is included in the signature and shown in Jiaowu's authorization status after activation. Configure Jiaowu's server with `Licensing__OnlineApiUrl` (HTTPS base URL) and `Licensing__OnlineApiKey`; super administrators can then issue and activate directly from **System authorization**. The API key stays on the server. The API service can use the same public/private key pair as offline issuance, while only the public key is installed on Jiaowu.

For Docker or virtualized installations, set `JIAOWU_LICENSE_MACHINE_ID` to a stable deployment identifier before taking the machine code. Keep that value unchanged for the life of the installation; changing it changes the machine code and invalidates its machine binding.
