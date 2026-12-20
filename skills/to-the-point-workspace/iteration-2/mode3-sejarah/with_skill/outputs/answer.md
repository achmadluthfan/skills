**Docker lahir bukan karena teknologi isolasinya baru — isolasi proses sudah ada sejak 1979 — tapi karena tidak ada satu pun cara standar untuk *mengemas dan mengirim* aplikasi beserta seluruh dependensinya.** Yang Docker temukan adalah format distribusi, bukan mekanisme isolasi.

**1979 — `chroot` (Unix V7).** Mengganti root filesystem sebuah proses. Batasnya struktural: hanya menyembunyikan path. Proses tetap berbagi PID, user, dan network host, dan punya jalur kabur yang terkenal (*chroot escape*). Itu penyamaran direktori, bukan isolasi.

**1999–2003 — era VM (VMware, lalu Xen).** Isolasi akhirnya kuat karena tiap aplikasi dapat kernel dan OS sendiri. Harganya: satu aplikasi `hello world` ikut menyeret satu sistem operasi penuh — **GB memori dan boot dalam hitungan menit**. Densitas per server rendah, siklus deploy lambat, biaya infrastruktur membengkak.

**2000–2004 — Jails & Zones.** Poul-Henning Kamp membuat **FreeBSD Jails** (2000), Sun menyusul dengan **Solaris Zones** (2004): isolasi di level OS, satu kernel dibagi banyak tenant, tanpa overhead hypervisor. Batasnya: terkunci ke satu OS dan tidak portabel antar mesin.

**2002–2008 — Linux menyusun primitifnya.** **Namespaces** (mulai 2002) mengisolasi pandangan proses terhadap PID, mount, dan network; **cgroups** (2006, Paul Menage & Rohit Seth di Google, untuk Borg) membatasi CPU dan memori. **LXC** (2008, IBM) menyatukannya. Semua bahan sudah lengkap — tapi pemakaiannya butuh keahlian kernel, dan **tidak ada format image, tidak ada cara membagikannya**.

**Maret 2013 — Docker.** Solomon Hykes merilisnya di PyCon dari dalam dotCloud (sebuah PaaS). Docker membungkus LXC dengan tiga hal yang hilang itu: **Dockerfile** (build yang reproducible), **image berlapis** (hanya layer yang berubah dikirim ulang), dan **Docker Hub** (registry sebagai jalur distribusi). Sejak itu *"works on my machine"* berhenti jadi alasan.

**2015 — standarisasi.** Format dibekukan di **OCI**, runtime dipecah jadi `runc`/`containerd`, dan orkestrasinya pindah ke Kubernetes.

```
chroot (1979) → VM (1999) → Jails/Zones (2000) → namespaces+cgroups (2002-06) → LXC (2008) → Docker (2013) → OCI/K8s (2015)
   isolasi palsu   berat      terkunci OS            primitif mentah            sulit dipakai    portabel      standar industri
```

Analogi: peti kemas. Derek dan kapal sudah ada jauh sebelumnya — yang mengubah perdagangan global adalah **ukuran peti yang disepakati**, sehingga isi apa pun bisa dibongkar-muat di pelabuhan mana pun tanpa menyentuh isinya.
