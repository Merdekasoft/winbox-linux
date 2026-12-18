# WinBox Linux AppImage

AppImage packaging resmi komunitas untuk **WinBox** — utilitas GUI MikroTik RouterOS — yang dapat dijalankan di Linux tanpa perlu instalasi.

![Screenshot](Screenshot_20261219_045208.png)

## Tentang

WinBox adalah aplikasi kecil yang digunakan untuk mengelola router MikroTik melalui antarmuka grafis (GUI). Secara asli WinBox hanya tersedia untuk Windows. Repositori ini menyediakan versi **AppImage** untuk Linux sehingga Anda dapat menjalankan WinBox langsung tanpa menginstal Wine atau dependensi tambahan.

> **Catatan penting:** Repositori ini hanya berisi **packaging AppImage** yang dibuat sendiri. Biner WinBox asli adalah perangkat lunak proprietary milik [MikroTik](https://mikrotik.com). Pembuat packaging ini tidak berafiliasi dengan MikroTik.

## Fitur

- Jalankan WinBox di Linux tanpa instalasi
- Format AppImage tunggal (one-file), siap pakai
- Tidak memerlukan Wine atau emulator Windows
- Termasuk biner asli WinBox dan AppDir lengkap
- Dilengkapi file desktop (`.desktop`) dan ikon untuk integrasi menu aplikasi

## Isi Repositori

| File / Direktori | Keterangan |
|------------------|------------|
| `WinBox-x86_64.AppImage` | File AppImage siap jalankan (x86_64) |
| `WinBox` | Biner asli WinBox |
| `WinBox.AppDir/` | Direktori sumber pembuatan AppImage |
| `WinBox.AppDir/AppRun` | Skrip peluncuran AppImage |
| `WinBox.AppDir/winbox.desktop` | Entri desktop untuk menu aplikasi |
| `WinBox.AppDir/winbox.png` | Ikon aplikasi |
| `appimagetool` | Alat pembangun AppImage |
| `assets/img/winbox.png` | Aset ikon |
| `Screenshot_20261219_045208.png` | Tangkapan layar |
| `LICENSE` | Lisensi MIT (untuk packaging) |
| `README.md` | Dokumentasi ini |

## Persyaratan Sistem

- Linux (distribusi apapun yang mendukung AppImage, misalnya Ubuntu, Debian, Fedora, Arch, dll.)
- Arsitektur x86_64 (64-bit)
- FUSE atau AppImage tergantung pada distribusi Anda

## Instalasi / Cara Pakai

Unduh file `WinBox-x86_64.AppImage` dari halaman [Releases](https://github.com/Merdekasoft/winbox-linux/releases) atau klon repositori ini:

```bash
git clone https://github.com/Merdekasoft/winbox-linux.git
cd winbox-linux
```

Berikan izin eksekusi pada file AppImage:

```bash
chmod +x WinBox-x86_64.AppImage
```

Jalankan aplikasi:

```bash
./WinBox-x86_64.AppImage
```

Atau jalankan biner WinBox langsung tanpa melalui AppImage:

```bash
./WinBox
```

### Menambahkan ikon ke menu aplikasi (opsional)

Salin file desktop dan ikon ke sistem Anda:

```bash
cp WinBox.AppDir/winbox.desktop ~/.local/share/applications/
cp WinBox.AppDir/winbox.png ~/.local/share/icons/hicolor/256x256/apps/
update-desktop-database ~/.local/share/applications
```

## Membangun Sendiri (Build)

Jika ingin mengubah dan membangun AppImage ulang:

1. Pastikan `appimagetool` tersedia dan dapat dieksekusi:

   ```bash
   chmod +x appimagetool
   ```

2. Bangun AppImage dari `WinBox.AppDir`:

   ```bash
   ./appimagetool WinBox.AppDir WinBox-x86_64.AppImage
   ```

3. Berikan izin eksekusi dan jalankan:

   ```bash
   chmod +x WinBox-x86_64.AppImage
   ./WinBox-x86_64.AppImage
   ```

## Lisensi

Packaging AppImage, skrip, dan file pendukung dalam repositori ini dilisensikan di bawah [MIT License](LICENSE).

**WinBox** (biner asli) adalah perangkat lunak proprietary milik [MikroTik](https://mikrotik.com). Lisensi ini **tidak berlaku** untuk biner WinBox asli.

## Tangkapan Layar

![Screenshot WinBox di Linux](Screenshot_20261219_045208.png)

## Kontribusi

Kontribusi sangat diterima. Silakan buat *issue* atau *pull request* untuk perbaikan, fitur baru, atau dokumentasi.

## Disclaimer

Pembuat repositori ini tidak berafiliasi dengan MikroTik. WinBox adalah merek dagang milik MikroTik. Gunakan aplikasi ini atas tanggung jawab Anda sendiri.

## Kontak

- Email: merdekasoft@gmail.com
- GitHub: https://github.com/Merdekasoft
