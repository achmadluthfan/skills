# JWT (JSON Web Token)

**Intinya:** JWT adalah token berisi data (siapa kamu, sampai kapan berlaku) yang **ditandatangani secara kriptografis**, sehingga server bisa memverifikasi keasliannya **tanpa perlu menyimpan apa pun di database**. Itulah alasan utama ia dipakai untuk auth: autentikasi jadi *stateless*.

## Bentuknya

Tiga bagian dipisah titik: `header.payload.signature`

```
eyJhbGciOiJIUzI1NiJ9 . eyJzdWIiOiIxMjMiLCJleHAiOjE3MzUwMDAwMDB9 . 4f8Hq...
     header                        payload                          signature
  (algoritma)            (claims: sub, exp, role, dst)       (tanda tangan rahasia)
```

- **Header** — algoritma tanda tangan (HS256, RS256).
- **Payload** — klaim/data. **Base64, bukan enkripsi** → siapa pun bisa membacanya. Jangan taruh password atau data sensitif.
- **Signature** — hasil tanda tangan atas header+payload memakai kunci rahasia server. Payload diubah satu huruf saja → signature tidak cocok → token ditolak.

## Sejarah: kenapa ia lahir

**Era 1: Session + Cookie (1990-an)**
Login → server bikin session di memori/DB → kirim `session_id` lewat cookie. Setiap request, server melakukan lookup session ke penyimpanan.

**Bottleneck-nya:** server harus *mengingat*. Begitu aplikasi diskalakan ke banyak server, request user bisa mendarat di server yang tidak punya session itu. Solusi tambal sulamnya: sticky session (rapuh) atau Redis terpusat (satu lookup jaringan per request, dan satu titik kegagalan baru). Ditambah: mobile app dan API pihak ketiga tidak nyaman dengan cookie, dan cookie lintas domain bentrok dengan CORS.

**Era 2: SAML (2000-an)**
Single sign-on untuk korporat sudah ada, tapi formatnya XML — berat, verbose, menyakitkan di-parse, dan praktis mustahil dipakai di JavaScript browser atau mobile.

**Era 3: JWT (draft 2010, standar RFC 7519 tahun 2015)**
Lahir dari kelompok kerja JOSE di IETF (Mike Jones, John Bradley, Nat Sakimura) sebagai "SAML tapi JSON dan ringkas". Dibuat cukup kecil untuk muat di URL dan header HTTP. OAuth 2.0 dan OpenID Connect mengadopsinya sebagai format token — di situlah JWT meledak jadi standar de facto.

**Pola perubahannya:**

```
Ketidakmampuan session: server wajib mengingat setiap user
        ↓
Bottleneck: skala horizontal butuh penyimpanan session terpusat
        ↓
JWT: token membawa datanya sendiri + tanda tangan
        → server cukup memverifikasi, tidak perlu mengingat
```

## Kenapa dipakai buat auth

| Alasan | Penjelasan |
|---|---|
| **Stateless** | Verifikasi cukup pakai kunci rahasia. Tanpa query DB, tanpa Redis. |
| **Skalabel** | Server mana pun bisa memvalidasi token yang sama. Tambah server = selesai. |
| **Lintas layanan** | Cocok untuk microservices, mobile app, dan API pihak ketiga. |
| **Membawa konteks** | `role`, `tenant_id`, `permissions` ikut di dalam token — hemat satu query. |
| **Standar** | RFC 7519, library-nya ada di semua bahasa. |

**Analogi:** session itu seperti **nomor antrean** — kertasnya tidak berarti apa-apa, petugas harus mengecek buku catatan. JWT itu seperti **KTP dengan hologram** — datanya tercetak di kartu dan hologramnya membuktikan keasliannya, petugas tidak perlu menelepon kantor pusat.

## Trade-off yang harus kamu tahu

Kelebihan utamanya sekaligus kelemahan utamanya: **token yang sudah terbit sulit dicabut**. Server tidak mengingat apa pun, jadi ia juga tidak tahu kamu baru saja logout atau akunmu baru di-banned — token tetap sah sampai `exp` lewat.

Pola standarnya:
- **Access token** berumur pendek (5–15 menit) — ditandatangani, stateless.
- **Refresh token** berumur panjang, disimpan di DB — bisa dicabut kapan saja.

Catatan keamanan lain: jangan terima `alg: none`, jangan pakai secret lemah untuk HS256, dan simpan token di cookie `httpOnly` kalau memungkinkan (localStorage rawan XSS).

**Kapan JANGAN pakai JWT:** aplikasi monolit satu server dengan login web biasa. Session + cookie lebih sederhana, lebih aman, dan logout-nya benar-benar instan. JWT menyelesaikan masalah skala dan lintas-layanan — kalau kamu belum punya masalah itu, kamu hanya mengambil trade-off-nya tanpa mendapat manfaatnya.
