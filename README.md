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

- `services/node-app/package.json` — Menggabungkan 10 dependensi runtime + 0 devDependencies tanpa pengurangan.
- `services/python-core/requirements.txt` — Mempertahankan seluruh 6 dependensi Python dalam satu file.
- `workspace.layout.yaml` — Kedua ekosistem berjalan berdampingan tanpa membatasi kapabilitas salah satu repo.

## Cara Melengkapi & Push Seluruh File Sumber
Jika repositori ini baru berisi Starter Kit, jalankan skrip merge otomatis yang disertakan:

```bash
# Linux / macOS / Git Bash
chmod +x merge-and-push.sh && ./merge-and-push.sh
```

```powershell
# Windows PowerShell
.\merge-and-push.ps1
```

> Untuk repositori privat, set variabel lingkungan `GITHUB_TOKEN` sebelum menjalankan skrip. Token tidak pernah disimpan di dalam skrip maupun `.git/config`.

Lihat `MERGE_REPORT.md` untuk detail strategi penggabungan.