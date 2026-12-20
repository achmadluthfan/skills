Pakai full-text search bawaan Postgres. 50 user internal tidak akan menyentuh batasnya.

Alasan:
- `tsvector` + GIN index sanggup melayani jutaan baris dengan latensi puluhan ms di beban segitu.
- Elasticsearch menambah satu service, satu proses sync data, satu sumber data basi, dan satu hal lagi yang bisa mati jam 3 pagi — semua demi performa yang tidak kamu butuhkan.
- Search di Postgres = satu query JOIN dengan tabel lain. Di ES kamu harus gabungin hasil di aplikasi.

Implementasi minimal:
```sql
ALTER TABLE docs ADD COLUMN ts tsvector
  GENERATED ALWAYS AS (to_tsvector('indonesian', title || ' ' || body)) STORED;
CREATE INDEX ON docs USING GIN(ts);
-- query
SELECT * FROM docs WHERE ts @@ websearch_to_tsquery('indonesian', $1);
```
Butuh typo tolerance / ranking lebih pintar? `pg_trgm` dulu, bukan Elasticsearch.

Pindah ke ES baru masuk akal kalau: >10 juta dokumen dengan query kompleks, butuh faceted search/aggregation berat, atau fuzzy matching serius — dan kamu sudah ukur Postgres-nya memang kedodoran.
