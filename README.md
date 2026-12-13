# acrp-assets

Files downloaded by the ACRP Android app. No code.

- `version.json`: latest app version, APK link, changelog, item pictures version. Read by the launcher at start; written by `publish_update.ps1`.
- Releases `app-<versionCode>`: the signed APKs.
- Releases `items-v<n>`: `items.zip`, the inventory item pictures (`<item id>.png`, 128x128).
