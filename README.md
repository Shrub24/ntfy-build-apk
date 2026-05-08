# ntfy-build-apk

CI/CD pipeline that auto-builds a custom [ntfy-android](https://github.com/binwiederhier/ntfy-android) APK with Firebase FCM support, signed with your own key, and published to GitHub Releases.

Use with [Obtainium](https://github.com/ImranR98/Obtainium) by pointing it at this repo's releases.

## How it works

- Runs daily at 2 AM UTC (and on manual trigger via `workflow_dispatch`)
- Fetches the latest release tag from upstream `binwiederhier/ntfy-android`
- Skips if a release for that tag already exists in this repo
- Checks out the upstream source, injects your `google-services.json` and custom `app_base_url`, then builds `assemblePlayRelease`
- Signs the APK with your keystore and publishes a GitHub Release

## Required Secrets

Set these in **Settings > Secrets and variables > Actions**:

| Secret | Description |
|---|---|
| `GOOGLE_SERVICES_JSON` | Contents of your Firebase `google-services.json` file |
| `SIGNING_KEY` | Base64-encoded keystore file (`base64 -w0 release.keystore`) |
| `KEYSTORE_PASSWORD` | Keystore / key password (same for both) |
| `KEY_ALIAS` | Key alias (`ntfy-key`) |

## Required Variables

| Variable | Description |
|---|---|
| `APP_BASE_URL` | Your self-hosted ntfy server URL (e.g. `https://ntfy.example.com`) |

## Generating a signing key

```bash
keytool -genkey -v \
  -keystore release.keystore \
  -alias ntfy-key \
  -keyalg EC \
  -groupname secp256r1 \
  -validity 10000 \
  -dname "CN=ntfy"
# You will be prompted interactively for the keystore password (used for both store and key)
```

Then encode it for the secret:
```bash
base64 -w0 release.keystore
```

## Manual trigger

Go to **Actions > Auto-Build Upstream ntfy > Run workflow**.
