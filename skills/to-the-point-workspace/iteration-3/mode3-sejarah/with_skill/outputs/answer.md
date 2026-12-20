**Docker lahir tahun 2013 karena Linux saat itu sudah punya semua bahan untuk mengisolasi proses, tapi belum ada seorang pun yang membuat isolasi itu bisa dikemas dan dikirim ke mesin lain.** Rantai sebab-akibatnya:

**chroot (1979, Unix V7)** — mengganti "akar" filesystem sebuah proses, jadi proses itu cuma melihat satu folder sebagai `/`. Dirancang untuk satu hal saja: menyembunyikan file saat menguji build. Karena cuma itu targetnya, dia tidak ikut memisahkan daftar proses, jaringan, dan user — proses di dalam masih bisa melihat dan membunuh proses di luar, dan user root di dalamnya tetap root sungguhan di seluruh mesin. Akibatnya dia alat kerapian, bukan pengaman: menaruh aplikasi orang lain di sana sama saja memberi mereka kunci server.

**FreeBSD Jails (2000) & Solaris Zones (2004)** — menambal celah itu: tiap jail dapat daftar proses, alamat IP, dan root-nya sendiri. Tapi keduanya dibangun sebagai fitur kernel OS masing-masing, bukan standar bersama — jadi hasilnya cuma jalan di FreeBSD atau Solaris, sementara datacenter dunia sudah mayoritas Linux. Tekanannya jelas: isolasi yang sama dibutuhkan di Linux.

**VM / hypervisor (VMware ESX 2001, Xen 2003)** — ambil jalan memutar: jangan isolasi prosesnya, tiru saja mesinnya. Karena yang ditiru adalah hardware, tiap VM **wajib** membawa OS lengkap berikut kernelnya sendiri. Itu bagus untuk memecah 1 server fisik jadi 10 server virtual, tapi berarti puluhan detik boot dan RAM gigabyte terpakai sebelum satu baris aplikasi jalan — tidak masuk akal untuk 50 microservice di satu laptop developer.

**cgroups + namespaces (2006–2008), LXC (2008)** — Google menyumbang **cgroups** (pembatas jatah CPU/RAM per grup proses), kernel Linux menambah **namespaces** (pemisah pandangan proses, jaringan, filesystem, user). Gabungannya = Jails versi Linux tanpa kernel tambahan. Tapi keduanya primitif kernel, bukan produk: harus dirakit manual, dan tidak ada format standar untuk membungkus hasilnya. Maka masalah terbesarnya tetap hidup — *"di mesin saya jalan, kok."*

**Docker (2013)** — tidak menemukan isolasi apa pun; dia memakai cgroups + namespaces yang sudah ada dan menambahkan **kemasannya**: `Dockerfile` (resep yang bisa dibaca manusia), **image berlapis** (tiap langkah jadi layer yang di-cache dan dibagi antar image, jadi kirim-mengirim cuma selisihnya), dan **registry** (tempat push/pull publik). Isolasi berubah dari kemampuan kernel jadi artefak yang bisa dioper lewat satu perintah.

```
chroot (1979)
   │ "proses & root masih bocor keluar"
   ▼
Jails / Zones (2000–04)
   │ "terkunci di FreeBSD/Solaris, dunia pakai Linux"
   ▼
VM / Xen (2001–03)
   │ "tiap unit bawa OS+kernel sendiri → lambat & berat"
   ▼
cgroups + namespaces / LXC (2006–08)
   │ "primitif mentah, tak ada format untuk mengirim"
   ▼
Docker (2013)
```

**Analogi:** VM seperti memindahkan rumah berikut pondasi dan instalasi listriknya tiap kali pindah kota. Container seperti peti kemas pelabuhan — isinya bebas berbeda, tapi ukuran luarnya seragam, sehingga kapal (kernel) mana pun bisa mengangkutnya dengan crane yang sama.
