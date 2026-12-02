# Ammah Frozen Food — Toko Online

Satu file `index.html` berisi seluruh toko publik Ammah Frozen Food (katalog, keranjang, checkout ke WhatsApp 0812-8185-4772). Semua gambar sudah menyatu di dalam file — tidak ada file lain yang dibutuhkan.

## Cara pasang (GitHub → Vercel)

1. Buat repository baru di GitHub, misalnya bernama `ammah-frozen-food`.
2. Unggah `index.html` (dan file README ini) ke repository itu.
3. Di Vercel: **Add New → Project → Import** repository `ammah-frozen-food` → Deploy. Tidak perlu mengubah pengaturan apa pun (bukan aplikasi yang perlu di-build; file-nya sudah jadi).
4. Selesai — toko tayang di alamat `ammah-frozen-food.vercel.app` (atau nama yang dipilih), tanpa banner pihak lain. Domain sendiri bisa dipasang kapan saja di pengaturan project Vercel.

## Cara memperbarui toko

1. Ubah produk/harga di tab Kelola pada versi pemilik di Muse, atau minta perubahan lewat chat Muse.
2. Muse mengekspor ulang file terbaru → ganti `index.html` di repository GitHub ini dengan file baru (unggah ulang / commit).
3. Vercel otomatis menayangkan versi baru dalam hitungan detik setelah file di GitHub berubah. Tidak ada langkah lain.
