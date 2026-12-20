Bedanya: **pesan pindah dari "barang sekali pakai" jadi "catatan yang disimpan"** — di **message queue** pesan dihapus begitu satu worker melapor selesai (*ack*), di **event streaming** pesan ditulis ke log yang awet dan setiap pembaca punya penanda posisinya sendiri (*offset*), supaya banyak sistem bisa membaca kejadian yang sama dan bisa mengulang dari masa lalu. Untuk sistem notifikasi: **pakai message queue.**

Kenapa queue tidak bisa diulang atau dibaca ulang oleh consumer lain? Bukan kelalaian — queue **dirancang untuk membagi pekerjaan**, dan cara paling murah memastikan satu kerjaan tidak dikerjakan dua kali adalah menghapusnya setelah selesai. Akibatnya kalau besok kamu mau menghitung "berapa notif dibuka minggu lalu", datanya sudah tidak ada. Streaming menukar itu: pesan tidak dihapus saat dibaca, jadi tim analytics bisa ikut membaca aliran yang sama tanpa mengganggu worker pengirim notif — ongkosnya kamu mengelola disk, retensi, dan partisi.

| Aspek | Message Queue (RabbitMQ, SQS) | Event Streaming (Kafka, Kinesis) |
|---|---|---|
| Nasib pesan | Hilang setelah *ack* | Tersimpan sampai retensi habis |
| Model baca | Rebutan — 1 pesan, 1 worker | Siaran — tiap consumer punya offset |
| Replay | Tidak bisa | Bisa, mundur ke offset mana pun |
| Urutan | Lemah saat worker ditambah | Terjaga per partisi |
| Throughput | Puluhan ribu/detik | Jutaan/detik |
| Ops | Nyalakan, lupakan | Perlu tuning & monitoring |

```
Queue:     API → [antre] → Worker ambil → kirim push → pesan dihapus
Streaming: API → [log ...............] ← Worker notif (offset 500)
                                       ← Analytics   (offset 120)
```

**Ambang keputusan:** satu consumer, kerjaan habis sekali kirim, < ~10rb pesan/detik → queue. Butuh replay, banyak consumer independen, atau event-nya jadi sumber kebenaran → streaming.

Analogi: queue seperti tumpukan tiket antrean di dapur — tiket dicabut, masakan jalan, tiket dibuang. Streaming seperti buku catatan pesanan yang tidak pernah disobek: koki, kasir, dan auditor membaca halaman yang sama dengan pembatas buku masing-masing.

Catatan: kalau notifikasi kamu nanti jadi pemicu banyak hal lain (notif, audit, rekomendasi dari satu event yang sama), itu sinyal pindah ke streaming — bukan volume.
