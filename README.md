# Kaser: Kasir UMKM

Kasir Android buat UMKM Indonesia yang QRIS-nya tetap milik toko sendiri, tanpa payment gateway dan tanpa potongan transaksi dari kami.

Repo ini halaman proyek dan tempat rilis uji. Source code Kaser tidak dibuka publik saat ini.

## Masalahnya

QRIS statis yang ditempel di kasir itu murah, MDR-nya bisa 0 persen buat usaha mikro. Masalahnya di pemakaian harian:

- Nominal diketik pembeli sendiri. Total Rp12.500 bisa masuk Rp1.250, dan kasir baru sadar setelah pembeli pergi.
- Kasir bolak-balik cek mutasi atau tanya pembeli sudah bayar atau belum, antrean di belakang ikut menunggu.
- Kalau pindah ke payment gateway, nominal memang terkunci dan status bayar otomatis, tapi ada fee per transaksi. Buat warung dan toko kecil yang marginnya tipis, potongan itu terasa tiap hari.
- Aplikasi kasir yang lengkap sering butuh perangkat tambahan atau langganan mahal, padahal HP Android yang sudah ada di toko sebenarnya cukup.

## Cara Kaser bekerja

1. Pemilik toko memotret atau mengunggah stiker QRIS merchant miliknya sendiri sekali saat setup. Kaser membaca payload-nya, memeriksa CRC, nama merchant, dan NMID, lalu menyimpannya di HP.
2. Setiap transaksi, Kaser membuat QR baru dari payload merchant yang sama dengan nominal terkunci sesuai total belanja. Pembeli tinggal scan dan bayar, tidak mengetik nominal.
3. Uang masuk langsung ke rekening atau e-wallet merchant seperti QRIS statis biasa. Tidak lewat kami, tidak ada potongan transaksi dari Kaser.
4. Notifikasi uang masuk dari aplikasi merchant di HP yang sama dibaca Kaser, dicocokkan nominal dan waktunya, lalu transaksi ditandai lunas, stok berkurang, dan kasir mendengar bunyi konfirmasi. Kalau notifikasinya ambigu, kasir konfirmasi manual.

Batasnya ditulis apa adanya: status lunas terdeteksi dari notifikasi di HP kasir, bukan verifikasi dari gateway. Data notifikasi tidak dikirim ke server Kaser.

## Tampilan fondasi

| Kasir | Checkout tunai | Riwayat |
|---|---|---|
| ![Layar kasir Kaser](assets/ss-kasir-pro.svg) | ![Checkout tunai Kaser](assets/ss-checkout-pro.svg) | ![Riwayat transaksi Kaser](assets/ss-riwayat-pro.svg) |

Screenshot asli dari build fondasi yang lagi dikerjakan, bukan mockup.

## Status pembangunan

| Bagian | Status |
|---|---|
| Produk, kategori, stok | Sudah jalan |
| Keranjang, diskon, catatan | Sudah jalan |
| Checkout tunai dan kembalian | Sudah jalan |
| Riwayat transaksi, stok berkurang saat lunas | Sudah jalan |
| QR nominal terkunci dari payload merchant sendiri | Lagi dibangun |
| Konfirmasi lunas dari notifikasi uang masuk | Lagi dibangun |
| Template usaha, laporan, printer thermal, akun dan sinkronisasi | Fase berikutnya |

Fondasi kasirnya sudah bisa dipakai buat transaksi tunai. Bagian QRIS dan konfirmasi notifikasi adalah jantung produknya dan lagi dikerjakan, belum diklaim selesai.

## Harga

| Paket | Harga | Isi |
|---|---:|---|
| Gratis | Rp0 | Kasir, produk, tunai, QRIS merchant sendiri plus konfirmasi notifikasi, struk WhatsApp, laporan harian, 1 toko 1 perangkat |
| Pro | Rp29.000 per bulan | Peringatan stok menipis, laba kotor, kasbon pelanggan, printer thermal, ekspor Excel, backup dan ganti HP, PIN karyawan, laporan lengkap |

Pendapatan Kaser dari langganan aplikasi, bukan potongan transaksi toko.

## Build uji

APK fondasi buat dicoba ada di halaman Releases repo ini bila sudah diunggah. Itu build uji fondasi kasir, bukan rilis Play Store, dan belum berisi QRIS nominal terkunci.

## Pembuat

Dibangun oleh Lukmana, [lkmsptr.dev](https://lkmsptr.dev). Landing page Kaser di kaser.lkmsptr.dev lagi disiapkan.

Kontak: security@lkmsptr.dev
