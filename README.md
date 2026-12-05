# Landing Page Tripwire KosinAja: Sesi Konsultasi & Demo Langsung (Rp29.000)

Halaman arahan (*landing page*) mandiri untuk penawaran langkah awal pemilik kos:
**Sesi Konsultasi & Demo Langsung Website Manajemen Kos (Rp29.000 untuk satu kali sesi privat).**

## Ringkasan Materi & Fitur Halaman

1. **Papan Simulasi Kendali Kos Interaktif**
   - Tab simulasi 3 alur utama: pengaturan unit kamar (status siap disewa atau terisi), persetujuan pengajuan sewa satu tombol beserta ringkasan kontrak digital, serta verifikasi bukti transfer dan laporan keluhan berlampir foto lokasi.
   - Mendukung pengujian 4 kondisi tampilan data secara langsung: *Data Contoh*, *Kosong*, *Memuat*, dan *Gangguan*.

2. **Empat Agenda Sesi Konsultasi & Live Demo**
   - Simulasi alur website manajemen kos dari pendaftaran akun pengelola, katalog publik, fasilitas gedung/kamar, hingga tata tertib tertulis.
   - Uji coba pengelolaan pengajuan sewa satu tombol hingga penerbitan ringkasan kontrak digital (durasi tinggal, total nilai bayar, dan denda keterlambatan).
   - Simulasi penagihan sewa bulanan, verifikasi bukti transfer menjadi status lunas otomatis, penanganan laporan kerusakan fasilitas, dan laporan keuangan bulanan.
   - Diskusi privat pemetaan jumlah kamar aktif dan rekomendasi paket berlangganan website.

3. **Alat Pemetaan Skala Kamar & Daftar Paket Utama (Core Offer)**
   - Penggeser jumlah kamar aktif (1 hingga 80+ kamar) dan pilihan metode pencatatan saat ini untuk memetakan kecocokan paket:
     - **Paket Starter:** Rp49.000/bulan (hingga 15 kamar)
     - **Paket Pro Mitra:** Rp129.000/bulan (hingga 50 kamar)
     - **Paket Enterprise:** Rp299.000/bulan (tanpa batasan jumlah kamar)

4. **Tema Hunian Kos (Mode Siang & Malam)**
   - Palet krem pasir, hijau halaman kos, dan terakota genteng yang telah diverifikasi memenuhi rasio kontras WCAG AA pada kedua mode tampilan.
   - Tanpa skrip pihak ketiga yang menghambat pemuatan awal di `<head>`.

## Cara Menjalankan

Buka berkas `index.html` secara langsung di peramban (Chrome, Edge, Firefox, atau Safari), atau jalankan melalui server statis lokal.

## Nomor WhatsApp Konsultasi

Seluruh tombol konsultasi dan penjadwalan sesi mengarah langsung ke nomor WhatsApp `085871444639` (`https://wa.me/6285871444639`). Untuk mengubah nomor tujuan, sesuaikan tautan `wa.me/6285871444639` dan konstanta `WA_NUMBER` pada `index.html`:

```javascript
const WA_NUMBER = "6285871444639";
```
