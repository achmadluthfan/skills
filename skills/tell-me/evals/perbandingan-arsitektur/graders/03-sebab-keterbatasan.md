---
type: llm
focus: trace
weight: 1
---

Jawaban menjelaskan KENAPA message queue tidak bisa memutar ulang pesan, bukan sekadar menyatakan bahwa dia tidak bisa. Harus menyebut mekanismenya: pesan dihapus setelah worker melapor selesai, karena antrian dirancang untuk membagi pekerjaan agar satu pesan tidak dikerjakan dua kali, sehingga antrian tidak punya penanda posisi baca atau konsep riwayat.
