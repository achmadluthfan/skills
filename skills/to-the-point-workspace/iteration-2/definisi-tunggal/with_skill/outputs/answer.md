**Idempotency** = request identik yang dikirim berkali-kali meninggalkan **state server akhir yang sama** seperti dikirim sekali. Yang dijamin identik adalah *efeknya*, bukan response body-nya — `DELETE` kedua boleh balas `404`.

- **Bukan soal jumlah eksekusi**, tapi soal hasil akhir. Server boleh memproses ulang asal state-nya tidak bergeser.
- **Properti desain endpoint**, bukan fitur framework. `POST /transfer` tetap non-idempoten meski dipasang retry logic.
- **Alasan utamanya: retry aman.** Client yang kena timeout tidak tahu apakah request pertama sudah diproses; tanpa idempotency, retry berisiko **double charge**.
- **Safe ≠ idempoten.** `GET` safe (tidak mengubah state) sekaligus idempoten; `DELETE` idempoten tapi tidak safe.

| Method | Idempoten? | Alasan |
|---|---|---|
| `GET`, `HEAD` | Ya | Tidak menyentuh state |
| `PUT` | Ya | Menimpa dengan nilai absolut |
| `DELETE` | Ya | Panggilan ke-2 sudah "tidak ada" |
| `POST` | Tidak | Tiap panggilan bikin resource baru |
| `PATCH` | Tergantung | `{"stok": 5}` ya; `{"stok": "+1"}` tidak |

Untuk `POST`, polanya **idempotency key**: client mengirim UUID di header, server menyimpan hasil eksekusi pertama dan mengembalikan hasil tersimpan untuk key yang sudah pernah dipakai.

```
Client ──POST + Idempotency-Key──▶ Server ──▶ simpan hasil utk Key
   ▲                                             │
   └──── timeout, retry dgn Key sama ────────────┘ ▶ balas hasil tersimpan,
                                                     tidak eksekusi ulang
```

Analogi: tombol lift. Dipencet sepuluh kali, lift tetap dipanggil sekali — beda dengan tombol "tambah ke keranjang" yang menumpuk tiap pencetan.
