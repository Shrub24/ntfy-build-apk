# ntfy-build-apk

CI/CD pipeline that auto-builds custom APKs for [ntfy-android](https://github.com/binwiederhier/ntfy-android) and [NagramX](https://github.com/risin42/NagramX) with Firebase/FCM support, signed with your own keys, and published to GitHub Releases.

Use with [Obtainium](https://github.com/ImranR98/Obtainium) by pointing it at this repo's releases.

## Workflows

### ntfy (`build-and-release.yml`)
Daily at 2 AM UTC + manual trigger. Fetches latest tag from `binwiederhier/ntfy-android`, injects your Firebase config + custom `app_base_url`, builds and signs the Play flavor APK.

### NagramX (`nagramx-build-and-release.yml`)
Daily at 3 AM UTC + manual trigger. Fetches latest tag from `risin42/NagramX`, injects your signing keystore, Telegram API credentials, and Firebase config, builds and publishes the release APK. Sends APK to Telegram and creates a GitHub Release.

---

## Shared secrets

| Secret | Description |
|---|---|
| `GOOGLE_SERVICES_JSON` | Firebase `google-services.json` (shared by both apps) |

## ntfy secrets

| Secret | Description |
|---|---|
| `SIGNING_KEY` | Base64-encoded keystore file (`base64 -w0 release.keystore`) |
| `KEYSTORE_PASSWORD` | Keystore / key password (same for both) |
| `KEY_ALIAS` | Key alias (`release-key`) |

## ntfy variables

| Variable | Description |
|---|---|
| `APP_BASE_URL` | Your self-hosted ntfy server URL (e.g. `https://ntfy.example.com`) |

## NagramX secrets

| Secret | Description |
|---|---|
| `SIGNING_KEY` | Base64-encoded keystore file (`base64 -w0 release.keystore`) |
| `LOCAL_PROPERTIES` | Base64-encoded `local.properties` containing `KEYSTORE_PASS`, `ALIAS_NAME`, `ALIAS_PASS`, `TELEGRAM_APP_ID`, `TELEGRAM_APP_HASH` |
| `HELPER_BOT_TOKEN` | Telegram bot token for notifications |
| `HELPER_BOT_TARGET` | Telegram target channel/group ID |
| `HELPER_BOT_CANARY_TARGET` | Telegram canary target channel/group ID |

### `local.properties` contents (base64-encode the whole file):

```
KEYSTORE_PASS=<your_keystore_password>
ALIAS_NAME=release-key
ALIAS_PASS=<your_alias_password>
TELEGRAM_APP_ID=<your_telegram_app_id>
TELEGRAM_APP_HASH=<your_telegram_app_hash>
```

## Generating a signing key

```bash
keytool -genkey -v \
  -keystore release.keystore \
  -alias release-key \
  -keyalg EC \
  -groupname secp256r1 \
  -validity 10000 \
  -dname "CN=release"
# You will be prompted interactively for the keystore password (used for both store and key)
```

Then encode it for the secret:
```bash
base64 -w0 release.keystore
```

## Manual trigger

Go to **Actions > Auto-Build Upstream ntfy / Auto-Build Upstream NagramX > Run workflow**.