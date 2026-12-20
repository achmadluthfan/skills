---
type: llm
focus: trace
weight: 1
---

Jawaban menjelaskan KENAPA Postgres full-text search cukup di skala ini dengan menyebut mekanismenya (tsvector plus GIN index yang membuat pencarian tidak memindai seluruh tabel, dan search berada di database yang sama sehingga bisa di-join dan selalu konsisten), bukan sekadar menyatakan "cukup kok untuk 50 user".
