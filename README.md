# ntfy-build-apk

CI/CD pipeline that builds custom APKs for [ntfy-android](https://github.com/binwiederhier/ntfy-android) and [NagramXF](https://github.com/Keeperorowner/NagramXF) with Firebase/FCM support, signs them with your own key, and publishes them to this repo's releases.

Consumed with [Obtainium](https://github.com/ImranR98/Obtainium): point it at this repo's releases, filtered by release title (see [Obtainium setup](#obtainium-setup)).

## Apps

| App | Upstream | Release tag | Package | Flavor |
|---|---|---|---|---|
| ntfy | `binwiederhier/ntfy-android` | `ntfy-<upstream tag>` | `io.heckel.ntfy` | `play` (FCM) |
| NagramXF | `Keeperorowner/NagramXF` | `nagramxf-<upstream tag>` | `fork.risin42.nagramx` | `normal` arm64-v8a |

Both workflows run daily (02:00 and 03:00 UTC) and do nothing unless upstream published a tag that has no release yet. Upstream polling is authenticated (`gh api`), so the schedule no longer hits unauthenticated rate limits.

`NagramX` (`risin42/NagramX`) is archived and no longer built; its last custom releases are kept as an archive. NagramXF is a different package, so it installs alongside NagramX instead of updating it.

## Cleanup policy

- Build artifacts are intermediates only: uploaded with `retention-days: 1` and deleted right after a successful release.
- Releases are pruned to the **newest 2 per app** after each publish (tag and release both removed).
- The 90-day repo-level artifact/log retention is no longer a problem now that runs are no-ops unless there is something to build; it can be lowered further in repo settings if desired.

## Secrets and variables

Shared:

| Secret | Description |
|---|---|
| `GOOGLE_SERVICES_JSON` | Firebase `google-services.json` containing a client for **every** app package built here (`io.heckel.ntfy`, `fork.risin42.nagramx`) |
| `SIGNING_KEY` | Base64-encoded keystore (`base64 -w0 release.keystore`) |
| `KEYSTORE_PASSWORD` | Keystore / key password (same for both) |
| `KEY_ALIAS` | Key alias (`release-key`) |

ntfy:

| Variable | Description |
|---|---|
| `APP_BASE_URL` | Self-hosted ntfy server URL (e.g. `https://ntfy.example.com`) |

NagramXF:

| Secret | Description |
|---|---|
| `LOCAL_PROPERTIES` | Base64-encoded properties file (below); read by Gradle for signing passwords and Telegram API credentials |

`local.properties` contents to base64-encode:

```
KEYSTORE_PASS=<your_keystore_password>
ALIAS_NAME=release-key
ALIAS_PASS=<your_alias_password>
TELEGRAM_APP_ID=<your_telegram_app_id>
TELEGRAM_APP_HASH=<your_telegram_app_hash>
```

The `com.google.gms.google-services` plugin fails the build when the injected JSON has no client for the module's applicationId, so any new package (a fork rename, an upstream package change) needs a matching Firebase Android app first.

## Obtainium setup

Add the app from this repo's releases and set:

| | ntfy | NagramXF |
|---|---|---|
| Source | GitHub releases: `https://github.com/<owner>/ntfy-build-apk` | same repo |
| Filter release titles by regex | `^ntfy ` | `^NagramXF ` |
| Package (auto-detected) | `io.heckel.ntfy` | `fork.risin42.nagramx` |

The title filters are required: both apps share this repo's release feed, and without them Obtainium downloads and discards the other app's ~50 MB APK before finding a matching one. The trailing space matters - `^NagramX ` matches the archived NagramX releases, `^NagramXF ` the new ones.

Release versions are the tags (`ntfy-v1.25.2`, `nagramxf-1251`), which differ from the APK's `versionName` (`1.25.2`, `12.10.1-<commit>`). If Obtainium keeps showing an update prompt after installing, turn off **Version detection** for that app.

The archived NagramX entry (`nu.gpu.nagram`) can stay as-is: it matches the legacy releases and will simply stop updating.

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

**Actions > Auto-Build Upstream ntfy / Auto-Build Upstream NagramXF > Run workflow.**

## Repo rename

Download URLs in workflow bodies and in Obtainium use `${{ github.repository }}` / the source URL, so a repo rename only needs the local git remote and this README updated - Obtainium follows GitHub's rename redirect.
