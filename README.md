# Tugas Besar Sistem Basis Data – Kelompok 8

Naya Smara Labina · Hikam Putera Perdana · Zaidan Ahmad Haidar
Database: MySQL 8.4 (InnoDB), studi kasus e-commerce Olist.

## Cara menjalankan

1. Taruh 8 CSV dataset Olist (Kaggle) di `C:/sbd/archive/`.
2. Buka klien: `mysql --local-infile=1 -u root -p`
3. Jalankan berurutan:

```sql
SOURCE olist_db.sql;
SOURCE schema.sql;
SOURCE migrasi.sql;
SOURCE generator.sql;
```

## Hasil yang diharapkan

```sql
SELECT COUNT(*) FROM olist_sbd.orders;   -- 1093851
```
