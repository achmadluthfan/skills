**Message queue = antrian pekerjaan (pesan hilang begitu di-ack); event streaming platform = log append-only yang bisa diputar ulang oleh banyak consumer independen.** Untuk sistem notifikasi, default-nya **message queue** — kecuali kamu butuh replay atau event yang sama dikonsumsi banyak tim.

Ketidakmampuan message queue menyimpan pesan setelah dikonsumsi bikin satu bug di worker = notifikasi hilang permanen; streaming platform menahan pesan berdasarkan **retention time**, bukan berdasarkan sudah-dikonsumsi-atau-belum.

| Aspek | Message Queue (RabbitMQ, SQS) | Event Streaming (Kafka, Redpanda) |
|---|---|---|
| Model baca | Destructive read | Baca via **offset**, data tetap |
| Setelah dikonsumsi | Dihapus | Tetap ada sampai retention habis |
| Replay | Tidak (andalkan DLQ) | Ya, cukup reset offset |
| Multi-consumer | Perlu fanout/queue terpisah | Native, tiap consumer group punya offset |
| Routing per-pesan | Kuat: routing key, priority, delay | Lemah: cuma partisi + filter di consumer |
| Throughput | Puluhan ribu msg/s | Jutaan msg/s |
| Beban ops | Ringan | Berat (partisi, retention, rebalancing) |

```
MQ:     Producer ──▶ [antrian] ──▶ Worker      (ack ⇒ pesan dihapus)

Stream: Producer ──▶ [log 0..N] ──▶ Consumer A (offset 42)
                               └──▶ Consumer B (offset 7) ◀── bisa mundur
```

**Ambang keputusannya:** push/email/SMS dengan retry, priority, dan delayed delivery → **message queue**. Event yang sama juga dipakai analytics/audit/ML, atau kamu butuh memutar ulang 7 hari terakhir setelah incident → **streaming**.

Analogi: message queue seperti loket antrian — nomor dipanggil, kertasnya dibuang. Streaming seperti rekaman CCTV: tiap divisi menonton dari menit yang dia mau, rekamannya tetap utuh.
