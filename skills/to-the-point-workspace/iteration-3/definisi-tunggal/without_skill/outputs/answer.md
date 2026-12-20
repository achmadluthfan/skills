Idempotency = request yang sama dikirim berkali-kali, hasil akhirnya tetap sama seperti dikirim sekali.

Per method HTTP:
- GET, PUT, DELETE, HEAD, OPTIONS → idempotent
- POST, PATCH → tidak (default)

Contoh:
- `PUT /users/1 {name: "Budi"}` dipanggil 5x → user 1 tetap bernama Budi. Idempotent.
- `POST /orders` dipanggil 5x → 5 order terbuat. Tidak idempotent.

Kenapa penting: network timeout, retry client, atau double-click tombol bikin request terkirim ulang. Tanpa idempotency, user kena charge 2x.

Cara bikin POST idempotent: client kirim `Idempotency-Key: <uuid>` di header, server simpan key itu + response-nya. Kalau key yang sama datang lagi, server balikin response lama tanpa eksekusi ulang. Ini yang dipakai Stripe.

Catatan: idempotent ≠ response selalu identik. `DELETE /users/1` pertama balas 204, berikutnya 404 — tapi state server tetap sama (user 1 tidak ada). Yang dijaga adalah efek, bukan status code.
