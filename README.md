# YerrOS

Installer dan launcher desktop **Debian 12 Slim (`proot`)** berbasis **satu file Node.js (`index.js`)** tanpa dependensi eksternal — dirancang khusus untuk **Docker** dan **Pterodactyl Panel**.

> Bahasa UI saat ini: **Bahasa Indonesia**

## Fitur Utama

- **Single-file & Zero Dependency** — Hanya memakai modul bawaan Node.js (`fs`, `path`, `http`, `net`, `https`, `zlib`, `crypto`, `readline`, `child_process`). Tidak butuh Python, `tar`, `curl`, `bash`, atau akses root di host container.
- **Instalasi 5 Tahap (Resumable)** — `proot` → Debian 12 slim `rootfs` → paket (`desktop`, `fitur`, `browser`, `hiasan`) → aset desktop → extras (`xwinwrap` & `cloudflared`). Status tersimpan atomik di `state.json` sehingga aman dilanjutkan jika terputus.
- **Pure-JS Streaming Extractor** — Ekstraksi `tar.gz` langsung di Node.js (mendukung header PAX, GNU long name/link, symlink/hardlink, dan verifikasi CRC).
- **Setup via Browser** — Halaman setup `Setup YerrOS` terbuka langsung di browser dengan proteksi kode 6 digit dari console (`crypto.timingSafeEqual`, otomatis diganti setelah 8x percobaan salah).
- **1 Port untuk HTTP & VNC** — Setup page dan koneksi VNC berbagi `PORT` yang sama. Setelah selesai, halaman status tetap aktif selama 10 menit sebelum otomatis ditutup sementara desktop tetap berjalan.
- **Isolasi Loopback per Client** — Tiap IP client dipetakan ke alamat `127.x.x.x` unik via SHA-256 agar salah password dari satu client tidak mengunci semua pengguna.
- **Kompatibel Container Ketat** — Auto-deteksi `PROOT_NO_SECCOMP`, fallback bind mount `/dev/shm`, optimasi `gtk-update-icon-cache`, serta cleanup child process otomatis lewat `/proc/<pid>/exe`.

## Kebutuhan Sistem

- **OS & Arsitektur:** Linux `x64` atau `arm64`
- **Runtime:** Node.js `12+`
- **Koneksi:** Internet (untuk unduh `proot`, Debian rootfs, dan paket saat instalasi pertama)
- **Akses Tulis:** Izin tulis di direktori kerja atau `YERR_DIR`
- **Client:** Aplikasi VNC (misalnya **AVNC** atau **bVNC**)

## Cara Pakai

1. Upload file `index.js` ke container Docker atau server Pterodactyl kamu.
2. Jalankan:
   ```bash
   node index.js
   ```
3. Buka `http://IP:PORT` di browser dan masukkan **kode 6 digit** yang muncul di console.
4. Atur **password VNC** (6–8 karakter ASCII), resolusi layar, zona waktu, dan timer auto-sleep.
5. Tunggu proses instalasi selesai, lalu koneksikan aplikasi VNC ke `IP:PORT` yang sama dengan password tersebut.

## Opsi CLI

| Flag | Fungsi |
| :--- | :--- |
| `--setup` | Menampilkan ulang layar setup di browser |
| `--install-only` | Hanya menjalankan instalasi tanpa langsung menyalakan desktop |

Contoh:
```bash
node index.js --setup
node index.js --install-only
```

## Environment Variables (Opsional)

| Variable | Fungsi |
| :--- | :--- |
| `SERVER_PORT` / `PORT` | Port untuk halaman setup HTTP dan VNC (default: `5901`) |
| `YERR_DIR` | Direktori kustom untuk data instalasi YerrOS |
| `YERR_DISPLAY` | Display X/VNC (format `:<angka>`, contoh `:1`) |
| `YERR_PASSWORD` | Password VNC awal (langsung melewati layar setup browser) |
| `YERR_SIZE` | Resolusi layar default |
| `YERR_TZ` | Zona waktu default |
| `YERR_IDLE` | Durasi idle sebelum auto-sleep |

## Perintah Console

Saat `node index.js` berjalan, perintah berikut dapat diketik langsung di terminal/console:

- `setup PASSWORD` — Membuka ulang setup dengan password baru
- `sandi PASSWORD` — Mengganti password VNC
- `stop` / `exit` — Menghentikan desktop dan menutup proses dengan rapi

## Catatan Keamanan

- Unduhan binary `proot` diverifikasi dengan checksum **SHA-256** dan hanya menggunakan **HTTPS**.
- File password VNC disimpan dengan permission `0o600` (mengikuti batas standar autentikasi RFB/VNC yaitu 6–8 karakter ASCII).
- Halaman setup HTTP berjalan di `0.0.0.0` tanpa TLS bawaan; jika ingin akses dari jaringan publik secara terenkripsi, gunakan reverse proxy HTTPS atau VPN/tunnel.
- Halaman setup dilengkapi header `X-Frame-Options: DENY`, `Cache-Control: no-store`, dan batas ukuran request body `4096` byte.

## Lisensi

Belum ditentukan. Disarankan menambahkan file `LICENSE` (misalnya MIT) sesuai kebutuhan distribusi.
