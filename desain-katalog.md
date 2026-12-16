# Rancangan Tampilan Katalog Digital PETALÉ

Dokumen ini berisi rancangan antarmuka katalog digital **PETALÉ** (usaha fashion wanita bergaya *Korean style*, *casual*, *feminine*, dan minimalis) yang dioptimalkan untuk pengguna ponsel (HP) berdasarkan lima data produk yang tersedia (`thumbnail`, `title`, `category`, `price`, `stock`) serta tombol pemesanan melalui WhatsApp.

> **Catatan terkait `index.html`:** Berkas `index.html` belum ditemukan di folder proyek saat dokumen ini disusun (hanya terdapat `rencana-katalog.md`). Oleh karena itu, pilihan warna dan font di bawah ini dirancang agar selaras dengan karakter merek PETALÉ yang lembut, feminin, dan minimalis, serta mudah disesuaikan apabila nantinya ada berkas `index.html` acuan.

---

## 1. Urutan Informasi pada Kartu Produk

Susunan informasi di dalam setiap kartu produk diurutkan dari atas ke bawah sesuai prioritas perhatian pelanggan saat berbelanja pakaian melalui layar HP:

| Urutan | Informasi / Elemen | Sumber Data | Alasan Singkat |
| :---: | :--- | :--- | :--- |
| **1** | **Foto Produk** | `thumbnail` | Pembeli fashion menilai kecocokan model dan warna secara visual terlebih dahulu; foto ditempatkan paling atas dengan ukuran dominan (rasio tegak 3:4 atau persegi 1:1) agar langsung menarik perhatian. |
| **2** | **Kategori Pakaian** | `category` | Ditampilkan ringkas tepat di bawah foto sebagai konteks cepat agar pelanggan langsung tahu jenis pakaian (Blouse, Cardigan, Kemeja, Dress, Rok, atau Celana) sebelum membaca detail lainnya. |
| **3** | **Nama Produk** | `title` | Diletakkan tepat di bawah kategori dengan huruf tegas (dibatasi maksimal 2 baris agar tinggi kartu tetap seragam) sebagai identitas utama model pakaian yang dicari atau dibandingkan. |
| **4** | **Harga Produk** | `price` | Diletakkan setelah nama produk dengan ukuran huruf lebih besar dan tebal karena harga menjadi faktor penentu utama bagi target pasar usia 17–25 tahun sebelum memutuskan menekan tombol pesan. |
| **5** | **Status Ketersediaan Stok** | `stock` | Ditampilkan singkat di bawah harga (misalnya informasi "Tersedia", "Sisa sedikit", atau "Stok habis") agar pelanggan mendapat kepastian sebelum menghubungi admin melalui WhatsApp. |
| **6** | **Tombol Pesan via WhatsApp** | Aksi pemesanan | Ditempatkan di bagian paling bawah kartu dengan lebar penuh dan tinggi area sentuh minimal 44–48 piksel agar sangat mudah ditekan dengan ibu jari di layar HP. |

---

## 2. Letak Pencarian dan Filter

Karena mayoritas pelanggan membuka katalog dari HP, kontrol pencarian dan filter ditempatkan di bagian atas halaman sebelum daftar produk agar langsung terlihat tanpa perlu menggulir layar terlebih dahulu.

### Tampilan di HP (Mobile)
1. **Baris 1 — Kolom Pencarian (Paling Atas, Lebar Penuh):**
   - Diletakkan tepat di bawah tajuk toko PETALÉ dengan lebar penuh layar dan tinggi minimal 44–48 piksel.
   - **Alasan:** Pelanggan yang sudah mengincar nama pakaian tertentu dapat langsung mengetik dengan nyaman menggunakan satu tangan, dan tinggi kolom yang lega mencegah salah sentuh.
2. **Baris 2 — Filter Kategori (Deretan Tombol Pil Geser Horizontal):**
   - Ditempatkan tepat di bawah kolom pencarian berupa tombol-tombol pil kategori ("Semua", "Blouse", "Cardigan", "Kemeja", "Dress", "Rok", "Celana") yang dapat digeser ke samping.
   - **Alasan:** Tombol pil jauh lebih cepat ditekan di HP dibanding menu tarik-turun (*dropdown*), sekaligus menghemat ruang vertikal sehingga daftar produk tetap langsung terlihat di layar pertama.
3. **Baris 3 — Filter Rentang Harga (Pilihan Dropdown atau Tombol Ringkas):**
   - Diletakkan di bawah filter kategori dengan label yang jelas dan area sentuh minimal 44 piksel.
   - **Alasan:** Memisahkan filter harga dari kategori menjaga tampilan HP tidak penuh sesak dan tetap rapi ketika pengguna menyaring berdasarkan anggaran.

### Tampilan di Desktop
- Kolom pencarian, filter kategori, dan filter rentang harga digabungkan dalam **satu baris kendali horizontal** di bagian atas katalog (kolom pencarian di sisi kiri, diikuti tombol/pilihan kategori dan rentang harga di sisi kanan).
- **Alasan:** Layar desktop yang lebar memungkinkan seluruh alat pencari tampil sejajar tanpa memakan banyak ruang ke bawah, sehingga lebih banyak kartu produk terlihat sekaligus.

---

## 3. Jumlah Kolom di HP dan di Desktop

| Perangkat | Jumlah Kolom | Jarak Antar Kartu | Alasan Singkat |
| :--- | :---: | :--- | :--- |
| **HP (Layar Kecil)** | **2 kolom** | Sedang (12–16 piksel) | Tampilan 2 kolom memungkinkan pelanggan membandingkan beberapa model pakaian sekaligus dalam satu layar HP tanpa menggulir terlalu jauh, sementara ukuran kartu masih cukup lega untuk menampilkan foto yang jelas, teks yang mudah dibaca, serta tombol pesan lebar penuh tanpa terasa sempit. |
| **Tablet / Laptop Kecil** | **3 kolom** | Lega (16–20 piksel) | Menjaga proporsi foto pakaian tetap seimbang dan teks tidak terpotong pada layar ukuran menengah. |
| **Desktop (Layar Lebar)** | **4 kolom** | Lega (20–24 piksel) | Memanfaatkan lebar layar secara optimal sehingga tampilan katalog terasa rapi, modern, dan tidak membuat kartu produk terlihat terlalu besar. |

**Catatan Keterbacaan & Kenyamanan Sentuh di HP:**
- Jarak antar kartu minimal 12–16 piksel dan jarak antar tombol filter minimal 8–10 piksel memastikan jari pengguna tidak mudah salah menekan kartu atau tombol di sebelahnya.
- Pada layar HP yang sangat sempit (di bawah 340 piksel), tata letak dapat menyesuaikan menjadi 1 kolom agar teks dan tombol tetap nyaman dilihat serta ditekan.

---

## 4. Warna (Kode Hex) dan Font

Palet warna dan tipografi dirancang untuk memadukan kesan *Korean casual, feminine, dan minimalist* dengan tingkat kontras yang tinggi agar seluruh teks tetap mudah dibaca, baik di dalam ruangan maupun di luar ruangan melalui layar HP.

### Palet Warna

| Peran Warna | Nama Nuansa | Kode Hex | Alasan Pemilihan |
| :--- | :--- | :--- | :--- |
| **Latar Halaman Utama** | Putih Gading Hangat | `#FAF7F5` | Memberi nuansa lembut, hangat, dan bersih khas butik wanita serta lebih nyaman di mata dibanding putih menyilaukan. |
| **Latar Kartu Produk** | Putih Bersih | `#FFFFFF` | Membuat foto pakaian tampak menonjol dan memisahkan setiap kartu produk secara rapi dari latar belakangnya. |
| **Garis Tepi / Pembatas** | Beige Lembut | `#EAE0DA` | Memberikan batas halus pada kartu produk dan kolom pencarian tanpa kesan kaku. |
| **Aksen Utama Merek** | *Dusty Rose* | `#C87D87` | Mencerminkan karakter feminin dan *Korean style* yang manis namun tetap elegan (digunakan untuk label kategori terpilih, sorotan aktif, dan aksen merek). |
| **Aksen Saat Ditekan** | *Deep Dusty Rose* | `#A85E68` | Memberikan umpan balik visual yang jelas ketika tombol atau filter aktif/ditekan. |
| **Latar Aksen Lembut** | *Soft Blush* | `#F6ECEE` | Digunakan untuk latar belakang label kategori atau penanda lembut agar teks di atasnya tetap kontras. |
| **Teks Utama** | Cokelat Arang Gelap | `#2D2624` | Memiliki kontras sangat tinggi di atas putih (`#FFFFFF`) sehingga nama produk dan harga sangat mudah dibaca, namun terasa lebih hangat daripada hitam pekat. |
| **Teks Sekunder** | Cokelat Abu-abu | `#6E625E` | Membedakan informasi pendukung (kategori dan keterangan tambahan) dari teks utama dengan tetap menjaga keterbacaan. |
| **Tombol Pesan WhatsApp** | Hijau WhatsApp Gelap | `#1F7A4C` | Langsung dikenali sebagai tombol WhatsApp sekaligus memiliki kontras lebih tinggi terhadap teks putih (`#FFFFFF`) sehingga tulisan di tombol jauh lebih mudah dibaca dibanding hijau terlalu terang. |
| **Penanda Stok Habis** | Merah Bata Lembut | `#B84A4A` | Memberi sinyal visual yang jelas jika stok kosong tanpa merusak keharmonisan warna pastel katalog. |

### Pilihan Font dan Ukuran Teks

| Elemen | Font yang Disarankan | Ukuran Disarankan | Alasan Pemilihan |
| :--- | :--- | :--- | :--- |
| **Nama Merek / Judul Utama (PETALÉ)** | **Playfair Display** (serif modern) | 24–28 piksel (HP), 32 piksel (Desktop) | Memberi sentuhan elegan dan feminin khas butik fashion wanita pada judul toko. |
| **Seluruh Teks Kartu, Pencarian, Filter, & Tombol** | **Plus Jakarta Sans** (cadangan: Inter / sans-serif sistem) | - Nama produk: 14–15 piksel (tebal sedang)<br>- Harga: 16 piksel (tebal)<br>- Kategori & stok: 12–13 piksel<br>- Input pencarian & tombol: 14–16 piksel | Huruf *sans-serif* modern dengan bentuk terbuka dan rapi sehingga tetap sangat jelas dibaca pada ukuran ringkas di layar HP; ukuran input minimal 16 piksel juga mencegah peramban HP melakukan perbesaran layar otomatis saat pengguna mengetik di kolom pencarian. |


---

## 5. Tampilan dan Kalimat untuk Kondisi Khusus

Berikut adalah rancangan tampilan dan kalimat yang ramah bagi pelanggan untuk lima kondisi yang mungkin terjadi saat mereka membuka katalog PETALÉ:

| Kondisi | Apa yang Dilihat Pelanggan (Tampilan & Kalimat) | Apa yang Bisa Dilakukan Pelanggan Berikutnya |
| :--- | :--- | :--- |
| **1. Produk sedang dimuat** | Pelanggan melihat animasi berputar lembut atau beberapa bayangan kartu berwarna krem muda di tengah layar, disertai kalimat singkat: *"Sebentar ya, koleksi pakaian PETALÉ sedang disiapkan..."* | Pelanggan cukup menunggu beberapa detik hingga daftar pakaian muncul otomatis, atau tetap mengetik di kolom pencarian sambil menunggu. |
| **2. Gagal memuat produk** | Pelanggan melihat ikon tas belanja atau awan sederhana di tengah layar dengan kalimat: *"Maaf, koleksi pakaian belum bisa ditampilkan saat ini. Periksa koneksi internetmu lalu coba lagi ya."* Di bawahnya terdapat tombol jelas bertuliskan **"Coba Lagi"**. | Pelanggan dapat menekan tombol **"Coba Lagi"** untuk memuat ulang daftar pakaian, atau menghubungi admin PETALÉ melalui WhatsApp jika kendala masih berlanjut. |
| **3. Hasil pencarian kosong** | Pelanggan melihat ikon kaca pembesar lembut di tengah area produk dengan kalimat: *"Yah, pakaian yang kamu cari belum ditemukan. Coba gunakan kata kunci lain atau ubah pilihan kategori dan harganya."* Di bawahnya terdapat tombol **"Lihat Semua Koleksi"**. | Pelanggan dapat menekan tombol **"Lihat Semua Koleksi"** untuk menghapus filter yang sedang aktif, atau langsung mengetik kata kunci baru di kolom pencarian. |
| **4. Stok habis** | Pada kartu produk tersebut, muncul label kecil berwarna merah lembut bertuliskan **"Stok Habis"** di dekat harga, tampilan kartu sedikit lebih redup, dan tombol pesan berubah menjadi **"Tanya Jadwal Ready"**. | Pelanggan dapat melewati produk tersebut untuk memilih model lain yang masih tersedia, atau menekan tombol **"Tanya Jadwal Ready"** untuk menanyakan kapan barang akan tersedia kembali melalui WhatsApp. |
| **5. Foto produk tidak muncul** | Area foto pada kartu tetap rapi dengan latar belakang krem lembut (`#F6ECEE`) dan ikon baju sederhana di tengahnya, disertai tulisan singkat: *"Foto produk belum tersedia"*, sementara nama pakaian, kategori, harga, dan tombol pesan tetap tampil lengkap. | Pelanggan tetap bisa melihat informasi nama, kategori, dan harga produk, serta menekan tombol pesan WhatsApp jika ingin meminta foto langsung kepada admin toko. |
