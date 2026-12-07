# thelook-ecommerce-analysis-bigquery
Melakukan analisis sederhana pada dataset Thelook Ecommerce.

## Tujuan
Melakukan analisis dataset thelook_ecommerce untuk mencari **insight** untuk membantu mengambil keputusan yang harus dilakukan ke depannya.

## Source
[bigquery-public-data thelook_ecommerce](https://console.cloud.google.com/bigquery?ws=!1m4!1m3!3m2!1sbigquery-public-data!2sthelook_ecommerce)

## Tugas
#### 1. Analisis Produk
   Tim produk ingin mengetahui karakteristik produk yang dijual. Tampilkan nama produk, kategori, department, merek, dan     harga retail dari tabel products. Batasi hasil menjadi 20 produk pertama.

#### 2. Identifikasi Produk Premium
  Tim Marketing ingin menyiapkan kampanye untuk produk premium. Cari produk dengan retail_price di atas 100. Tampilkan nama produk, kategori, merek, dan harga retail, lalu urutkan dari harga tertinggi ke terendah.

#### 3. Evaluasi Kategori Produk
  Tim Product ingin mengetahui kategori dengan jumlah produk terbanyak. Hitung jumlah produk pada setiap kategori dari tabel products, lalu urutkan hasil dari jumlah produk terbesar.

#### 4. Mengenal Pelanggan dan Pesanan
  Tim CRM ingin melihat pelanggan yang melakukan pemesanan. Gabungkan tabel users dan orders untuk menampilkan ID pesanan, status pesanan, tanggal pesanan dibuat, serta nama depan dan nama belakang pelanggan.

#### 5. Analisis Penjualan per Kategori
  Manajer bisnis ingin mengetahui ketegori produk dengan nilai penjualan terbesar. Gabungkan tabel order_items dan products, lalu hitung total nilai penjualan berdasarkan kategori. Tampilkan kategori dan total penjualan, kemudian urutkan dari nilai terbesar. Gunakan order_items.sale_price sebagai nilai transaksi per item.

## Hasil
Dari hasil [query](thelook_ecommerce%20bigquery%20project.sql) , bisa dilihat bahwa:
  Category dengan produk terbanyak adalah *Intimates* (2.363 produk), namun dari segi total penjualan, produk ini justru berada di urutan ke-11.
  Total penjualan terbanyak didapat dari hasil produk dengan category *Outerwear & Coats*.
  Dari hasil ini, nantinya bisa di-analisis lebih lanjut apa penyebab category Intimates menyumbang penghasilan yang kurang  memuaskan, padahal produknya sangat banyak.
  Dan juga apa penyebab category Outerwear & Coats bisa menghasilkan total penjualan yang sangat banyak, ke depannya category ini bisa terus diperbanyak stok produknya atau bahkan menambahkan produk baru untuk terus memaksimalkan penghasilan yang didapat.
