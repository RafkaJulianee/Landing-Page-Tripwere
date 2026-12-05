# DESIGN.md: KosinAja Tripwire Landing Page

## Design Read
Reading this as: tripwire consultation and live demo landing page for Indonesian boarding-house owners (pemilik kos), in a warm architectural residential-editorial language, dial ENERGY 2 / RHYTHM 3 / MOTION 1.

## Dial
Dial: ENERGY 2 / RHYTHM 3 / MOTION 1

- **ENERGY 2 (Balanced):** Hangat, ramah, dan meyakinkan layaknya halaman depan rumah kos yang terawat rapi, tanpa efek visual berlebihan.
- **RHYTHM 3 (Varied):** Setiap bagian memakai komposisi berbeda sesuai fungsi kontennya (split hero dengan papan kamar interaktif, buku kas dua kolom perbandingan, indeks lengket 4 agenda simulasi, pemetaan interaktif skala kamar kos, daftar tanya-jawab akordeon asli, dan tiket kuitansi pendaftaran).
- **MOTION 1 (Calm):** Hanya transisi hover, fokus keyboard, dan perubahan status interaktif; tanpa animasi berulang atau efek gerak dekoratif.

## Identitas & Motif Khas (Identity Motif)
- **Motif Utama:** *Papan Kunci Kamar Kos & Buku Kwitansi Sewa*. Elemen nomor agenda dan status unit mengadopsi bentuk plakat nomor pintu kamar kos (`Kamar 101`, `Sesi #01`) serta garis buku kas rapi yang akrab bagi pemilik kos di Indonesia.
- **Logo:** Wordmark teks murni `KosinAja` tanpa ikon generik sesuai arahan pengguna.

## Palet Warna ( terverifikasi WCAG AA pada Mode Siang & Malam )

### Mode Siang (Default: Teras Kos Pagi Hari)
- **Kanvas Utama (`--bg-canvas`):** `#FAF6F0` (Krem Pasir Dinding Kos)
- **Permukaan Kartu (`--bg-surface`):** `#FFFFFF` dan `#F2EAE0` (Plester Hangat)
- **Teks Utama (`--text-primary`):** `#1F1A17` (Kayu Jati Tua, rasio 16.01:1 di atas `#FAF6F0`)
- **Teks Sekunder (`--text-secondary`):** `#4F433B` (Kopi Tanah, rasio 8.87:1 di atas `#FAF6F0`, 8.02:1 di atas `#F2EAE0`)
- **Warna Inti Brand (`--brand-green`):** `#1E4635` (Hijau Teduh Pagar/Halaman Kos, rasio 9.84:1 di atas `#FAF6F0`; teks putih di atas `#1E4635` rasio 10.59:1) dengan latar lembut `#E6F0EB`
- **Satu Aksen Sengaja (`--accent-terracotta`):** `#B84324` (Terakota Genteng Kos, teks putih `#FFFFFF` rasio 5.43:1; hover `#99351A` rasio 7.30:1), khusus untuk tombol konversi utama dan penanda fokus penting
- **Garis Batas Kontrol (`--border-strong`):** `#78695B` (rasio 4.91:1 di atas `#FAF6F0`, melampaui syarat non-teks 3:1)

### Mode Malam (Teras Kos Malam Hari)
- **Kanvas Utama (`--bg-canvas`):** `#171412` (Kayu Malam)
- **Permukaan Kartu (`--bg-surface`):** `#221D1A` dan `#2C2521`
- **Teks Utama (`--text-primary`):** `#F5EFE8` (rasio 16.06:1 di atas `#171412`)
- **Teks Sekunder (`--text-secondary`):** `#CFC3B6` (rasio 9.64:1 di atas `#221D1A`, 8.71:1 di atas `#2C2521`)
- **Warna Inti Brand (`--brand-green`):** `#8CD1AF` (rasio 9.42:1 di atas `#221D1A`)
- **Satu Aksen Sengaja (`--accent-terracotta`):** `#E86F4B` dengan teks gelap `#171412` (rasio 5.94:1)
- **Garis Batas Kontrol (`--border-strong`):** `#9E8E80` (rasio 5.27:1 di atas `#221D1A`)

## Tipografi & Skala Responsif
- **Judul Utama & Subjudul Bagian (`Fraunces`):** Serif humanis hangat yang memberi karakter papan nomor rumah dan kesan editorial properti yang dapat dipercaya, bukan template SaaS dingin.
- **Teks Isi & Kontrol UI (`Plus Jakarta Sans`):** Sans-serif humanis dengan keterbacaan tinggi untuk bahasa Indonesia di layar ponsel maupun laptop, memakai `font-variant-numeric: tabular-nums` pada nominal rupiah dan nomor kamar agar sejajar rapi.
- **Ukuran Fluid:** Menggunakan `clamp()` agar judul dan spasi menyesuaikan proporsi dari ponsel kecil, tablet, hingga layar lebar tanpa teks terpotong pada perbesaran 200%.

## Alasan Satu Baris untuk Setiap Keputusan Utama (R-31)
- **Warna:** Krem pasir, hijau halaman, dan terakota genteng dipilih karena langsung merepresentasikan material fisik rumah kos Indonesia (tembok hangat, tanaman teras, dan atap genteng).
- **Tata Letak:** Alur halaman disusun mengikuti perjalanan berpikir pemilik kos sebelum membeli sistem, mulai dari keraguan catat manual, mencoba simulasi kamar di layar, mempelajari 4 agenda sesi Rp29.000, menghitung kecocokan paket jumlah kamar, hingga memesan jadwal privat.
- **Tipografi:** Kombinasi `Fraunces` untuk tajuk dan `Plus Jakarta Sans` untuk isi memisahkan hierarki cerita properti dari kontrol interaktif tanpa memakai huruf monospace bergaya terminal.
- **Spasi:** Ruang kosong bervariasi antarbagian untuk memisahkan bagian bacaan naratif dari panel simulasi interaktif sesuai dial RHYTHM 3.
- **Radius Sudut:** Tiga tingkat sudut tegas (`6px` untuk plakat nomor kamar dan input, `12px` untuk kartu buku/kamar, `16px` untuk panel simulasi utama) agar tidak semua elemen berbentuk kapsul.
- **Bayangan:** Bayangan tipis hanya dipakai pada modal dialog dan papan simulasi interaktif untuk menandai lapisan yang dapat dioperasikan di atas kanvas.
- **Ikon:** Hanya menggunakan ikon fungsional bermakna jelas (matahari/bulan untuk mode tema, pintu/kunci untuk unit kamar, tanda centang/silang untuk status verifikasi, dan WhatsApp pada tombol pengiriman jadwal).
