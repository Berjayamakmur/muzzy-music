# 🎧 Muzzy Music

Pemutar musik pribadi berbasis **Google Apps Script + Google Sheets**. File musiknya di-stream langsung dari server **CasaOS** milik sendiri.

**Buka aplikasi:** https://script.google.com/macros/s/AKfycbxd5tv05jhyYf5m1YmsJAQvwzJNJNp1dYxcz5LyigB3VQUT77x6Dc2qWIzIHBREHAW-hQ/exec

## Fitur

- Dashboard: sapaan, statistik singkat, grafik 7 hari, dan lagu yang baru diputar
- Library dengan pencarian dan filter genre di server, plus infinite scroll
- Favorit, Playlist (tambah, hapus, geser urutan), dan Smart Playlist otomatis
- Player: antrian Up Next, shuffle, repeat, sleep timer, dan kontrol di lock screen
- Lirik teks biasa atau LRC sinkron (otomatis ambil file `.lrc` dari CasaOS)
- Statistik bulanan: top lagu, top artis, genre, aktivitas harian, dan jam favorit
- Backup & Restore playlist dan favorit ke sheet arsip bertanggal
- Mode Mobil: layar besar dengan kontras tinggi untuk dipakai sambil berkendara
- Scan folder CasaOS lewat listing JSON dari Nginx

## Struktur File

| File | Isi |
|---|---|
| `setup.gs` | Inisialisasi database (Safe Migrate, tidak menghapus data) |
| `code.gs` | Backend: API, pagination, playlist, statistik, backup |
| `index.html` | Kerangka halaman |
| `css.html` | Seluruh style |
| `js.html` | Seluruh logika frontend |
| `docs/` | Halaman GitHub Pages yang membuka Web App |

## Cara Pasang

1. Buat Google Sheet baru, lalu buka **Extensions → Apps Script**.
2. Buat file `setup.gs` dan `code.gs`, lalu file HTML bernama `index`, `css`, dan `js` (tanpa `.html`). Salin isi masing-masing file dari repo ini.
3. Jalankan fungsi `setupDatabase` sekali.
4. **Deploy → New deployment → Web app** (Execute as: Me).
5. Buka aplikasi, masuk ke menu **Atur**, isi Base URL CasaOS (wajib HTTPS), lalu tekan **Scan Folder CasaOS**.

### Server Musik (CasaOS)

Gunakan container `nginx:alpine` yang memasang folder musik sebagai read-only, dengan konfigurasi `autoindex on; autoindex_format json;`. Server harus bisa diakses publik lewat HTTPS, misalnya dengan Cloudflare Tunnel atau Tailscale Funnel.
