Untuk sistem notifikasi, **message queue** (RabbitMQ/SQS) hampir selalu jawabannya — kirim notif itu *pekerjaan sekali jalan*, bukan aliran kejadian yang perlu dibaca ulang banyak pihak.

Beda intinya cuma satu, sisanya turunan: **siapa yang memegang penanda baca, dan apakah pesan tetap ada setelah dibaca.**

- **Message queue** dirancang untuk **membagi kerja**. Satu pesan = satu tugas, dan broker yang mencatat siapa sedang mengerjakan apa. Begitu worker melapor "sudah saya kerjakan" (*ack*), pesannya dihapus. Karena broker memegang state per-pesan, dia bisa kasih kamu retry otomatis, prioritas, delay, dan *dead-letter queue* (tempat buangan pesan yang gagal terus) — persis yang dibutuhkan saat push FCM timeout. Konsekuensinya: pesan yang sudah di-ack hilang permanen, jadi tidak ada "putar ulang kemarin".
- **Event streaming platform** (Kafka) dirancang untuk **jadi catatan kejadian yang tahan lama**. Pesan ditulis ke log berurutan dan tetap ada sampai masa simpan habis; konsumer menyimpan *offset*-nya sendiri — penanda "aku sudah baca sampai baris ke-N". Karena log-nya awet dan penandanya milik konsumer, banyak tim bisa membaca aliran yang sama tanpa saling ganggu, dan konsumer baru bisa membaca dari awal. Harganya: tidak ada ack/retry per pesan — satu pesan gagal, kamu sendiri yang urus offset-nya.

| Aspek | Message Queue | Event Streaming |
|---|---|---|
| Nasib pesan | Hilang setelah *ack* | Tersimpan sampai retensi habis |
| Pemegang posisi baca | Broker | Konsumer (*offset*) |
| Konsumer per pesan | Satu yang menang | Semua, independen |
| Retry & dead-letter | Bawaan | Bikin sendiri |
| Replay | Tidak bisa | Bisa |
| Skala paralel | Tambah worker | Terbatas jumlah partisi |

**Ambang keputusan:** butuh retry + dead-letter per notifikasi → queue. Baru pindah ke streaming kalau event yang sama (`order.paid`) harus dikonsumsi notif, analytics, dan audit sekaligus — dan masing-masing maunya baca dengan kecepatannya sendiri.

Analogi: queue itu papan tugas dapur — tiket diambil satu koki, selesai, dibuang. Streaming itu buku catatan transaksi — semua orang boleh membacanya, masing-masing menaruh pembatas halamannya sendiri, dan isinya tidak hilang setelah dibaca.
