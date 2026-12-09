# Otomasi Pre-Order Ramadan Kue Kering

> n8n automation system for Ramadan cookie pre-orders and WhatsApp workflow.

🎬 **Video demo:** [demo/promo.mp4](demo/promo.mp4)

## Masalah
Produsen kue kering rumahan sering kewalahan mencatat pesanan Lebaran manual lewat WhatsApp. Akibatnya, kuota produksi sering jebol, pembayaran DP terlambat diingatkan, dan jadwal pengiriman harian berantakan.

## Solusi
Sistem otomasi terintegrasi menggunakan n8n untuk mengelola seluruh alur pre-order kue kering secara otomatis, mulai dari pencatatan pesanan, validasi kapasitas, hingga pengingat pembayaran dan rekap harian.

## Fitur
- Formulir pre-order online yang terhubung langsung ke database n8n.
- Pengecekan kuota produksi otomatis agar tidak kelebihan pesanan.
- Pengiriman pesan konfirmasi dan instruksi DP instan via WhatsApp.
- Pengingat pelunasan otomatis saat H-3 dan H-1 tenggat waktu.
- Rekap harian jadwal produksi dan daftar kirim untuk penjual.

## Cara Kerja
1. Pelanggan mengisi formulir pre-order online.
2. n8n menerima data dan memeriksa ketersediaan kuota produksi secara otomatis.
3. Jika kuota mencukupi, sistem mengirimkan pesan WhatsApp berisi konfirmasi pesanan dan instruksi DP.
4. Sistem menjadwalkan pengingat otomatis untuk pelunasan pada H-3 dan H-1 tenggat waktu.
5. Sistem menyusun rekap harian jadwal produksi dan daftar pengiriman untuk penjual.

## Teknologi
- n8n
- Google Sheets
- WhatsApp API
- Google Forms

## English Summary
This repository features an automated pre-order workflow designed for Ramadan cookie businesses. Built with n8n, Google Sheets, and WhatsApp API, the system handles order intake, capacity checks, instant confirmation, payment reminders, and daily production recaps.

---

Dibuat oleh **Zefa Studio**, otomasi AI & web app untuk UMKM.
Mau sistem ini di usahamu? DM kata kunci **KUE** atau kunjungi https://lynk.id/zefa_studio
