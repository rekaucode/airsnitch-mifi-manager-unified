# MiFi-AirSnitch Unified Suite

Mengintegrasikan manajemen perangkat MiFi dengan kapabilitas analisis keamanan jaringan untuk menyediakan platform pemantauan dan pengujian isolasi Wi-Fi yang komprehensif dalam satu ekosistem.

## Sumber Repositori
- **Repo A**: [vanhoefm/airsnitch](https://github.com/vanhoefm/airsnitch) (`main`) — 6/6 dependensi & 5 modul terjaga.
- **Repo B**: [developmentrewind-arch/mifi-manager](https://github.com/developmentrewind-arch/mifi-manager) (`main`) — 10/10 dependensi & 3 modul terjaga.

## Ringkasan Ekosistem
- **Strategi**: Polyglot Monorepo (`services/`)
- **Bahasa & Stack**: C, TypeScript, TypeScript (TSX), C/C++ Header, Python, JSON, Java, HTML, CSS, C++, PHP, XML
- **Kapabilitas Infrastruktur**: Tes, CI/CD

## Manifest Gabungan

- `services/node-app/package.json` — Menggabungkan 10 dependensi runtime dan dependensi build Vite.
- `services/python-core/requirements.txt` — Mempertahankan seluruh 6 dependensi Python dalam satu file.
- `workspace.layout.yaml` — Kedua ekosistem berjalan berdampingan tanpa membatasi kapabilitas salah satu repo.

## Merge & build APK release
Workflow `.github/workflows/merge-and-build-apk.yml` menggabungkan sumber ke
`services/airsnitch/` dan `services/mifi-manager/` pada push ke `main`. Jalankan ulang
secara manual melalui **Actions → Merge & Build APK → Run workflow** bila diperlukan.

Untuk proyek MiFi Manager, workflow membangun APK Android varian release dan
mengunggahnya sebagai artifact `app-release-apk`. Tanpa keystore, APK ditandatangani
dengan debug key agar bisa dipasang untuk pengujian; tanda tangan ini tidak stabil untuk
pembaruan berikutnya. Untuk rilis bertanda tangan permanen, atur secrets
`ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, dan
`ANDROID_KEY_PASSWORD`.

Lihat `MERGE_REPORT.md` untuk detail strategi penggabungan.