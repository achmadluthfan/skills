**JWT (JSON Web Token) adalah data user yang ditulis apa adanya ke dalam sebuah token lalu ditandatangani secara kriptografis oleh server.** Dipakai untuk auth karena membuat verifikasi login jadi operasi lokal: server cukup mencocokkan tanda tangannya sendiri, tanpa bertanya ke database di setiap request.

## Kenapa lahir

**Session-based auth** dirancang untuk mengoptimalkan satu hal: *kontrol penuh di sisi server*. Maka seluruh data login disimpan di server (memori atau Redis), dan browser cuma memegang **session ID** — nomor kupon acak yang tidak berarti apa-apa kalau berdiri sendiri.

Karena artinya hanya ada di server, setiap request harus bertanya balik: "kupon `8a3f` ini milik siapa?" Selama aplikasinya satu server, pertanyaan itu murah. Begitu aplikasi dipecah jadi banyak instance dan banyak service, tiap instance harus melihat daftar sesi yang sama — jadi semuanya diarahkan ke satu session store bersama. Akibatnya: tiap request bayar satu round-trip jaringan ekstra, store itu jadi titik mati tunggal (dia tumbang = semua user ter-logout), dan client non-browser (mobile app, service ke service) tidak punya cookie yang ikut terkirim otomatis.

**JWT** memutus itu dengan memindahkan isinya ke tokennya sendiri — user ID, role, dan waktu kedaluwarsa ditulis di dalam token, lalu ditandatangani. Penerima tinggal menghitung ulang tanda tangannya; cocok berarti isinya dijamin tidak diubah. Tidak ada yang perlu ditanyakan ke mana pun.

## Isinya tiga bagian

`header.payload.signature` — tiga blok base64 dipisah titik.

- **header** — algoritma tanda tangannya (`HS256`, `RS256`)
- **payload** — *claims*, yaitu data yang dibawa: `sub` (user ID), `role`, `exp` (kapan hangus)
- **signature** — hash dari dua bagian di atas + secret key server. Ini yang bikin payload tidak bisa diedit diam-diam. Catatan: payload cuma di-encode, **tidak dienkripsi** — siapa pun bisa membacanya, jadi jangan menaruh data rahasia di sana.

```
Session: Request ─▶ API ──"kupon 8a3f siapa?"──▶ Redis ──▶ balik ──▶ handler
JWT:     Request ─▶ API ──"cek tanda tangan pakai secret sendiri"──▶ handler
```

**Analogi:** session ID seperti nomor antrean — petugas harus membuka buku catatan untuk tahu kamu siapa. JWT seperti KTP ber-hologram: datanya tercetak di kartunya sendiri, petugas cukup memastikan hologramnya asli.

Konsekuensi analogi itu juga berlaku persis: **JWT tidak bisa dicabut sebelum `exp`** — karena server sengaja tidak menyimpan apa pun, tidak ada baris yang bisa dihapus saat user logout. Itu harga dari *stateless*. Pola standarnya: access token berumur pendek (5–15 menit) + refresh token yang memang disimpan di server.
