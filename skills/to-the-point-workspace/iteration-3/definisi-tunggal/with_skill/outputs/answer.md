**Idempotency = operasi yang dipanggil berapa kali pun menghasilkan state server yang sama seperti dipanggil sekali.** Yang diukur **state akhirnya**, bukan response body-nya.

- **Gunanya: retry jadi aman.** Klien yang kena timeout tidak pernah tahu requestnya sampai atau tidak — kalau operasinya idempoten, dia tinggal kirim ulang tanpa risiko dobel.
- **Response boleh beda.** `DELETE /users/7` pertama balas `204`, kedua balas `404` — tetap idempoten, karena setelah keduanya user 7 sama-sama tidak ada.
- **POST sengaja tidak idempoten**, karena tugasnya membuat resource baru tiap dipanggil. Retry di endpoint pembayaran = kena charge dua kali.
- **Idempotency key** menambal itu: klien mengirim header `Idempotency-Key: <uuid>`, server menyimpan hasil eksekusi pertama dan memetakannya ke key tersebut; request dengan key sama tidak dieksekusi ulang, hasil lamanya langsung dikembalikan.
- **Idempoten ≠ safe.** *Safe* artinya tidak mengubah apa pun sama sekali (`GET`). `PUT` mengubah data, tapi tetap idempoten.

| Method | Idempoten? | Sebabnya |
|---|---|---|
| GET | Ya | cuma membaca |
| PUT | Ya | menimpa penuh dengan nilai yang sama |
| DELETE | Ya | setelah terhapus, hapus lagi tidak mengubah apa-apa |
| POST | Tidak | tiap panggilan membuat baris baru |
| PATCH | Tergantung | `{"status":"paid"}` idempoten; `{"saldo":"+10"}` tidak |

```
Client ──POST /payments (Key: abc)──▶ Server: charge, simpan hasil untuk key abc
       ◀──── response hilang (timeout) ────
Client ──POST /payments (Key: abc)──▶ Server: key abc sudah ada
                                      → kembalikan hasil lama, TIDAK charge lagi
```

**Analogi:** tombol lift — dipencet sekali atau sepuluh kali, lift tetap datang satu kali. Lawannya mesin tiket antrean: tiap tekan keluar nomor baru, itulah `POST`.

Catatan: idempoten tidak otomatis aman dari *race* — dua request ber-key sama yang datang bersamaan tetap butuh unique constraint atau lock di database.
