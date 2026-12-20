**JWT (JSON Web Token)** adalah token berisi **klaim** (data identitas) dalam format JSON yang di-encode base64url dan **ditandatangani secara kriptografis**, sehingga server bisa memverifikasi keasliannya hanya dengan mengecek signature — tanpa menyimpan apa pun soal sesi itu. Dipakai untuk auth karena memindahkan state sesi dari server ke client.

Ketidakmampuan **session cookie klasik** melayani banyak server sekaligus adalah pemicunya: setiap request harus dicocokkan ke session store di sisi server, jadi begitu aplikasi di-scale horizontal, pilihannya cuma **sticky session** (load balancer jadi kaku) atau **shared store** seperti Redis — yang berubah jadi **bottleneck I/O sekaligus single point of failure**; tiap request bayar satu lookup jaringan. Ditambah cookie tidak lintas domain dan canggung untuk mobile/third-party API. **JWT** memutus itu dengan menaruh klaim di dalam token dan mengunci integritasnya dengan signature, sehingga validasi jadi operasi lokal `O(1)` tanpa akses database. Standarnya dibakukan di **RFC 7519 (IETF, 2015)**, lahir dari kebutuhan **OAuth 2.0** dan **OpenID Connect** akan format token yang ringkas dan aman dibawa di URL atau header.

**Tiga bagian, dipisah titik:**

- **Header** — algoritma tanda tangan (`HS256`, `RS256`) dan tipe token.
- **Payload** — klaim: `sub` (siapa), `exp` (kedaluwarsa), `iat`, `iss`, `aud`, plus data custom seperti role.
- **Signature** — hasil tanda tangan atas `header.payload` memakai secret (HMAC) atau private key (RSA/ECDSA).

```
eyJhbGciOi...  .  eyJzdWIiOiI...  .  SflKxwRJSM...
   header              payload           signature

Login ──▶ Server tanda tangani JWT ──▶ Client simpan
Request + Authorization: Bearer <jwt> ──▶ Server cek signature + exp ──▶ lolos
```

| Aspek | Session server-side | JWT |
|---|---|---|
| Lokasi state | Server (DB/Redis) | Di dalam token (client) |
| Biaya validasi | Lookup jaringan per request | Verifikasi signature lokal |
| Scale horizontal | Butuh shared store | Stateless, bebas |
| Pencabutan akses | Instan, hapus 1 baris | Sulit — token valid sampai `exp` |

Analogi: session itu daftar tamu di meja resepsionis — satpam harus menelepon resepsionis tiap kali kamu lewat. JWT itu **gelang festival berhologram**: satpam cukup melihat hologramnya untuk tahu itu asli, tidak perlu menelepon siapa pun.

Catatan: payload hanya **di-encode, bukan dienkripsi** — siapa pun bisa membacanya, jangan taruh data sensitif. Dan karena pencabutan itu kelemahan hakikatnya, polanya adalah **access token berumur pendek (5–15 menit) + refresh token** yang disimpan dan bisa dicabut di server.
