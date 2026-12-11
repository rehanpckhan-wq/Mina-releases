# Mina Releases

Official public release and update distribution repository for **Mina**, a calm, offline-first study tracker for Android.

> The Mina source repository is private; this repository hosts signed release APKs, SHA-256 checksums, release notes, and the in-app `update.json` manifest used by Mina's updater.

---

## Download & Install

1. Open the [**Releases**](https://github.com/rehanpckhan-wq/Mina-releases/releases) page (once a release is published).
2. Download `mina-<version>.apk` (and optionally `mina-<version>.apk.sha256` to verify integrity).
3. Install the APK on Android (requires Android 7.0 / API 24 or newer).
   - Future updates can be checked and downloaded directly inside the app under **More → About → Updates**.

### Verify Checksum (Optional)

In Windows PowerShell:

```powershell
Get-FileHash .\mina-1.3.0.apk -Algorithm SHA256
```

In macOS / Linux:

```bash
sha256sum -c mina-1.3.0.apk.sha256
```

---

## Release Assets Layout

Each published release tag (`v<version>`) includes:

| Asset | Purpose |
|---|---|
| `mina-<version>.apk` | Signed universal Android release APK |
| `mina-<version>.apk.sha256` | SHA-256 checksum for manual verification |
| `update.json` | Machine-readable manifest read by Mina's in-app updater |

---

## Privacy & Security

- **Your study data stays on your device.** Mina has no accounts, no telemetry, no analytics, and no tracking.
- **Strict update checks:** In-app update checks only contact GitHub Releases over HTTPS (`update.json` and the APK download) and send no user or device identifiers.
- **Verified before install:** Mina verifies download size, SHA-256 checksum, package ID (`app.mina.study`), strictly increasing version codes, and matching signing certificate before handing off to Android's installer.
