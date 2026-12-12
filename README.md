<div align="center">

# Uca Music

**Pemutar musik Android yang cantik, cerdas, dan ringan.**
Streaming YouTube Music dengan Automix, lirik sinkron, dan tampilan yang bisa kamu atur sendiri.

[![Download](https://img.shields.io/github/v/release/uca-Notdev/UcaMusic?style=for-the-badge&label=Download&color=E53935)](https://github.com/uca-Notdev/UcaMusic/releases/latest)
[![Website](https://img.shields.io/badge/Website-ucamusic.web.id-1E88E5?style=for-the-badge)](https://ucamusic.web.id)
![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)

</div>

---

## Tentang

**Uca Music** adalah aplikasi musik Android buatan [uca-Notdev](https://github.com/uca-Notdev). Fokusnya tiga hal: suara yang enak, tampilan yang rapi, dan pemakaian yang ringan di HP.

Repo ini hanya berisi **rilis aplikasi (APK)** dan file pendukung seperti model Automix. Source code aplikasi tidak dipublikasikan.

## Fitur

### Pemutaran
- **Automix**: transisi antarlagu yang halus. Aplikasi membaca beat dan vokal tiap lagu, lalu memilih titik campur yang pas.
- **AutoPlay**: antrean terus terisi dengan lagu yang cocok setelah lagumu habis.
- **Antrean lengkap**: geser untuk hapus, urutkan dengan drag, dan **undo** kalau salah hapus.
- **Output audio**: Bluetooth, Cast, dan output USB DAC.

### Lirik
- Lirik **sinkron** per baris di layar player.
- **Terjemahan** dan romanisasi lirik.
- Pilihan penyedia lirik dan penyetel offset.

### Pustaka dan statistik
- Pustaka, playlist, dan riwayat dari akun YouTube Music-mu.
- **Streak**, **Rekap** harian dan mingguan, serta notifikasi pengingat.
- Scrobble ke **Last.fm** dan **ListenBrainz**.
- Cadangan ke Google Drive.

### Tampilan
- Desain modern dengan efek kaca dan gradien yang mengikuti cover lagu.
- Banyak **paket ikon** yang langsung berubah di seluruh aplikasi.
- Mode gelap dan terang, plus opsi mengurangi animasi untuk HP yang lebih hemat.

### Perangkat lain
- **Android TV** dan **Wear OS**.
- **Discord Rich Presence**.

## Unduh dan pasang

1. Buka halaman **[Releases](https://github.com/uca-Notdev/UcaMusic/releases/latest)**.
2. Unduh file **.apk** versi terbaru.
3. Buka file-nya, lalu izinkan pemasangan dari sumber ini kalau diminta.

Butuh **Android 8.0** atau lebih baru. Aplikasi mengecek pembaruan sendiri lewat halaman Releases ini.

## Tangkapan layar

<div align="center">

| Beranda | Player | Pustaka |
|:---:|:---:|:---:|
| _segera_ | _segera_ | _segera_ |

</div>

## Tentang file `model_*.onnx`

Di tiap rilis ada dua file `model_*.onnx`. Itu model analisis beat dan vokal untuk Automix. Aplikasi mengunduhnya sendiri saat Automix pertama kali dinyalakan, jadi kamu **tidak perlu** mengunduhnya manual.

## Kredit

- Algoritma Automix diporting dari [Orchard](https://github.com/SFG5453/Orchard).
- Efek backdrop dari [Kyant0/backdrop](https://github.com/Kyant0/backdrop) (Apache 2.0).
- Data musik dari YouTube Music.

Terima kasih juga untuk semua penguji dan komunitas Uca.

## Hak cipta

© Uca Music. Semua hak dilindungi. Aplikasi ini bukan produk resmi YouTube atau Google.

---

<div align="center">

Dibuat oleh **uca-Notdev** · [ucamusic.web.id](https://ucamusic.web.id)

</div>
