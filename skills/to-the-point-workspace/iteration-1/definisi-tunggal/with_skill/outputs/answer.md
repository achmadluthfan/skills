**Idempotency** = memanggil endpoint yang sama berkali-kali dengan request identik memberi **state server akhir yang sama** seperti sekali panggil. Yang dijamin sama adalah *efeknya pada server*, bukan response body-nya (`DELETE` kedua boleh balas `404`).

Sifat per method:

- **Idempotent**: `GET`, `PUT`, `DELETE`, `HEAD`, `OPTIONS`
- **Tidak idempotent**: `POST` (tiap panggilan bikin resource baru), `PATCH` (tergantung isi — `{"stok": 5}` idempotent, `{"stok": "+1"}` tidak)

**Kenapa penting:** jaringan tidak reliabel — request sukses tapi response-nya hilang. Client yang retry pada endpoint non-idempotent menghasilkan **double charge** atau order ganda. Solusinya **idempotency key**: client kirim UUID di header, server simpan hasil request pertama dan mengembalikan response yang sama untuk key yang sudah pernah dipakai.

**Analogi:** tombol lift. Pencet 10 kali, lift tetap dipanggil satu kali — beda dengan tombol "tambah item ke keranjang".
