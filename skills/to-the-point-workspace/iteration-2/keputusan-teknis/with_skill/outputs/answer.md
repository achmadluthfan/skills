**Pakai full-text search bawaan Postgres.** Untuk ~50 user internal, Elasticsearch cuma menambah satu service, satu pipeline sync, dan satu sumber kegagalan baru — tanpa beban yang benar-benar menuntutnya.

Yang sudah kamu dapat gratis di Postgres:
- **`tsvector` + GIN index** — query puluhan milidetik sampai jutaan baris; 50 user ≈ beban nol.
- **Join langsung** ke tabel lain (filter tenant, status, tanggal) tanpa denormalisasi dokumen.
- **Konsistensi transaksional** — hasil search selalu sinkron dengan data, karena sumbernya satu.
- **`pg_trgm`** untuk fuzzy/typo, **`unaccent`** untuk normalisasi, `ts_rank` untuk ranking dasar.

```sql
ALTER TABLE docs ADD COLUMN fts tsvector
  GENERATED ALWAYS AS (to_tsvector('indonesian', title || ' ' || body)) STORED;
CREATE INDEX docs_fts_idx ON docs USING GIN (fts);

SELECT * FROM docs WHERE fts @@ websearch_to_tsquery('indonesian', 'laporan keuangan');
```

| Aspek | Postgres FTS | Elasticsearch |
|---|---|---|
| Komponen ops | 0 tambahan | +cluster, +JVM tuning, +monitoring |
| Sinkronisasi data | Tidak ada (satu DB) | CDC/reindex, selalu bisa basi |
| Filter + join relasional | Native | Denormalisasi manual |
| Relevance tuning | Dasar (`ts_rank`, bobot A–D) | BM25 penuh, analyzer, synonym |
| Skala nyaman | ~juta dokumen | puluhan juta+ |
| Faceting/agregasi berat | Lemah | Kuat |

**Ambang pindah ke Elasticsearch:** >10 juta dokumen, relevance tuning serius (synonym, boosting per field), faceted search agregat berat, atau search lintas banyak sumber data. Selama belum kena salah satunya, migrasi nanti tetap murah — skemanya tidak terkunci.

Analogi: menaruh Elasticsearch di internal tools 50 user itu seperti menyewa forklift untuk memindahkan galon air — alatnya benar untuk gudang, salah untuk dapur, dan kamu tetap harus merawatnya tiap hari.
