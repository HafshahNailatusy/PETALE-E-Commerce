# Rencana Pengembangan Katalog Digital PETALÉ

**Tujuan Proyek:** Mengubah PETALÉ dari toko fashion yang mengandalkan pengiriman foto secara manual melalui WhatsApp menjadi toko yang memiliki katalog digital menarik, praktis, dan mempermudah pelanggan menemukan pakaian favorit mereka.

**Ringkasan Ruang Lingkup dan Batasan Teknis:**
- **Target Pelanggan:** Remaja perempuan dan wanita muda berusia 17–25 tahun yang menyukai gaya *Korean style*, *casual*, *feminine*, dan minimalis.
- **Koleksi Produk:** Blouse, Cardigan, Kemeja, Dress, Rok, dan Celana.
- **Fondasi Aplikasi:** Menggunakan satu berkas halaman web bernama `katalog.html` yang dibangun dengan React dan mengambil sumber data dari DummyJSON untuk disesuaikan dengan konsep toko fashion PETALÉ.
- **Pelaksana:** Dirancang agar realistis dikerjakan oleh pengembang pemula dengan prinsip pengerjaan bertahap (satu fitur dalam satu langkah).
- **Batasan Fitur:** Hanya mencakup daftar produk, pencarian berdasarkan nama, filter berdasarkan kategori dan harga, tombol pesan melalui WhatsApp, serta satu keputusan bisnis. Aplikasi ini tidak menyertakan fitur login, registrasi akun, keranjang belanja, pembayaran daring, maupun dasbor admin.

---

## 1. Masalah Pelanggan

Calon pelanggan PETALÉ kesulitan menelusuri dan membandingkan koleksi pakaian secara mandiri karena mereka harus bertanya dan menunggu pemilik toko mengirimkan foto serta rincian produk satu per satu melalui WhatsApp setiap kali mencari pakaian berdasarkan nama, kategori, atau rentang harga yang sesuai.

---

## 2. Fitur dan Alasan

Berikut adalah lima cakupan fitur yang akan dikembangkan pada `katalog.html`:

| No | Nama Fitur | Ringkasan Peran dalam Katalog |
| :--- | :--- | :--- |
| 1 | Daftar Produk | Menampilkan seluruh koleksi pakaian PETALÉ secara visual dan rapi |
| 2 | Pencarian Produk Berdasarkan Nama | Membantu pelanggan menemukan model pakaian tertentu secara instan |
| 3 | Filter Produk Berdasarkan Kategori dan Harga | Menyaring koleksi sesuai jenis pakaian dan anggaran pelanggan |
| 4 | Tombol Pesan Melalui WhatsApp | Menghubungkan pelanggan langsung ke WhatsApp toko beserta detail produknya |
| 5 | Fitur Keputusan Bisnis Terpilih | Mendukung strategi penjualan toko sesuai satu opsi bisnis yang dipilih |

### 2.1. Daftar Produk
- **Nama Fitur:** Daftar Produk
- **Fungsi Fitur:** Menampilkan seluruh koleksi pakaian PETALÉ dalam bentuk kartu produk berisi foto, nama pakaian, kategori, dan harga dalam satu halaman yang mudah digulir.
- **Masalah yang Diselesaikan:** Menghilangkan ketergantungan pelanggan untuk meminta foto satu per satu melalui pesan pribadi dan mengatasi keterbatasan informasi produk yang tersebar di obrolan.
- **Alasan Fitur Dibutuhkan:** Pelanggan berusia 17–25 tahun terbiasa melihat tampilan visual secara menyeluruh sebelum memutuskan membeli. Penyajian daftar produk dengan nuansa lembut, bersih, dan minimalis membantu membangun kesan profesional khas *Korean fashion* sekaligus menjadi fondasi bagi seluruh fitur lainnya.

### 2.2. Pencarian Produk Berdasarkan Nama
- **Nama Fitur:** Pencarian Produk Berdasarkan Nama
- **Fungsi Fitur:** Menyediakan kolom input pencarian yang menyaring daftar produk secara langsung sesuai kata kunci nama pakaian yang diketik pelanggan.
- **Masalah yang Diselesaikan:** Mengatasi kesulitan pelanggan yang sudah memiliki gambaran model atau nama pakaian tertentu agar tidak perlu menggulir seluruh daftar produk dari awal hingga akhir.
- **Alasan Fitur Dibutuhkan:** Sebagian pelanggan datang setelah melihat unggahan media sosial atau rekomendasi teman dan langsung mencari nama pakaian tertentu. Fitur ini mempercepat waktu penemuan produk sehingga pengalaman belanja terasa lebih praktis.

### 2.3. Filter Produk Berdasarkan Kategori dan Harga
- **Nama Fitur:** Filter Produk Berdasarkan Kategori dan Harga
- **Fungsi Fitur:** Menyediakan pilihan penyaringan produk berdasarkan enam kategori utama (Blouse, Cardigan, Kemeja, Dress, Rok, dan Celana) serta pilihan rentang harga (misalnya murah hingga premium sesuai anggaran pelanggan).
- **Masalah yang Diselesaikan:** Membantu pelanggan yang belum mengetahui nama produk spesifik, tetapi sudah tahu jenis pakaian yang dicari dan batas anggaran belanja mereka.
- **Alasan Fitur Dibutuhkan:** Target pasar remaja dan wanita muda umumnya berbelanja dengan mempertimbangkan kecocokan jenis pakaian dan kemampuan anggaran. Penggabungan filter kategori dan harga membuat proses penyaringan koleksi jauh lebih relevan dan terarah.

### 2.4. Tombol Pesan Melalui WhatsApp
- **Nama Fitur:** Tombol Pesan Melalui WhatsApp
- **Fungsi Fitur:** Menyediakan tombol aksi pada setiap produk yang langsung membuka percakapan WhatsApp ke nomor toko dengan isi pesan otomatis yang sudah mencantumkan nama dan informasi produk yang dipilih.
- **Masalah yang Diselesaikan:** Menghilangkan proses berulang saat pelanggan harus menjelaskan ulang produk yang diminati atau mengirimkan tangkapan layar ke penjual sebelum memesan.
- **Alasan Fitur Dibutuhkan:** Karena katalog ini sengaja tidak menggunakan sistem keranjang belanja maupun pembayaran otomatis, WhatsApp tetap menjadi jalur penyelesaian transaksi utama. Pesan pembuka yang terisi otomatis meminimalkan kesalahan komunikasi dan mempercepat respons pemilik toko.

### 2.5. Fitur Keputusan Bisnis Terpilih
- **Nama Fitur:** Fitur Keputusan Bisnis (Menyesuaikan Pilihan pada Bagian 4)
- **Fungsi Fitur:** Menambahkan satu mekanisme penandaan atau penyajian informasi komersial tambahan pada kartu produk sesuai strategi bisnis yang dipilih pemilik toko (status stok habis, harga promo, atau label produk unggulan).
- **Masalah yang Diselesaikan:** Menjawab kebutuhan informasi tambahan yang memengaruhi keyakinan pelanggan sebelum menekan tombol pesan, sekaligus membantu pemilik toko mengarahkan minat beli secara tepat.
- **Alasan Fitur Dibutuhkan:** Katalog yang baik tidak hanya menampilkan barang, tetapi juga mendukung cara toko mengelola ekspektasi pembeli dan mendorong penjualan. Pembatasan hanya satu keputusan bisnis menjaga aplikasi tetap sederhana dan mudah diselesaikan oleh pengembang pemula.

---

## 3. Urutan Pengerjaan

Pengembangan dilakukan secara bertahap di dalam satu berkas `katalog.html` dengan prinsip **satu fitur dalam satu langkah** agar pengembang pemula dapat menguji hasil setiap bagian sebelum melangkah ke tahap berikutnya.

| Urutan | Fitur yang Dikerjakan | Fokus Utama |
| :--- | :--- | :--- |
| Langkah 1 | Daftar Produk | Penyesuaian tema PETALÉ, pemetaan data DummyJSON, dan tampilan koleksi |
| Langkah 2 | Pencarian Produk Berdasarkan Nama | Penambahan kolom pencarian yang responsif terhadap daftar produk |
| Langkah 3 | Filter Produk Berdasarkan Kategori dan Harga | Penyaringan produk berdasarkan 6 kategori dan rentang harga |
| Langkah 4 | Tombol Pesan Melalui WhatsApp | Pengarahan tombol pesan ke WhatsApp toko dengan format pesan produk |
| Langkah 5 | Satu Keputusan Bisnis Terpilih | Penerapan satu aturan bisnis pilihan pemilik toko pada katalog |

### Langkah 1: Membangun Daftar Produk PETALÉ
- **Apa yang Harus Dikerjakan:**
  - Membuka berkas awal `katalog.html` dan menyesuaikan judul halaman, identitas toko **PETALÉ**, serta skema warna lembut yang selaras dengan gaya *Korean casual*, *feminine*, dan minimalis.
  - Mengambil data produk dari DummyJSON sebagai sumber awal, lalu memetakan dan menyesuaikan nama produk, kategori, serta satuan harga agar merepresentasikan enam kategori pakaian PETALÉ (Blouse, Cardigan, Kemeja, Dress, Rok, dan Celana) dalam mata uang Rupiah.
  - Menyusun tampilan daftar kartu produk di dalam komponen React agar setiap kartu menampilkan foto produk, nama pakaian, kategori, dan harga secara rapi dan nyaman dilihat di layar ponsel maupun komputer.
  - Menyiapkan pesan informasi sementara apabila data masih dalam proses muat atau gagal diambil.
- **Hasil yang Diharapkan:**
  - Halaman `katalog.html` dapat dibuka di peramban dan langsung menampilkan daftar produk fashion PETALÉ yang rapi, beridentitas jelas, dan sesuai dengan enam kategori yang dijual.

### Langkah 2: Menambahkan Pencarian Produk Berdasarkan Nama
- **Apa yang Harus Dikerjakan:**
  - Menambahkan satu elemen kotak pencarian di bagian atas daftar produk pada `katalog.html` dengan teks petunjuk yang jelas bagi pengguna.
  - Menghubungkan input pencarian dengan penyimpanan kondisi (*state*) di React agar setiap kata kunci yang diketik langsung menyaring daftar produk berdasarkan kecocokan nama pakaian tanpa mempermasalahkan huruf besar atau huruf kecil.
  - Menambahkan pesan umpan balik yang ramah apabila kata kunci yang dicari tidak cocok dengan produk mana pun.
- **Hasil yang Diharapkan:**
  - Ketika pengguna mengetikkan sebagian atau seluruh nama pakaian (misalnya kata yang merujuk pada blouse atau cardigan tertentu), daftar produk otomatis menyempit sesuai hasil pencarian secara seketika.

### Langkah 3: Menambahkan Filter Produk Berdasarkan Kategori dan Harga
- **Apa yang Harus Dikerjakan:**
  - Menambahkan pemilih kategori yang mencakup pilihan "Semua" beserta enam kategori PETALÉ (Blouse, Cardigan, Kemeja, Dress, Rok, dan Celana).
  - Menambahkan pemilih rentang harga yang mudah dipahami pelanggan muda, misalnya pilihan "Semua Harga", batas bawah, batas menengah, dan batas atas sesuai kisaran harga koleksi toko.
  - Memastikan logika penyaringan di React bekerja secara bersamaan antara pencarian nama, filter kategori, dan filter rentang harga sehingga ketiga kriteria tersebut tidak saling menimpa.
- **Hasil yang Diharapkan:**
  - Pelanggan dapat menggabungkan pencarian nama, pemilihan kategori, dan pemilihan rentang harga secara bersamaan, serta dapat mengembalikan tampilan ke seluruh koleksi dengan mudah.

### Langkah 4: Menambahkan Tombol Pesan Melalui WhatsApp
- **Apa yang Harus Dikerjakan:**
  - Menambahkan tombol aksi bertuliskan ajakan memesan melalui WhatsApp pada setiap kartu produk.
  - Menyusun format tautan resmi layanan pesan WhatsApp yang mengarah ke nomor admin PETALÉ lengkap dengan susunan teks pesan otomatis berisi salam, nama produk yang dipilih, kategori, dan harganya.
  - Menguji tombol pada beberapa produk berbeda untuk memastikan halaman obrolan WhatsApp terbuka di tab baru dengan isi pesan yang akurat sesuai produk yang diklik.
- **Hasil yang Diharapkan:**
  - Setiap produk memiliki tombol pesan WhatsApp yang berfungsi penuh dan langsung membawa pelanggan ke ruang obrolan toko dengan pesan pesanan yang siap dikirim.

### Langkah 5: Menerapkan Satu Keputusan Bisnis
- **Apa yang Harus Dikerjakan:**
  - Memilih **satu** alternatif keputusan bisnis dari Bagian 4 berdasarkan kesiapan operasional pemilik toko.
  - Menambahkan penanda visual, penyesuaian data, atau perubahan perilaku tombol pada kartu produk di `katalog.html` sesuai aturan alternatif yang dipilih.
  - Melakukan pengujian menyeluruh dari pencarian, filter, tampilan keputusan bisnis, hingga klik tombol WhatsApp di tampilan ponsel dan desktop untuk memastikan tidak ada tampilan yang bertabrakan.
- **Hasil yang Diharapkan:**
  - Katalog digital `katalog.html` selesai dikembangkan dengan seluruh fitur utama dan satu fitur keputusan bisnis berjalan selaras, rapi, dan siap digunakan oleh pelanggan PETALÉ.

---

## 4. Pilihan Keputusan Bisnis

Pemilik usaha PETALÉ perlu memilih **satu** dari tiga alternatif keputusan bisnis di bawah ini untuk diterapkan pada Langkah 5. Setiap opsi memiliki keunggulan dan konsekuensi operasional masing-masing.

| Aspek Pertimbangan | Alternatif 1: Produk Stok Habis Tetap Ditampilkan | Alternatif 2: Penerapan Harga Promo (Harga Coret) | Alternatif 3: Penandaan Koleksi Unggulan (*Best Seller*) |
| :--- | :--- | :--- | :--- |
| **Fokus Utama** | Transparansi ketersediaan barang | Daya tarik potongan harga | Panduan memilih produk paling populer |
| **Elemen Visual Baru** | Label status stok habis dan penyesuaian tombol pesan | Harga normal dicoret disertai harga promo | Label khusus produk terlaris pada kartu produk |
| **Kebutuhan Pembaruan Data** | Perlu memperbarui status stok saat barang habis atau masuk lagi | Perlu menentukan produk promo dan masa berlaku diskon | Perlu meninjau ulang daftar produk terlaris secara berkala |

---

### Alternatif 1: Tetap Menampilkan Produk yang Stoknya Habis dengan Penanda Status
Keputusan ini menentukan bahwa produk yang sedang kosong tetap dimunculkan di dalam katalog, bukan disembunyikan.

- **Cara Penerapannya:**
  - Data produk yang memiliki jumlah stok nol tetap dirender dalam daftar katalog, namun kartu produknya diberi lencana atau label bertuliskan "Stok Habis" dengan tampilan foto atau tombol yang sedikit diredupkan agar langsung terlihat berbeda dari produk yang tersedia.
  - Tombol pesan WhatsApp pada produk yang habis dinonaktifkan atau diubah keterangannya menjadi opsi menanyakan jadwal pengadaan ulang kepada penjual.
- **Kelebihan:**
  - Pelanggan tetap dapat melihat ragam model dan gaya koleksi PETALÉ secara lengkap meskipun sebagian sedang kosong.
  - Membantu pemilik toko mengukur minat pasar jika ada pelanggan yang tetap menanyakan kapan barang akan tersedia kembali.
- **Kekurangan:**
  - Dapat menimbulkan rasa kecewa bagi pelanggan apabila produk yang sudah mereka suka setelah mencari dan memfilter ternyata tidak bisa langsung dibeli.
  - Memerlukan ketelitian pemilik toko untuk rutin memperbarui status stok di data agar tidak terjadi penolakan pesanan di WhatsApp.
- **Dampaknya terhadap Pelanggan:** Pelanggan memperoleh kepastian ketersediaan barang sebelum mengirim pesan ke WhatsApp sehingga tidak membuang waktu menanyakan stok yang kosong.
- **Dampaknya terhadap Pemilik Toko:** Pemilik toko terbantu karena berkurangnya pertanyaan berulang mengenai produk kosong, sekaligus mendapatkan gambaran produk mana yang paling layak diproduksi atau dipesan ulang.

---

### Alternatif 2: Memberikan Harga Promo pada Produk Tertentu
Keputusan ini menentukan bahwa katalog tidak hanya menampilkan harga normal, tetapi juga menonjolkan harga diskon pada beberapa pakaian pilihan.

- **Cara Penerapannya:**
  - Menambahkan nilai harga sebelum diskon pada data produk tertentu sehingga kartu produk menampilkan harga normal yang dicoret di samping harga promo yang lebih menonjol, serta dapat disertai lencana singkat seperti "Promo".
  - Filter rentang harga dan teks pesanan WhatsApp mengacu pada harga promo yang berlaku agar tidak membingungkan pembeli saat transaksi.
- **Kelebihan:**
  - Sangat efektif menarik perhatian target pasar usia 17–25 tahun yang umumnya peka terhadap penawaran harga dan potongan diskon.
  - Membantu mempercepat perputaran stok lama atau menarik pelanggan baru untuk mencoba berbelanja di PETALÉ.
- **Kekurangan:**
  - Berpotensi menurunkan margin keuntungan jika penentuan produk promo tidak dihitung dengan matang.
  - Pelanggan bisa menjadi terbiasa menunggu diskon dan menunda pembelian produk dengan harga normal.
- **Dampaknya terhadap Pelanggan:** Pelanggan merasa mendapatkan nilai lebih hemat dan terdorong untuk segera menghubungi WhatsApp sebelum masa promo berakhir.
- **Dampaknya terhadap Pemilik Toko:** Pemilik toko perlu lebih disiplin mengelola daftar harga promo dan memperbarui tampilan ketika periode promo selesai agar tidak terjadi selisih harga saat pelanggan melakukan pemesanan.

---

### Alternatif 3: Menampilkan Produk *Best Seller* sebagai Koleksi Unggulan
Keputusan ini menentukan bahwa beberapa pakaian dengan tingkat penjualan atau peminatan tertinggi ditandai secara khusus di dalam katalog.

- **Cara Penerapannya:**
  - Menambahkan penanda khusus pada data produk terpilih sehingga kartu produk menampilkan label seperti "Terlaris" atau "*Best Seller*" dengan warna aksen yang selaras dengan estetika minimalis PETALÉ.
  - Produk bertanda unggulan dapat tetap berada pada posisinya atau diprioritaskan tampil lebih awal saat pelanggan pertama kali membuka daftar katalog.
- **Kelebihan:**
  - Memberikan bukti sosial (*social proof*) yang membantu pelanggan baru merasa lebih yakin terhadap kualitas dan kepopuleran model pakaian PETALÉ.
  - Membantu pelanggan yang bingung memilih dari banyak model agar lebih cepat menemukan rekomendasi terfavorit tanpa harus memotong harga jual.
- **Kekurangan:**
  - Produk baru atau koleksi lain yang tidak memiliki label unggulan berisiko kalah perhatian dan lebih jarang dilihat pelanggan.
  - Jika produk terlaris kebetulan habis namun label masih terpasang, pelanggan tetap bisa kecewa saat menghubungi penjual.
- **Dampaknya terhadap Pelanggan:** Pelanggan lebih cepat mengambil keputusan karena terbantu melihat produk yang paling banyak diminati oleh pembeli sebayanya.
- **Dampaknya terhadap Pemilik Toko:** Pemilik toko dapat mengarahkan arus penjualan ke produk andalan tanpa mengorbankan margin keuntungan, namun perlu memperbarui pilihan koleksi unggulan secara berkala mengikuti tren.

---

**Catatan Pengambilan Keputusan:** Ketiga alternatif di atas disiapkan sebagai bahan pertimbangan sebelum memasuki Langkah 5 pengembangan. Keputusan akhir mengenai satu strategi bisnis yang paling sesuai sepenuhnya berada di tangan pemilik dan pengelola PETALÉ.
