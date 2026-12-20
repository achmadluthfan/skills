---
type: llm
focus: trace
weight: 1
---

Lapis konteks menjelaskan KENAPA session server-side tidak bisa melayani banyak server, bukan sekadar menyatakannya. Harus menyebut mekanismenya: data sesi tersimpan di memori atau store milik satu server tertentu sementara cookie hanya membawa ID penunjuk, sehingga server lain yang menerima cookie yang sama tidak punya cara menerjemahkannya tanpa shared store atau sticky session.
