Idempotency = request yang sama dikirim berkali-kali hasil akhirnya tetap sama seperti dikirim sekali.

Kenapa penting: network tidak reliable. Client timeout lalu retry, tapi request pertama sebenarnya sudah sampai di server. Kalau endpoint-nya tidak idempoten, user kena charge dua kali.

Per method:
- GET, HEAD, OPTIONS — idempoten (read-only)
- PUT — idempoten (replace penuh, kirim 5x hasilnya sama)
- DELETE — idempoten (hapus pertama 200, berikutnya 404/204, state tetap "terhapus")
- POST — TIDAK idempoten (tiap call bikin resource baru)
- PATCH — tergantung isi. `{"status":"paid"}` idempoten, `{"saldo": "+100"}` tidak

Untuk POST yang harus aman di-retry (payment, order), pakai Idempotency-Key: client generate UUID, kirim di header, server simpan mapping key → response. Key yang sama datang lagi → kembalikan response tersimpan, jangan eksekusi ulang.

Catatan: idempoten ≠ response identik. Status code boleh beda (200 vs 404), yang harus sama adalah state di server.
