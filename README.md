# AquaMind

Aplikasi manajemen kualitas air tambak udang vaname. Ringan, bisa dipakai offline, dan siap di lapangan.

**Platform:** Web PWA + Android (Trusted Web Activity) · **Versi APK terbaru:** lihat [Releases](../../releases)

---

## Apa itu AquaMind?

AquaMind membantu pembudidaya mencatat pengukuran harian kolam, menghitung indeks kualitas air dan risiko secara otomatis, memantau tren, serta membuat laporan periode untuk klien atau manajemen.

Dirancang untuk dipakai di pinggir tambak: layar HP, sinar matahari, tangan basah, dan jaringan yang tidak selalu stabil.

---

## Fitur

### Operasional harian
- Input reading harian: DO, pH pagi/sore, ORP, NTU, kecerahan, suhu, salinitas, pakan, buangan, dan parameter mingguan.
- Kalkulasi otomatis **WQI**, **PI/RI**, **WE%**, **master alert**, dan rekomendasi buangan.
- Peringatan dini saat parameter bergerak ke arah berisiko.
- Monitoring per parameter dengan grafik tren, perbandingan antar kolam, dan filter anomali.
- Ringkasan dashboard: status tambak, prioritas perhatian, peta risiko, timeline alert.
- Riwayat data dengan navigator DOC, filter, dan ekspor XLSX.

### Data & laporan
- Import Excel/CSV untuk histori maupun siklus berjalan, dengan validasi dan resolusi konflik.
- Laporan periode siap klien dengan KPI, heatmap, statistik, anomali, dan sorotan otomatis.
- Ekspor PDF A4 (portrait/landscape) dengan pratinjau, watermark, dan tanda tangan.
- Backup penuh, verifikasi, dan restore data.

### Akses & skala
- Peran **Admin (full)**, **Input siklus terbaru (latest)**, dan **Lihat saja (viewer)**.
- Multi-farm: satu akun bisa mengakses lebih dari satu farm dengan peran berbeda.
- Aturan akses ditegakkan di server (Firestore rules), bukan hanya di tampilan.

### Ketersediaan
- PWA offline-first: setelah dibuka sekali, aplikasi tetap berjalan tanpa jaringan dan menyinkronkan saat online.
- Android APK untuk distribusi langsung (tanpa Play Store).

---

## Kelebihan

- **Offline-first.** Tetap bisa input dan melihat data saat jaringan tambak lemah.
- **Ringan.** Tanpa framework berat; cepat dibuka di HP kelas menengah.
- **Hitung otomatis.** Tidak perlu hitung WQI/RI/WEI manual.
- **Multi-kolam & multi-farm.** Satu akun bisa mengelola beberapa tambak.
- **Laporan siap kirim.** PDF A4 untuk klien dan manajemen.
- **Peran jelas.** Viewer tidak bisa mengubah data; aturan juga dijaga di server.
- **Data milik sendiri.** Berjalan di Firebase milik operator, bukan platform pihak ketiga.

---

## Unduh APK

1. Buka halaman [Releases](../../releases).
2. Unduh APK terbaru.
3. Di HP, izinkan **Install unknown apps** untuk aplikasi pengunduh.
4. Pasang dan buka.

APK memuat konten web terbaru, jadi perbaikan aplikasi langsung ikut tanpa memasang ulang APK.

**Verifikasi unduhan:** SHA256 APK terbaru tersedia di `apk/latest.json` pada aplikasi yang berjalan, dan di catatan rilis.

---

## Peran pengguna

| Peran | Kemampuan |
|---|---|
| Full / Admin | Baca dan tulis semua data, pengaturan kolam & siklus, backup/restore |
| Latest | Input reading pada siklus aktif; tanpa pengaturan |
| Viewer | Baca rata saja untuk farm yang diizinkan |

---

## Teknologi

- HTML, CSS, dan JavaScript biasa (tanpa framework)
- Firebase Authentication, Cloud Firestore, Firebase Hosting
- Service worker untuk cache app shell dan mode offline
- Android Trusted Web Activity (Bubblewrap)
- Sistem desain ringan dengan token warna, tipografi, dan komponen konsisten

---

## Catatan privasi & keamanan

- Data disimpan di Cloud Firestore milik operator dan diatur oleh rules akses per farm.
- APK didistribusikan langsung. Android tetap memverifikasi signature saat instalasi.
- Jangan bagikan file keystore, service account, atau kredensial lain.

---

## Lisensi

Proprietary. Hak cipta dilindungi. Lihat `LICENSE` pada repositori aplikasi. Dilarang menyalin, mendistribusikan, atau merekayasa balik tanpa izin tertulis.

---

## Kontak

`@itsmehedy21`

---

## Disclaimer

AquaMind adalah alat bantu keputusan. Hasil analitik dan rekomendasi tidak menggantikan penilaian teknisi, dokter hewan, atau ahli kualitas air.
