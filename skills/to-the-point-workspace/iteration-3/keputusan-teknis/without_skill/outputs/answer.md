Pakai full-text search bawaan Postgres. 50 user internal itu nggak akan nyentuh batas Postgres sama sekali.

Alasannya:
- `tsvector` + GIN index sanggup jutaan baris dengan latency puluhan milidetik. Beban 50 user = nol.
- Elasticsearch artinya satu service baru: JVM, memory 2GB+, sinkronisasi data dari Postgres, reindex kalau drift, plus satu hal lagi yang bisa mati jam 3 pagi.
- Nggak ada masalah data basi karena search-nya di tabel yang sama, satu transaksi.

Cukup segini:

```sql
ALTER TABLE docs ADD COLUMN tsv tsvector
  GENERATED ALWAYS AS (to_tsvector('indonesian', coalesce(title,'') || ' ' || coalesce(body,''))) STORED;
CREATE INDEX docs_tsv_idx ON docs USING GIN (tsv);
-- query: WHERE tsv @@ websearch_to_tsquery('indonesian', $1)
```

Butuh typo tolerance / fuzzy? Tambah `pg_trgm` (extension bawaan), bukan Elasticsearch.

Baru pertimbangkan Elasticsearch kalau: butuh relevance tuning serius, agregasi/faceting berat, atau sudah tembus puluhan juta dokumen. Belum kejadian = belum perlu.
