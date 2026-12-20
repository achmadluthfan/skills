**JWT (JSON Web Token) adalah kartu identitas yang ditandatangani server: isinya data user (siapa kamu, perannya apa, kapan kedaluwarsa) plus tanda tangan kriptografis.** Dipakai untuk auth karena server bisa memastikan token itu asli cukup dengan kunci miliknya sendiri — tanpa bertanya ke database.

### Kenapa lahir

**Auth pindah dari sisi server ke sisi client: dulu server yang mengingat siapa kamu, sekarang token yang kamu bawa sendiri yang membuktikannya.**

**Session cookie** dirancang untuk memberi server kendali penuh: daftar sesi aktif disimpan di server, dan cookie yang dipegang browser cuma berisi ID acak — seperti nomor loker, tidak ada artinya tanpa lokernya. Karena buktinya ada di server, **tiap request harus menengok penyimpanan sesi itu**.

Akibatnya terasa begitu aplikasimu lebih dari satu mesin: 3 instance API di belakang load balancer, request mendarat di instance yang tidak memegang sesinya, user ter-logout acak. Tambalannya sticky session (user dipaku ke satu instance — mati satu, sesinya hilang) atau Redis bersama (satu hop jaringan tiap request, plus satu komponen yang kalau tumbang semua orang ikut logout).

**JWT** memutus itu: data user ikut di dalam token, dan tanda tangannya membuktikan data itu tidak diubah. Verifikasi jadi pekerjaan lokal — server hitung ulang tanda tangan pakai secret-nya, tidak ada panggilan ke database sama sekali.

### Isinya tiga bagian

`header.payload.signature`, dipisah titik:

- **Header** — algoritma tanda tangannya (`HS256`, `RS256`).
- **Payload** — klaim soal user: `sub` (user id), `role`, `exp` (waktu kedaluwarsa). Ini cuma di-*encode* base64url, **bukan dienkripsi** — siapa pun bisa membacanya, jadi jangan taruh password atau data sensitif.
- **Signature** — hasil hashing header+payload pakai secret server. Ubah satu huruf di payload, tanda tangannya langsung tidak cocok.

### Alur

```
Login ──▶ server verifikasi password ──▶ kirim JWT
                                            │
Request berikutnya: Authorization: Bearer <jwt>
                                            │
                                            ▼
                        server cek tanda tangan + exp  (lokal, tanpa DB)
```

| | Session | JWT |
|---|---|---|
| Bukti identitas | Di server | Di token |
| Tiap request | Baca store sesi | Hitung tanda tangan |
| Tambah instance | Butuh store bersama | Tinggal tambah |
| Cabut akses | Hapus 1 baris, instan | Baru mati saat `exp` |

Analogi: session itu daftar tamu di resepsionis — tiap pintu, satpam harus menelepon ke depan. JWT itu gelang festival berhologram — satpam cukup melihat hologramnya; tapi gelang yang sudah dipakai tidak bisa dibatalkan sampai masa berlakunya habis.

Ambang keputusan: **pakai JWT** kalau kamu butuh stateless lintas service, dan set `exp` pendek (5–15 menit) ditemani *refresh token*. **Pakai session** kalau mencabut akses seketika itu wajib — banned user, "logout semua device", ganti password.
