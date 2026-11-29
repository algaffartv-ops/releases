# Al-Gaffar TV Releases & 1-Click CDN Packs

Repositori ini digunakan oleh aplikasi **Al-Gaffar TV (`id.algaffar.jwstv`)** untuk:
1. **Update Aplikasi OTA (`ota-manifest.json`)**
2. **Paket Audio 1-Klik (`audio-packs.json`)**
3. **Paket Gambar 1-Klik (`image-packs.json`)**

## Cara Rilis Update Aplikasi (OTA)
1. Build APK release di proyek `alGaffar_tv`:
   ```bash
   ./gradlew assembleRelease
   ```
   Output APK: `app/build/outputs/apk/release/alGaffar-tv-jws.apk`
2. Hitung SHA-256 APK (opsional tapi disarankan):
   ```bash
   sha256sum app/build/outputs/apk/release/alGaffar-tv-jws.apk
   ```
3. Buat **GitHub Release** baru di repositori ini dengan tag (misal `v2.2.1-stb`) dan unggah file `alGaffar-tv-jws.apk`.
4. Perbarui `versionCode`, `versionName`, `apkUrl`, dan `sha256` di `ota-manifest.json`, lalu `git push` ke branch `main`.
