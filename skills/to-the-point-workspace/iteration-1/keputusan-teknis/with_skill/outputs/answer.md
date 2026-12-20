**Pakai full-text search bawaan Postgres.** Untuk ~50 user internal, Elasticsearch menambah satu cluster, satu pipeline sinkronisasi, dan satu sumber kebenaran baru — semuanya biaya ops yang tidak dibayar balik oleh beban sekecil itu.

Ketidakmampuan **Postgres FTS** melakukan scoring kompleks, fuzzy matching lintas field, dan agregasi faceted di atas puluhan juta dokumen baru jadi bottleneck ketika query latency naik dan `GIN index` tidak lagi muat di memori. **Elasticsearch** mengatasinya dengan inverted index terdistribusi plus analyzer chain yang bisa dikustom — tapi harganya: data jadi *eventually consistent* terhadap Postgres, dan kamu wajib menangani reindex, mapping migration, serta kegagalan sync.

| Aspek | Postgres FTS | Elasticsearch |
|---|---|---|
| Infra tambahan | Nol | Cluster + JVM tuning + monitoring |
| Konsistensi data | Transaksional, selalu sinkron | Eventual, butuh sync pipeline |
| Kualitas relevansi | `ts_rank` dasar, cukup untuk keyword search | BM25, fuzzy, synonym, faceting |
| Skala nyaman | Ratusan ribu–beberapa juta row | Puluhan juta+ dokumen |
| Effort awal | 1 kolom `tsvector` + index | Hari–minggu |

Konkretnya: `tsvector` + `GIN index` + `websearch_to_tsquery()`, tambah `pg_trgm` kalau butuh typo-tolerance. Itu sudah menutup hampir semua kebutuhan search internal tools.

Analogi: Elasticsearch itu gudang logistik terpisah dengan sistem sortir sendiri — masuk akal kalau barangnya jutaan, tapi untuk satu rak kamu cuma perlu label yang rapi di lemari yang sudah ada.

Catatan: pindah ke Elasticsearch kalau muncul kebutuhan nyata — multi-tenant faceted search, relevance tuning per-field, atau query latency `>500ms` setelah index dioptimalkan. Migrasi nanti murah karena search biasanya terisolasi di satu layer repository.
