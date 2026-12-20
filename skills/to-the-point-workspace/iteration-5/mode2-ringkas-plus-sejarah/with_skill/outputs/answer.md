**JWT (JSON Web Token) memindahkan bukti identitas dari memori server ke tangan client: dulu server yang mengingat siapa kamu, sekarang client membawa sendiri "kartu identitas" bertanda tangan digital — server cukup memverifikasi tanda tangannya, tanpa menyimpan apa pun.**

### Kenapa JWT lahir

**Session-based auth** (cara lama, masih dominan sampai ~2010): saat login, server membuat **session ID** — string acak tanpa makna — lalu menyimpan data aslinya (user id, role, kapan expired) di memorinya sendiri. Client cuma membawa ID itu di cookie.

Itu **pilihan sadar**, bukan kelalaian: waktu itu satu aplikasi web = satu server, dan menyimpan state di RAM adalah yang tercepat sekaligus teraman — ID yang dicuri tidak berarti apa-apa karena artinya cuma ada di server.

**Karena** datanya menempel di satu mesin, auth jadi tidak bisa diskalakan menyamping. Akibat nyatanya: begitu trafik naik dan kamu pasang 3 server di belakang load balancer, user login di server A lalu request berikutnya mendarat di server B — dan **ter-logout acak**. Tambalannya dua, dua-duanya berongkos: *sticky session* (ikat user ke satu server; hilang semua begitu server itu restart atau di-deploy), atau simpan sesi di Redis terpusat (tiap request bayar satu *round-trip* jaringan ekstra, dan kalau Redis mati semua orang logout serentak).

**JWT** memutus itu dengan memindahkan datanya ke dalam token dan menguncinya dengan **tanda tangan digital**. Verifikasi jadi operasi lokal: server menghitung ulang tanda tangan pakai *secret* miliknya sendiri — cocok berarti isinya asli dan belum diubah. Tidak perlu bertanya ke database mana pun, jadi server mana pun bisa melayani request mana pun.

### Anatominya — 3 bagian dipisah titik

```
eyJhbGciOi...  .  eyJzdWIiOiI...  .  SflKxwRJSM...
   header              payload           signature
   algoritma           data user         kunci pengaman
   tanda tangan        (id, role, exp)   = hash(header+payload+secret)
```

Dua hal yang wajib diingat: payload **hanya di-encode Base64, bukan dienkripsi** — siapa pun yang memegang token bisa membacanya, jadi jangan taruh password atau data sensitif di sana. Yang mengamankannya adalah **signature**: ubah satu huruf di payload, hash-nya tidak cocok lagi, token ditolak.

### Alurnya

```
Login:    Client → POST /login → Server verifikasi password
                                      │ tanda tangani payload
          Client ← token ←────────────┘  (server TIDAK menyimpan apa pun)

Request:  Client → GET /orders + "Authorization: Bearer <token>"
                   Server hitung ulang signature → cocok? → lanjut
                   (nol query ke DB, nol query ke Redis)
```

| Aspek | Session | JWT |
|---|---|---|
| Tempat state | server (RAM/Redis) | di dalam token, di client |
| Biaya validasi | 1 lookup per request | hitung hash lokal |
| Tambah server baru | perlu sticky/Redis | langsung jalan |
| Cabut akses | hapus 1 baris, instan | **tidak bisa** sampai `exp` lewat |

**Analogi:** session ID itu nomor antrean — angkanya tidak berarti apa-apa, petugas harus mengecek buku catatan di meja resepsionis. JWT itu KTP ber-hologram: tiap petugas bisa memastikan keasliannya sendiri di tempat, tanpa menelepon kantor pusat.

**Konsekuensi yang paling sering menggigit:** karena server tidak menyimpan apa pun, dia juga tidak punya tombol untuk membatalkan token — user yang kamu banned tetap bisa masuk sampai token-nya kedaluwarsa. Pola standarnya: *access token* berumur pendek (5–15 menit) + *refresh token* berumur panjang yang **disimpan di database** dan bisa dicabut.
