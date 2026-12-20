# Kenapa Container Seperti Docker Bisa Lahir

Container bukan ide yang tiba-tiba muncul tahun 2013. Dia hasil penumpukan masalah selama 30+ tahun, dan Docker cuma jadi orang yang akhirnya merakit potongan-potongan yang sudah ada jadi sesuatu yang enak dipakai. Ini alur sejarahnya.

---

## 1. Akar paling awal: chroot (1979)

Di Unix V7 muncul `chroot` — sebuah syscall yang bisa mengganti root directory sebuah proses. Efeknya: proses itu "terjebak" di satu folder, dan tidak bisa melihat file di luar folder tersebut.

Motivasinya sederhana dan sangat praktis: developer mau menguji proses instalasi dan build di lingkungan yang bersih, tanpa harus menyediakan mesin baru.

Di sinilah ide intinya lahir: **isolasi tanpa mesin baru**. Tapi `chroot` cuma mengisolasi filesystem. Proses di dalamnya masih bisa lihat semua proses lain, masih pakai network stack yang sama, masih bisa menghabiskan seluruh CPU dan RAM, dan kalau dapat akses root bisa kabur keluar. Jadi dia alat pengembangan, bukan batas keamanan.

## 2. Era "jail": isolasi dibuat serius (2000–2005)

Masalah yang mendorong era ini adalah **shared hosting**. Penyedia hosting menaruh banyak pelanggan dalam satu mesin, dan satu pelanggan yang nakal (atau sekadar ceroboh) bisa mengganggu semua tetangganya.

- **FreeBSD Jails (2000)** — menyempurnakan chroot: setiap jail dapat alamat IP sendiri, daftar proses sendiri, user root-nya sendiri yang tidak berkuasa di luar jail. Istilah "jail" datang dari sini.
- **Linux-VServer (2001)** dan **OpenVZ (2005)** — membawa konsep serupa ke Linux lewat patch kernel. OpenVZ jadi tulang punggung banyak bisnis VPS murah.
- **Solaris Zones (2004)** — versi Sun yang lebih matang lagi, lengkap dengan kontrol resource.

Secara teknis, container sebenarnya sudah "selesai" di titik ini. Tapi semuanya masih berupa teknologi operator infrastruktur: butuh kernel khusus, butuh sysadmin, dan tidak ada developer biasa yang menyentuhnya.

## 3. Alternatif yang menang duluan: virtual machine (2001–2008)

Sementara itu, VMware, Xen, lalu KVM membuat **virtualisasi penuh** jadi mainstream, dan inilah yang mendominasi data center selama satu dekade.

VM menang karena isolasinya kuat dan bisa menjalankan OS apa pun. Tapi harganya mahal:

- Setiap VM membawa kernel dan OS lengkap — hitungannya gigabyte, bukan megabyte.
- Boot-nya puluhan detik sampai menit.
- Satu server fisik hanya muat belasan VM, bukan ratusan.

Untuk perusahaan yang menjalankan sepuluh server, itu wajar. Untuk Google yang menjalankan miliaran proses, overhead itu tidak masuk akal secara ekonomi.

## 4. Google menyumbang bagian yang hilang: cgroups (2006–2008)

Google menjalankan semuanya di atas mesin bersama lewat sistem internal bernama Borg, dan mereka butuh cara membatasi **berapa banyak CPU, memori, dan I/O** yang boleh dipakai sebuah proses — tanpa VM.

Engineer Google (Paul Menage dan Rohit Seth) menulis "process containers", yang kemudian masuk kernel Linux 2.6.24 (2008) dengan nama **cgroups**. Di periode yang sama, kernel Linux juga melengkapi **namespaces** — mekanisme untuk memberi proses pandangan terpisah terhadap PID, mount point, network, hostname, dan user.

Sejak titik itu, Linux punya dua bahan utama container secara native:

- **namespaces** → mengatur *apa yang bisa dilihat* sebuah proses (isolasi)
- **cgroups** → mengatur *berapa banyak yang boleh dipakai* (kuota)

## 5. LXC (2008): bahannya lengkap, tapi masakannya sulit

**LXC (LinuxContainers)** membungkus namespaces + cgroups jadi perangkat yang bisa dipakai tanpa patch kernel. Ini adalah container Linux modern yang pertama.

Masalahnya: LXC itu *powerful tapi tidak ramah*. Konfigurasinya rumit, dan yang paling penting — **tidak ada cara standar untuk mengemas dan membagikan isi container**. Kamu bisa membuat container di laptop, tapi tidak ada mekanisme rapi untuk mengirimkannya ke orang lain atau ke server produksi. Jadi LXC tetap jadi mainan sysadmin.

## 6. Tekanan dari sisi lain: cloud dan "works on my machine"

Dua tren di akhir 2000-an menciptakan permintaan yang mendesak:

**Pertama, ledakan kompleksitas deployment.** Aplikasi berpindah dari satu monolit PHP ke kumpulan layanan dengan versi Python/Node/Ruby, library sistem, dan konfigurasi yang berbeda-beda. Keluhan klasik "di laptop saya jalan kok" berubah dari lelucon jadi biaya nyata. Tool seperti Chef, Puppet, dan Vagrant mencoba menambal ini dengan cara *menyusun ulang* environment di setiap mesin — lambat, dan hasilnya tidak pernah identik 100%.

**Kedua, model PaaS.** Heroku (2007) membuktikan developer sangat mau membayar untuk pengalaman `git push` lalu aplikasi hidup. Tapi PaaS memaksamu mengikuti aturan platform. Orang menginginkan kemudahannya tanpa kurungannya.

## 7. Docker (2013): bukan menemukan container, tapi membuatnya bisa dikirim

Docker lahir sebagai alat internal di **dotCloud**, sebuah perusahaan PaaS yang memang menjalankan aplikasi pelanggan di atas LXC. Solomon Hykes dan tim membuat tooling untuk menyederhanakan pekerjaan itu, lalu — karena bisnis PaaS-nya tidak berkembang — merilisnya sebagai open source di PyCon, Maret 2013.

Yang membuatnya meledak bukan isolasinya (itu sudah ada sejak 2000), melainkan tiga hal di sekitarnya:

1. **Image dengan layer** — environment dibekukan jadi artefak yang immutable. Yang kamu uji di laptop adalah byte yang sama persis dengan yang jalan di produksi. Sistem layer membuat perubahan kecil hanya mengirim selisihnya, bukan seluruh image.
2. **Dockerfile** — resep environment jadi file teks beberapa baris yang masuk ke git, bisa di-review, dan bisa dibangun ulang siapa saja.
3. **Docker Hub / registry** — ada tempat standar untuk push dan pull image. Ini efek jaringan yang sama seperti npm bagi JavaScript; inilah bagian yang hilang dari LXC.

Ditambah UX yang manusiawi (`docker run`, `docker build`, `docker push`), container berpindah dari ranah sysadmin ke tangan developer biasa. Itulah titik baliknya.

## 8. Setelah Docker: standardisasi dan orkestrasi (2014–sekarang)

Begitu container jadi massal, muncul dua pertanyaan lanjutan.

**"Siapa yang mengatur ribuan container ini?"** → Google merilis **Kubernetes** (2014), yang pada dasarnya adalah Borg versi publik. Container memecahkan cara membungkus satu aplikasi; Kubernetes memecahkan cara menjalankan ribuan di banyak mesin.

**"Apakah format ini milik satu perusahaan?"** → Kekhawatiran vendor lock-in melahirkan **Open Container Initiative (OCI, 2015)**, yang menstandarkan format image dan runtime. Dari sana lahir runtime netral seperti **runc**, **containerd**, **CRI-O**, dan **Podman**. Docker sendiri dipecah jadi komponen-komponen standar itu, dan Kubernetes akhirnya berhenti memakai Docker sebagai runtime-nya (2022) — karena standarnya sudah ada di bawah.

---

## Ringkasan alurnya

| Tahun | Peristiwa | Masalah yang dipecahkan |
|---|---|---|
| 1979 | chroot | Butuh lingkungan build yang bersih |
| 2000 | FreeBSD Jails | Shared hosting: pelanggan saling mengganggu |
| 2001–2005 | Linux-VServer, OpenVZ, Solaris Zones | VPS murah, isolasi di Linux/Solaris |
| 2001–2008 | VMware, Xen, KVM mendominasi | Isolasi kuat, tapi berat dan lambat |
| 2006–2008 | cgroups + namespaces masuk kernel Linux | Skala Google: batasi resource tanpa VM |
| 2008 | LXC | Container Linux native, tapi sulit dipakai dan tak bisa dibagikan |
| 2013 | Docker | Image, Dockerfile, registry, UX → container jadi *portable* |
| 2014–2015 | Kubernetes, OCI | Orkestrasi skala besar dan standar terbuka |

**Benang merahnya:** setiap langkah adalah jawaban atas satu keluhan ekonomi yang sama — *isolasi itu perlu, tapi mesin terpisah itu mahal*. chroot menjawabnya untuk filesystem, jails untuk tetangga yang nakal, cgroups untuk skala Google, dan Docker untuk masalah terakhir yang paling menyakitkan bagi developer: memindahkan environment dari satu mesin ke mesin lain tanpa berubah.
