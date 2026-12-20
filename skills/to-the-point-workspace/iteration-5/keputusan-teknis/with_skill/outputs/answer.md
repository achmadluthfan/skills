**Pakai full-text search bawaan Postgres.** Dengan 50 user internal, Elasticsearch memindahkan pencarian dari satu database ke dua sistem yang datanya harus disinkronkan — dan ongkos sinkronisasi itu dibayar tiap hari, sementara manfaatnya (skala ratusan juta dokumen) tidak pernah kamu pakai.

Elasticsearch bukan jelek — dia **dirancang untuk relevansi dan skala horizontal di dataset besar**. Konsekuensinya dia menyimpan **salinan** datamu sendiri. Karena salinan, kamu wajib bikin pipeline sync (CDC, cron, atau dual-write), dan tiap kegagalan sync berarti hasil pencarian menampilkan data yang sudah dihapus atau tidak menampilkan data yang baru dibuat — plus satu service lagi yang harus di-backup, di-upgrade, dan dibangunkan jam 3 pagi.

Postgres cukup 3 baris:

```sql
ALTER TABLE docs ADD COLUMN fts tsvector
  GENERATED ALWAYS AS (to_tsvector('indonesian', title || ' ' || body)) STORED;
CREATE INDEX docs_fts_idx ON docs USING GIN (fts);

SELECT * FROM docs WHERE fts @@ websearch_to_tsquery('indonesian', $1)
ORDER BY ts_rank(fts, websearch_to_tsquery('indonesian', $1)) DESC LIMIT 20;
```

`GENERATED ... STORED` artinya kolom indeks ikut ter-update otomatis tiap row berubah — **tidak ada sync yang bisa gagal**. Butuh toleransi typo? Tambah `pg_trgm`, sudah ada di Postgres.

| Aspek | Postgres FTS | Elasticsearch |
|---|---|---|
| Infra tambahan | tidak ada | 1 cluster + sync pipeline |
| Konsistensi data | transaksional, selalu akurat | eventual, bisa basi |
| Join ke tabel lain | SQL biasa | harus denormalisasi dulu |
| Relevansi lanjutan | dasar (`ts_rank`) | kuat (BM25, faceting, synonym) |
| Nyaman sampai | ~1–5 juta dokumen | ratusan juta |

**Ambang pindah ke ES:** query masih >500 ms setelah GIN index terpasang, dokumen tembus jutaan, atau produk butuh faceting/synonym/fuzzy ranking serius. Di bawah itu, ES cuma menambah satu benda yang bisa rusak.

Analoginya: Postgres FTS seperti indeks di belakang buku — nempel di bukunya, tidak mungkin ketinggalan versi. Elasticsearch seperti katalog kartu di ruangan sebelah: jauh lebih canggih untuk perpustakaan nasional, tapi untuk rak 50 buku kamu cuma menambah kerjaan menyalin ulang tiap ada buku baru.
