# Otomasi Pre-Order Ramadan Kue Kering

> n8n pre-order system for seasonal food businesses: order form, per-date quota check, Google Sheets log, seller alerts and a daily morning recap.

## Masalah
Produsen kue kering rumahan sering kewalahan mencatat pesanan Lebaran secara manual lewat chat. Kuota produksi per tanggal mudah jebol, DP dan pelunasan lupa ditagih, dan jadwal produksi serta pengiriman harian berantakan.

## Solusi
Workflow n8n yang menerima pre-order lewat form online, mengecek kuota per produk per tanggal kirim, mencatat pesanan ke Google Sheets, mengabari penjual lewat Telegram, dan mengirim rekap setiap pagi.

## Fitur (yang ada di workflow ini)
- **Form pre-order online** (n8n Form): nama, nomor WhatsApp, sampai 3 produk + jumlah, tanggal kirim, ambil sendiri atau diantar, alamat, catatan.
- **Validasi otomatis**: tanggal tidak boleh lewat, alamat wajib kalau diantar, produk harus tersedia.
- **Cek kuota per tanggal kirim**: setiap produk punya kuota harian di tab *Produk*. Kalau penuh, pembeli langsung diberi tahu sisa kuotanya.
- **Hitung total dan DP**: persentase DP, nama toko, rekening dan nomor WA toko diatur di tab *Pengaturan*.
- **Halaman konfirmasi** untuk pembeli: ID pesanan, rincian, total, nominal DP, rekening, dan link WhatsApp toko untuk kirim bukti transfer.
- **Notifikasi Telegram ke penjual** setiap ada pesanan baru.
- **Rekap pagi 06.00 WIB** ke Telegram: produksi untuk kiriman besok, daftar kiriman hari ini, pesanan yang perlu pelunasan H-1/H-3 lengkap dengan **link WhatsApp berisi pesan pengingat siap kirim** (penjual tinggal klik), dan jumlah pesanan yang belum DP.

## Cara Kerja
1. Pembeli mengisi form pre-order.
2. n8n membaca tab *Produk*, *Pengaturan* dan *Pesanan* di Google Sheets, lalu menghitung total dan mengecek kuota tanggal kirim.
3. Kalau valid: pesanan disimpan ke tab *Pesanan*, penjual dapat notifikasi Telegram, pembeli melihat halaman konfirmasi + instruksi DP.
4. Kalau tidak valid: pembeli langsung melihat alasannya (mis. kuota penuh) tanpa pesanan tercatat.
5. Setiap pagi 06.00 WIB penjual menerima rekap produksi, kiriman dan tagihan.

## Teknologi
n8n (Form, Code, Schedule), Google Sheets, Telegram Bot

## Catatan jujur
Ini demo yang dibuat dan dites oleh Zefa Studio dengan data contoh, belum dipakai oleh klien berbayar. Pesan WhatsApp **tidak dikirim otomatis**; workflow menyiapkan link WhatsApp berisi pesan, dan penjual yang menekan kirim. Integrasi WhatsApp Business API bisa ditambahkan kalau penjual sudah punya aksesnya.

## English Summary
A pre-order workflow for seasonal food businesses built with n8n and Google Sheets. Customers order through an online form; the workflow checks per-product daily quotas for the chosen delivery date, calculates the total and deposit, logs the order, alerts the seller on Telegram and shows the customer a confirmation page with payment instructions. Every morning the seller gets a recap of tomorrow's production, today's deliveries and payment reminders with ready-to-send WhatsApp links. Built and tested with sample data; not yet used by a paying client.

---

Dibuat oleh **Zefa Studio**, otomasi AI & web app untuk UMKM.
Mau sistem ini di usahamu? DM kata kunci **KUE** atau kunjungi https://lynk.id/zefa_studio
