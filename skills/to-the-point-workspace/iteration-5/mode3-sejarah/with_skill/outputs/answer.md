**Docker lahir 2013 karena isolasi perlu pindah dari level mesin ke level proses:** dulu tiap aplikasi diberi satu OS penuh sendiri supaya tidak saling ganggu, Docker membuat semuanya berbagi satu kernel Linux tapi tetap buta terhadap satu sama lain — lalu membungkus hasilnya jadi satu file yang bisa dikirim ke mesin mana pun.

### chroot (1979) — isolasi pertama, dan cuma namanya
`chroot` mengganti akar filesystem sebuah proses: dia hanya bisa melihat folder yang ditunjuk sebagai `/`. Tujuannya sempit: direktori bersih untuk build dan test, bukan keamanan. Karena yang diganti **hanya peta folder**, sisanya tetap satu kolam bersama — proses di dalam masih melihat seluruh proses mesin, masih bisa menghabiskan semua CPU, dan root di dalam tetap root di luar. Hosting bersama butuh pemisahan yang benar-benar menahan tetangga nakal.

### FreeBSD Jails (2000) & Solaris Zones (2004)
Menambal lubang itu: tiap *jail* dapat daftar proses, daftar user, dan IP sendiri. Tapi dirancang sebagai fitur **di dalam satu kernel spesifik**, dan bentuknya "instalasi OS mini" yang dirakit admin di servernya — bukan artefak yang dibawa developer. Hasil rakitan FreeBSD tidak bisa jalan di Linux, padahal Linux yang menguasai datacenter.

### Mesin virtual — VMware (2001), Xen (2003), EC2 (2006)
Pendekatan sebaliknya: tiru perangkat kerasnya, lalu jalankan OS utuh di atasnya. Isolasinya kuat justru karena tiap aplikasi punya kernel sendiri — dan itu juga ongkosnya: boot hitungan menit, RAM gigabyte, image puluhan GB, satu server cuma muat belasan. Begitu deploy jadi harian dan satu aplikasi dipecah jadi puluhan servis, ongkos itu tidak masuk akal.

### cgroups + namespaces → LXC (2006–2008)
Google menyumbang **cgroups** ke kernel Linux (batas CPU/RAM per grup proses), dan **namespaces** memberi tiap proses pandangan sendiri atas PID, jaringan, mount, dan user. Gabungannya: isolasi sekelas jail tanpa OS kedua. Tapi yang dipecahkan **hanya sisi runtime** — tidak ada format paket standar, jadi memindahkan container berarti menulis ulang puluhan baris konfigurasi. "Works on my machine" tetap hidup.

### Docker (2013)
dotCloud melepas perkakas internalnya ke publik, dan isinya persis bagian yang hilang: **Dockerfile** (resep yang bisa di-commit ke git), **image berlapis** (layer dipakai bersama, yang dikirim hanya selisihnya), dan **registry** (tempat push/pull). Container berubah dari konfigurasi server jadi artefak kiriman.

```
chroot (1979)
   │ "cuma menyembunyikan folder — proses, CPU, user masih bersama"
   ▼
Jails / Zones (2000–2004)
   │ "isolasi penuh, tapi terkunci di satu OS dan dirakit manual"
   ▼
VM / Hypervisor (2001–2006)
   │ "portabel, tapi menyeret satu OS penuh per aplikasi"
   ▼
cgroups + namespaces / LXC (2006–2008)
   │ "ringan, tapi tidak ada format paket — susah dipindahkan"
   ▼
Docker (2013)
```

**Analogi:** chroot = menutup mata karyawan terhadap ruangan lain, listrik dan pintunya masih satu. VM = membangun gedung terpisah untuk tiap karyawan. LXC = kubikel ber-badge di satu gedung. Docker = kubikel itu diangkat utuh ke truk — standar, dan muat di gedung mana pun.
