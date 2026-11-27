# Bot Dukungan KoinKilat

Bot Discord untuk layanan top-up game **KoinKilat**. Bot menjawab FAQ otomatis dan meneruskan masalah ke spesialis jika belum selesai.

## Fitur
* **Jawab FAQ Otomatis:** Menjawab pertanyaan umum pelanggan.
* **Kirim ke Spesialis:**
  * **Programmer:** Masalah website atau pembayaran.
  * **Layanan Produk:** Masalah paket top-up, salah ID game, atau voucher.
* **Simpan ke Database:** Menyimpan pertanyaan ke spesialis ke tabel SQLite (`tickets`).
* **Pesan Teks (Opsional Suara):** Memproses pesan teks, dan bisa ditambah pesan suara.
* **Tampilan Jelas:** Pakai Embed dan tombol di Discord.

## Menjalankan Bot
1. Pasang library:
   `pip install -r requirements.txt`
2. Isi `.env` dengan token bot dan ID channel spesialis.
3. Jalankan:
   `python bot.py`

## Panduan Admin
* **Lihat Laporan:** Cek channel spesialis atau lihat tabel `tickets` di database.
* **Tandai Selesai:** Ubah status tiket jadi `resolved` setelah beres.
* **Tambah FAQ:** Edit `faq.json`, lalu nyalakan ulang bot.
