Untuk sistem notifikasi, **message queue** (RabbitMQ/SQS) adalah default yang benar — notifikasi itu *task* sekali kirim, bukan *fakta* yang perlu disimpan dan diputar ulang. Perbedaan hakikinya: di message queue pesan **habis setelah di-ack** (destructive consume, satu pesan satu pekerja); di event streaming (Kafka/Pulsar/Kinesis) pesan ditulis ke **log append-only** yang persisten, dan tiap consumer maju lewat **offset**-nya sendiri.

Ketidakmampuan **message queue** mempertahankan pesan setelah dikonsumsi membuat setiap consumer baru mulai dari kondisi buta — tidak ada cara memutar ulang histori untuk backfill, audit, atau debugging "kenapa user ini dapat notif itu", dan menambah consumer baru berarti menduplikasi routing di producer. **Event streaming** memutus itu dengan memisahkan *retensi* dari *konsumsi*: log disimpan berdasarkan waktu/ukuran, bukan berdasarkan siapa yang sudah membaca, sehingga N consumer independen membaca stream yang sama tanpa producer tahu-menahu.

| Aspek | Message Queue | Event Streaming |
|---|---|---|
| Unit utama | Task / perintah ("kirim email ini") | Event / fakta ("user X checkout") |
| Nasib pesan | Hilang setelah ack | Tersimpan sesuai retensi, bisa di-replay |
| Model consumer | Competing consumers, 1 pesan 1 worker | Tiap consumer group punya offset sendiri |
| Retry & DLQ | Bawaan, per-pesan, matang | Harus dibangun sendiri (retry topic, DLQ topic) |
| Urutan | Lemah saat paralel | Terjamin per-partition |
| Ops overhead | Ringan (SQS ~nol) | Berat (broker, partition, consumer lag) |
| Cocok untuk | Fan-out delivery: push, email, SMS | Event bus lintas domain, analytics, audit |

**Analogi:** message queue seperti antrean loket — nomor dipanggil, dilayani, kertasnya dibuang. Event streaming seperti rekaman CCTV — siapa pun boleh menonton, dari menit mana pun, berkali-kali.

Catatan: kalau event yang memicu notifikasi juga dibutuhkan tim lain (analytics, billing, audit trail), pola yang menang adalah **hybrid** — Kafka sebagai event bus, lalu satu consumer menurunkannya ke queue untuk delivery, supaya retry/DLQ per-penerima tetap gampang.
