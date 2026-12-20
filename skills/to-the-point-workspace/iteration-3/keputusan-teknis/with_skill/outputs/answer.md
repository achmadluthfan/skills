**Pakai full-text search bawaan Postgres.** 50 user internal tidak akan menyentuh batas Postgres, dan Elasticsearch menambah satu cluster, satu pipeline sinkronisasi, dan satu sumber data yang bisa basi — ongkos operasional yang tidak dibayar balik oleh beban sekecil itu.

**Kenapa cukup:** indeks teks Postgres (`GIN` di atas kolom `tsvector`) ikut aturan transaksi database, jadi begitu baris di-commit, hasil pencarian langsung ikut berubah — tidak ada jendela "data sudah diupdate tapi search masih versi lama" seperti pada ES yang indeksnya hidup di proses terpisah. Untuk ratusan ribu baris, latency-nya puluhan milidetik.

```sql
ALTER TABLE docs ADD COLUMN tsv tsvector
  GENERATED ALWAYS AS (to_tsvector('simple', title || ' ' || body)) STORED;
CREATE INDEX docs_tsv_idx ON docs USING GIN (tsv);

SELECT id, title FROM docs
WHERE tsv @@ websearch_to_tsquery('simple', 'laporan gudang');
```

Typo tolerance belum ada di atas? Tambah ekstensi `pg_trgm` (`CREATE EXTENSION pg_trgm`) — bukan service baru, cuma satu baris.

| Aspek | Postgres FTS | Elasticsearch |
|---|---|---|
| Infra tambahan | nol | cluster + sync job |
| Konsistensi data | transaksional, instan | eventual, bisa drift |
| Ranking | `ts_rank`, sederhana | BM25, tuning kaya |
| Typo / sinonim | perlu `pg_trgm`, terbatas | bawaan, matang |
| Faceting & agregasi | lambat di dataset besar | kekuatan utamanya |
| Skala nyaman | ~jutaan baris | puluhan juta+ |

**Ambang pindah ke ES:** dokumen tembus beberapa juta, atau search jadi fitur utama produk (faceting, sinonim, autocomplete serius), atau latency tetap >300ms setelah index dan query di-tuning. Sebelum itu, pindah = menambah pager duty tanpa menambah kemampuan.

Elasticsearch itu gudang arsip sewaan dengan petugas sendiri: masuk akal kalau arsipmu jutaan berkas. Untuk satu lemari kantor, kamu cuma bayar ongkos antar-jemput dan menanggung risiko isi lemari beda dengan isi gudang.
