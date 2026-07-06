# Argus Releases

Public distribution channel for the **Argus** desktop client.

Releases here are published automatically by CI from the private source repository
(`BrandoWIlliams/argus`, workflow `.github/workflows/publish_tauri.yml`). Each release carries:

- the Windows installers (NSIS `.exe` and WiX `.msi`)
- `latest.json` — the Tauri auto-update manifest installed clients poll via
  `https://github.com/BrandoWIlliams/argus-releases/releases/latest/download/latest.json`
- `.sig` minisign signatures for the update artifacts

Releases must be **full releases** (not prereleases/drafts) or the `/releases/latest`
endpoint will not resolve to them and installed clients will never see the update.

No source code lives here.
