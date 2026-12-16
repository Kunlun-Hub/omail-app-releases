# omail-app-releases

Public release manifest and APK assets for the **omail** Android app (临时邮箱 / mail.4w.ink).

The app source repository is private; this repository only hosts public update metadata and signed APK downloads.

## Files

- `latest.json` — update manifest fetched by the app:

```json
{
  "version": "0.4.0",
  "version_code": 4,
  "min_supported_version": "",
  "apk_url": "https://github.com/Kunlun-Hub/omail-app-releases/releases/download/v0.4.0/omail-0.4.0.apk",
  "sha256": "<sha256 hex of the APK>",
  "size": 12345678,
  "notes": "Release notes shown in the in-app update dialog",
  "published_at": "2026-12-16T00:00:00Z"
}
```

- `min_supported_version`: optional; when non-empty, app versions lower than this value are forced to update.
- `apk_url` must be HTTPS. The app verifies `sha256` and `size` before invoking the Android installer.
- Releases are tagged `v<version>` and contain `omail-<version>.apk`.

## Publishing

The private source repository workflow `.github/workflows/flutter-android.yml` builds the release APK with the fixed signing key and uses the `RELEASE_REPO_TOKEN` secret (a GitHub token with write access to this repository) to upload `omail-<version>.apk` and update `latest.json` in this repository.

## Manual update

1. Upload the signed APK to a GitHub Release in this repository.
2. Update `latest.json` with the new version, size, SHA-256 and release notes.
