**Untuk sistem notifikasi, pakai message queue** (RabbitMQ / SQS / Redis Stream) — kecuali kamu butuh memutar ulang kiriman lama atau ada beberapa tim yang mau membaca event yang sama.

Pergeserannya: catatan "sudah sampai mana" pindah dari broker ke consumer. **Message queue** dirancang untuk **membagi pekerjaan**: satu pesan = satu tugas, dan begitu worker melapor "sudah saya kerjakan" (*ack*), pesannya dihapus dari broker. Karena dihapus, broker nyaris tidak menyimpan apa pun — murah dan simpel — tapi pesannya hilang permanen. Akibatnya, kalau worker kamu salah render template dan 50 ribu push terkirim kosong, tidak ada yang bisa diputar ulang; dan kalau besok tim analytics mau menghitung notif terkirim, kamu harus menerbitkan salinan event ke antrean kedua. **Event streaming** (Kafka / Redpanda) memutus itu dengan menyimpan pesan sebagai **log append-only** — catatan yang hanya bisa ditambah, tidak dihapus saat dibaca — dan tiap consumer memegang **offset**-nya sendiri (penanda "saya sudah baca sampai baris ke-berapa"), jadi bisa mundur dan membaca ulang.

| Aspek | Message Queue | Event Streaming |
|---|---|---|
| Pesan setelah dibaca | Dihapus | Tetap ada sampai retention habis (mis. 7 hari) |
| Yang ingat posisi | Broker | Consumer (offset) |
| Konsumen data yang sama | Perlu antrean/fanout terpisah | Semua baca log yang sama, independen |
| Replay / audit | Tidak ada | Reset offset, baca ulang |
| Retry per pesan | Native (nack, DLQ) | Harus kamu bangun sendiri |
| Ops | Satu container, selesai | Cluster + partisi + monitoring lag |

```
Produser → [Queue] → Worker ──ack──▶ pesan lenyap
Produser → [Log  ] → Worker A (offset 120)
                   → Worker B (offset 95)  ← boleh ketinggalan, boleh mundur
```

**Ambang keputusan:** retry per-pesan + DLQ (*dead letter queue*, tempat buangan pesan yang gagal terus) adalah kebutuhan utama notifikasi → queue. Begitu muncul kata "replay", "audit trail", atau consumer ketiga → baru Kafka.

Analoginya: queue itu loket antrean — nomor dipanggil, kertasnya dibuang. Streaming itu buku catatan bersama — tiap pembaca menaruh pembatas bukunya sendiri, dan halaman lama tetap bisa dibuka.

Catatan: kalau sudah pakai Postgres, antrean pakai tabel + `SELECT ... FOR UPDATE SKIP LOCKED` sanggup menampung puluhan ribu notif/menit tanpa menambah infra baru.
