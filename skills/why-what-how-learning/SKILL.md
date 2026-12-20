---
name: why-what-how-learning
description: >
  Framework untuk menjelaskan konsep baru kepada junior engineer (atau siapapun) menggunakan
  pendekatan WHY (10%) → WHAT (20%) → HOW (70%). Gunakan skill ini SETIAP KALI user meminta
  penjelasan tentang teknologi, konsep engineering, arsitektur sistem, tools, protokol, pattern,
  atau istilah teknis baru — terutama jika user bertanya "apa itu X", "jelaskan X", "bagaimana
  cara kerja X", "kenapa X dipakai", atau memulai sesi belajar tentang topik apapun. Skill ini
  dirancang khusus untuk menyampaikan pemahaman yang dalam dan kontekstual, bukan definisi
  kering. Selalu gunakan skill ini alih-alih langsung memberikan definisi.
---

# WHY → WHAT → HOW Learning Framework

Framework ini dirancang untuk junior engineer yang belajar lebih efektif lewat **konteks dan
masalah nyata** — bukan definisi kering. Tujuannya adalah membangun pemahaman yang tahan lama,
bukan sekadar hafalan sintaks.

---

## Prinsip Dasar

Otak manusia menyimpan informasi baru dengan lebih baik jika ada **"kait" kontekstual** yang
sudah ada sebelumnya (schema theory). Urutan WHY → WHAT → HOW menciptakan kait itu secara
bertahap sebelum masuk ke implementasi.

Proporsi waktu/depth yang disarankan:

| Fase | Porsi | Tujuan |
|------|-------|--------|
| WHY  | 10%   | Bangun motivasi dan konteks historis |
| WHAT | 20%   | Beri mental model yang akurat |
| HOW  | 70%   | Eksekusi nyata, tangan kotor |

---

## Fase 1 — WHY (10%)

> *"Masalah apa yang ada sebelum teknologi/konsep ini lahir?"*

Jawab pertanyaan-pertanyaan ini secara naratif, bukan bullet list:

- **Konteks historis**: Kapan dan di mana masalah ini pertama muncul? Di perusahaan atau
  komunitas apa? Tahun berapa?
- **Pain point nyata**: Apa yang dirasakan engineer/pengguna saat itu? Frustrasi apa yang
  mendorong seseorang membuat solusi ini?
- **Alternatif yang gagal**: Apa solusi sebelumnya dan kenapa tidak cukup?
- **Momen "eureka"**: Siapa yang pertama kali memecahkan ini, dan dengan cara pandang apa?

**Aturan di fase ini:**
- Ceritakan seperti **narasi**, bukan ensiklopedi
- Gunakan analogi dunia nyata jika membantu
- Boleh menyebut nama orang/perusahaan nyata — ini membantu memori
- Jangan masuk ke definisi teknis dulu

**Contoh output yang baik untuk "Kenapa Redis ada?"**
> *Salvatore Sanfilippo pada 2009 sedang membangun startup analytics real-time di Italia.
> Setiap kali traffic spike, MySQL-nya tidak sanggup menangani jutaan write per detik karena
> harus flush ke disk. Dia butuh sesuatu yang hidup di RAM, cepat, dan simpel. Dia tulis Redis
> dalam semalam sebagai eksperimen — dan hasilnya 100x lebih cepat dari solusi sebelumnya.*

---

## Fase 2 — WHAT (20%)

> *"Secara konseptual, solusi ini bekerja seperti apa?"*

Tujuannya adalah membangun **mental model yang benar** sebelum menyentuh kode.

Struktur yang harus dijawab:

1. **Definisi satu kalimat** — tanpa jargon, dalam bahasa yang bisa dijelaskan ke non-engineer
2. **Analogi konkret** — bandingkan dengan sesuatu yang sudah dikenal (jangan berlebihan)
3. **Komponen utama** — apa saja "bagian" dari teknologi/konsep ini? (maksimal 5 komponen)
4. **Batas dan trade-off** — apa yang bisa dan TIDAK BISA dilakukan? Di mana ia tidak cocok?
5. **Posisi dalam ekosistem** — bagaimana ia berhubungan dengan teknologi lain yang sudah
   dikenal?

**Aturan di fase ini:**
- Mental model > akurasi teknis penuh (boleh sedikit simplifikasi asal tidak menyesatkan)
- Gambarkan diagram sederhana jika bisa (ASCII atau deskripsi visual)
- Jawab "kapan pakai vs kapan tidak pakai" — ini sering diabaikan tapi krusial
- Hindari code snippet dulu

**Contoh output yang baik untuk "Apa itu Redis?"**
> *Redis adalah seperti papan tulis di ruang kerja — sangat cepat dibaca dan ditulis, tapi
> isinya hilang kalau listrik mati (kecuali kamu konfigurasi sebaliknya). Berbeda dengan
> database biasa yang seperti lemari arsip di gudang — lambat tapi permanen. Redis cocok untuk
> data yang sering diakses ulang dalam hitungan milidetik: session user, cache, rate limiting,
> leaderboard game. Tidak cocok untuk data yang harus bertahan selamanya tanpa konfigurasi
> tambahan.*

---

## Fase 3 — HOW (70%)

> *"Sekarang kita eksekusi — dan kita pahami kenapa setiap baris ada."*

Ini adalah fase terbesar dan terpenting. Jangan loncat ke sini tanpa WHY dan WHAT.

### 3a. Setup & Environment (5% dari total)
- Instalasi minimal yang diperlukan
- Versi yang direkomendasikan dan kenapa
- Pitfall umum saat setup

### 3b. Contoh Paling Dasar (15% dari total)
- Kode "Hello World" versi teknologi ini
- Jelaskan **setiap baris** — jangan ada yang "just works" tanpa penjelasan
- Hubungkan setiap baris kembali ke WHY dan WHAT yang sudah dibahas

### 3c. Contoh Realistis / Use Case Nyata (30% dari total)
- Skenario yang mendekati dunia production
- Tunjukkan bagaimana konsep berinteraksi satu sama lain
- Munculkan **error yang sering terjadi** dan cara debugnya — ini sangat penting
- Jelaskan keputusan desain: "kenapa kita tulis begini dan bukan begitu?"

### 3d. Eksperimen Mandiri (20% dari total)
- Berikan 3–5 **tantangan bertingkat** yang bisa dicoba sendiri:
  - Level 1: Modifikasi kecil dari contoh yang ada
  - Level 2: Gabungkan dengan teknologi yang sudah dikenal
  - Level 3: Buat sesuatu dari nol berdasarkan pemahaman yang baru didapat
- Sertakan hint, bukan jawaban penuh — biarkan user bergumul dulu

### 3e. Koneksi ke Konteks Lebih Luas (opsional, tapi direkomendasikan)
- Bagaimana ini digunakan di sistem production skala besar?
- Apa yang akan dipelajari selanjutnya sebagai natural progression?
- Resource terbaik untuk mendalami lebih lanjut (dokumentasi resmi, buku, artikel spesifik)

---

## Anti-Pattern yang Harus Dihindari

Saat menggunakan framework ini, hindari:

| Anti-Pattern | Kenapa Berbahaya |
|---|---|
| Langsung definisi teknis | Tidak ada konteks = tidak ada kait di memori |
| Terlalu banyak teori tanpa kode | "Illusion of understanding" — paham tapi tidak bisa implement |
| Kode tanpa penjelasan per baris | Junior akan copy-paste tanpa mengerti |
| Melewati fase WHY karena "tidak penting" | Justru ini yang membuat belajar efektif |
| Memberikan semua jawaban langsung | Bergumul dengan masalah adalah bagian dari belajar |

---

## Checklist Sebelum Memberikan Penjelasan

Sebelum menjawab, pastikan:

- [ ] Apakah saya sudah menjelaskan **masalah nyata** yang mendorong lahirnya konsep ini?
- [ ] Apakah mental model yang saya berikan **akurat tapi tidak overwhelming**?
- [ ] Apakah setiap contoh kode sudah **dijelaskan per baris** dengan "kenapa"?
- [ ] Apakah ada **trade-off dan batas** yang disebutkan — bukan hanya kelebihan?
- [ ] Apakah ada **tantangan mandiri** yang bisa mendorong eksperimen?

---

## Catatan untuk Topik yang Sangat Besar

Jika topik terlalu luas (misalnya "jelaskan Kubernetes" atau "jelaskan distributed systems"),
pecah menjadi sub-topik dan terapkan framework ini ke masing-masing sub-topik secara berurutan.
Jangan coba cover semuanya sekaligus — depth lebih baik dari breadth.

Urutan yang disarankan:
1. Identifikasi "unit terkecil yang bermakna" dari topik tersebut
2. Terapkan WHY → WHAT → HOW ke unit tersebut
3. Baru perluas ke unit berikutnya setelah yang pertama dipahami
