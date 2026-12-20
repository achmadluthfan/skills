**Untuk sistem notifikasi: pakai message queue.** Event streaming baru masuk akal kalau notifikasi cuma salah satu dari banyak konsumer atas event yang sama.

**Beda intinya satu hal: siapa yang pegang posisi baca, dan apa pesan hilang setelah dibaca.**

- **Message queue** (RabbitMQ, SQS, Redis Streams sederhana): broker yang pegang state. Pesan masuk antrian → satu consumer ambil → ack → **pesan hilang**. Modelnya *pembagian kerja*: 10 worker = tiap pesan dikerjakan satu worker. Retry, dead-letter queue, delay/schedule, priority itu fitur bawaan.
- **Event streaming** (Kafka, Pulsar, Kinesis): log append-only yang disimpan (misal 7 hari). Consumer pegang **offset** sendiri, baca tanpa menghapus. Modelnya *siaran*: 5 tim bisa baca event `order.paid` yang sama untuk tujuan beda, dan bisa **replay** dari awal.

| | Message Queue | Event Streaming |
|---|---|---|
| Nasib pesan | Hilang setelah ack | Tersimpan, bisa dibaca ulang |
| Konsumer | Rebutan (satu pesan satu worker) | Independen, masing-masing punya offset |
| Replay | Tidak (kecuali ambil dari DLQ) | Ya, ini jualan utamanya |
| Urutan | Lemah / per-queue | Terjamin per partisi |
| Retry per pesan | Native | Harus dibangun sendiri (retry topic, DLQ manual) |
| Ops | Ringan | Berat (partisi, consumer group, retensi, rebalance) |

**Analogi:** MQ = antrean tiket di bank, nomor yang dipanggil selesai lalu dibuang. Streaming = rekaman CCTV, siapa pun boleh menonton kapan pun, dari menit berapa pun.

**Kenapa notifikasi condong ke MQ:** kerjaannya "kirim email/push ini, sekali, dan kalau gagal coba lagi". Itu **task distribution**, bukan distribusi data. Dan yang paling sakit kalau salah pilih: **retry + DLQ + delayed delivery** gratis di MQ, tapi di Kafka kamu bakal nulis sendiri retry-topic berjenjang dan pusing kalau satu pesan macet (head-of-line blocking di partisi).

**Pilih Kafka kalau** minimal satu ini benar:
- Event yang sama dikonsumsi banyak sistem (notif + analytics + audit + billing).
- Butuh replay: "kirim ulang semua notif yang gagal 3 hari lalu" / backfill saat deploy consumer baru.
- Volume ratusan ribu event/detik.
- Urutan per-user wajib ketat (partisi by `user_id`).

**Rekomendasi default:** SQS/RabbitMQ + satu queue per channel (email, push, SMS) + DLQ. Kalau nanti ternyata butuh fan-out ke banyak konsumer, Kafka ditaruh di depan sebagai event bus, dan notifikasi tetap jalan di MQ sebagai consumer-nya. Pola ini umum, jadi mulai dari MQ bukan keputusan yang bikin kamu terjebak.
