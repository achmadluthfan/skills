**Docker (2013) lahir bukan karena isolasi belum ada — isolasi sudah matang di kernel Linux sejak 2008 — tapi karena belum ada cara membungkus aplikasi beserta seluruh dependensinya jadi satu artefak yang bisa dikirim dan jalan identik di mesin lain.**

Pergeserannya dua kali: **isolasi pindah dari level mesin ke level proses**, lalu **container pindah dari "konfigurasi server" jadi "file yang bisa dikirim"**.

```
chroot (1979) ──"cuma sembunyikan folder"──▶ VMware/Xen (1999–2003) ──"tiap app seret 1 OS penuh"──▶
Jails/Zones (2000–2004) ──"terkunci 1 OS, Linux tak punya"──▶ cgroups+LXC (2006–2008) ──"ada mesinnya, tak ada paketnya"──▶ Docker (2013)
```

**1. chroot (1979).** Mengganti folder yang dianggap proses sebagai `/`, supaya proses tak bisa membaca file di luar kotaknya. Tapi ia dirancang murni untuk **membatasi pandangan filesystem** — bukan keamanan. Karena itu daftar proses, network, dan jatah CPU/RAM tetap menyatu dengan host; proses `root` punya trik standar untuk kabur. Akibatnya cuma dipakai untuk build, bukan untuk menjalankan aplikasi orang lain.

**2. Virtual machine (VMware 1999, Xen 2003).** Memberi isolasi penuh dengan **mensimulasikan hardware**, jadi tiap tenant dapat mesin "sendiri". Karena yang disimulasikan hardware, tiap VM wajib punya kernel dan OS lengkap di atasnya — RAM ratusan MB sebelum aplikasimu jalan, boot hitungan menit, image puluhan GB. Saat cloud (EC2, 2006) menuntut ribuan instance yang hidup-mati tiap menit, ongkos "satu OS per aplikasi" jadi penghalang utama.

**3. Jails & Zones (FreeBSD 2000, Solaris 2004).** Membuang OS duplikat: semua tenant **berbagi satu kernel**, isolasi dikerjakan kernel itu per-proses. Ringan dan cepat. Tapi mekanismenya ditanam di dalam kernel masing-masing vendor, jadi hasilnya **cuma jalan di OS itu** — tak bisa dipindah ke Linux, yang justru jadi OS mayoritas server. Praktis hanya dipakai hosting provider.

**4. cgroups + namespaces + LXC (Google 2006, masuk Linux 2008).** Membawa dua bahan itu ke kernel Linux: **namespace** memisahkan apa yang dilihat proses (PID, network, mount), **cgroups** membatasi berapa yang boleh dipakai (CPU, RAM). LXC membungkusnya jadi perintah. Tapi LXC berhenti sebagai **mekanisme**: tidak ada format paket, tidak ada tempat menyimpan dan mengambil image. Memindahkan container berarti menyusun ulang konfigurasinya manual di host tujuan — "works on my machine" tetap hidup.

**5. Docker (2013).** Menambahkan lapisan yang hilang: **Dockerfile** (resep yang bisa di-commit), **image berlapis** (build ulang hanya layer yang berubah), dan **registry** (`docker push`/`pull`). Container berubah dari cara mengatur server jadi artefak yang dikirim lewat pipeline.

Analoginya: VM = tiap penyewa membangun rumah sendiri lengkap dengan pondasi dan instalasi listrik. Jails/LXC = kamar kos berbagi satu pondasi, tapi dibangun di tempat. Docker = kamar kos *flat-pack* — dirakit sekali, dikirim, berdiri sama persis di gedung mana pun.
