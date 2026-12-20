**Idempotency = mengirim request yang sama 1x atau 10x meninggalkan state server yang sama persis.** Jaminan itu memindahkan beban "jangan sampai dobel" dari client ke server: dulu client yang harus takut retry setelah koneksi putus, sekarang server yang menjamin retry itu aman — jadi timeout jaringan berhenti jadi bencana.

Kasus nyatanya: client kirim `POST /payments`, koneksi putus sebelum response sampai. Client **tidak tahu** uangnya sudah kepotong atau belum. Kalau endpoint-nya idempotent, dia tinggal kirim ulang tanpa risiko double-charge.

**Yang sering salah paham:**

- **Idempotent ≠ tidak mengubah apa-apa.** `DELETE /users/7` mengubah state di panggilan pertama; panggilan kedua dan ketiga tidak mengubah apa pun lagi. Hasil akhirnya tetap "user 7 hilang" — itu sudah idempotent.
- **Idempotent ≠ safe.** *Safe* artinya tidak menyentuh state sama sekali (`GET`). Semua yang safe pasti idempotent, tidak sebaliknya.
- **Yang dijamin state, bukan response.** `DELETE` kedua boleh balas `404` padahal yang pertama `200` — status code-nya beda, state-nya tetap sama.
- **`POST` dibuat tidak idempotent by default** karena tugasnya memang "buat resource baru" — tiap call wajib menghasilkan ID baru. Cara menjinakkannya: **Idempotency-Key**, yaitu client membuat UUID sendiri dan mengirimnya di header; server menyimpan `key → response` di awal, dan request dengan key yang sama dilayani dari simpanan itu, bukan dieksekusi ulang.

| Method | Safe | Idempotent | Sebabnya |
|---|---|---|---|
| `GET` / `HEAD` | ya | ya | cuma membaca |
| `PUT` | tidak | ya | menimpa penuh — menulis nilai sama berulang hasilnya sama |
| `DELETE` | tidak | ya | yang sudah hilang tidak bisa lebih hilang |
| `POST` | tidak | tidak | tiap call bikin baris baru |
| `PATCH` | tidak | tergantung | `{"status":"paid"}` ya; `{"saldo":"+10"}` tidak |

**Ambang keputusan:** butuh Idempotency-Key hanya kalau efeknya tidak bisa dibatalkan (uang, email terkirim, stok berkurang). Untuk `PUT`/`DELETE` biasa, sifat method-nya sudah cukup.

Analogi: tombol lift — dipencet 10 kali, lift tetap datang sekali. Lawannya mesin ATM: tiap kali tombol "tarik 100rb" ditekan, uangnya keluar lagi.
