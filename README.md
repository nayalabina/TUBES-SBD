# Tugas Besar Sistem Basis Data – Kelompok 8

Naya Smara Labina · Hikam Putera Perdana · Zaidan Ahmad Haidar
Database: MySQL 8.4 (InnoDB), studi kasus e-commerce Olist.

## Cara menjalankan

1. Unduh dataset Olist dari Kaggle (*Brazilian E-Commerce Public Dataset by Olist*) dan taruh
   8 file berikut di `C:/sbd/archive/` (`olist_geolocation_dataset.csv` tidak dipakai):
   `olist_customers_dataset.csv`, `olist_sellers_dataset.csv`, `olist_products_dataset.csv`,
   `product_category_name_translation.csv`, `olist_orders_dataset.csv`,
   `olist_order_items_dataset.csv`, `olist_order_payments_dataset.csv`,
   `olist_order_reviews_dataset.csv`
2. Buka terminal **di dalam folder repositori**, lalu masuk ke klien:
   `mysql --local-infile=1 -u root -p`
3. Jalankan berurutan:

```sql
SOURCE olist_db.sql;
SOURCE schema.sql;
SOURCE migrasi.sql;
SOURCE generator.sql;
```

Catatan:
- `schema.sql` menghapus dan membuat ulang `olist_sbd`, jadi seluruh data lamanya hilang.
- `generator.sql` sengaja menolak dijalankan dua kali. Kalau `orders` sudah besar, ulangi dari `schema.sql`.
- Di macOS/Linux, ganti `C:/sbd/archive` di `olist_db.sql` dengan lokasi CSV.

## Hasil yang diharapkan

Setelah `olist_db.sql`: `customers` 99.441, `orders` 99.441, `order_items` 112.650.

Setelah `generator.sql`:

```sql
SELECT COUNT(*) FROM olist_sbd.orders;   -- 1093851
```
