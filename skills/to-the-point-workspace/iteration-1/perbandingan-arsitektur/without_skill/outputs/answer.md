Bedanya: **message queue = pesan dikonsumsi lalu hilang; event streaming = pesan disimpan di log, bisa dibaca ulang berkali-kali oleh banyak consumer.**

| | Message Queue (RabbitMQ, SQS) | Event Streaming (Kafka, Redpanda, Pulsar) |
|---|---|---|
| Model | Queue, pesan di-ack lalu dihapus | Append-only log, pesan disimpan sesuai retention |
| Consumer | Satu pesan → satu worker | Satu pesan → banyak consumer group, independen |
| Replay | Tidak (pesan sudah hilang) | Ya, tinggal reset offset |
| Urutan | Lemah/tidak dijamin | Terjamin per partition |
| Routing | Kaya (exchange, topic, header, priority) | Sederhana (topic + partition key) |
| Retry/DLQ | Built-in, matang | Bikin sendiri |
| Ops | Ringan | Berat (cluster, partition, offset, monitoring) |

**Untuk sistem notifikasi: pakai message queue.**

Alasannya: notifikasi itu *task fan-out* — "kirim push ini ke device X", "kirim email ini". Yang kamu butuh adalah retry per-pesan, DLQ, delay/schedule, prioritas (OTP harus lewat duluan daripada promo), dan rate limit per channel. Itu semua bawaan RabbitMQ/SQS. Replay 7 hari ke belakang justru bahaya di notifikasi — kamu nggak mau user kebanjiran push lama.

Kafka baru masuk akal kalau:
- Event yang sama harus dikonsumsi banyak sistem sekaligus (notifikasi + analytics + audit + ML) dari satu sumber.
- Volume > ratusan ribu event/detik.
- Butuh urutan ketat per user dan replay untuk rebuild state.

Analoginya: message queue itu kurir — barang sampai, selesai, tanda terima dibuang. Event streaming itu CCTV — semua terekam, siapa pun boleh memutar ulang kapan pun.

**Rekomendasi konkret:** kalau sudah di AWS → SQS + SNS (fan-out ke email/SMS/push) + DLQ, nol ops. Kalau self-host → RabbitMQ dengan quorum queue, delayed-message plugin, dan DLQ per channel. Mulai dari situ; pindah/tambah Kafka hanya kalau nanti event notifikasi mulai dipakai sistem lain juga.
