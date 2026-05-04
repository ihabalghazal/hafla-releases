# Hafla Supplier — Releases

Public download host for the **Hafla Supplier** desktop app. Source code lives in the (private) [`ihabalghazal/hafla`](https://github.com/ihabalghazal/hafla) repo.

## Download

Latest installer for your platform: **[github.com/ihabalghazal/hafla-releases/releases/latest](https://github.com/ihabalghazal/hafla-releases/releases/latest)**

| Platform | File |
|---|---|
| macOS (Intel + Apple Silicon) | `Hafla.Supplier_<version>_universal.dmg` |
| Windows | `Hafla.Supplier_<version>_x64-setup.exe` or `_x64_en-US.msi` |

## Updates

The app checks `latest.json` on every launch. When a newer signed version is published here, every installed copy worldwide gets a one-click "Install update" prompt. No need to redownload manually.

The updater verifies cryptographic signatures (Tauri's [code-signing scheme](https://v2.tauri.app/plugin/updater/)) so only releases signed with Hafla's private key are accepted.
