# Demo Praktikum Modul 5 — K12, Soal 1–10

**Prefix `192.217.0.0/16` · Project `K-12-MODUL-5`**

| Anggota | NRP | Pembagian soal |
| --- | --- | --- |
| Ndaru Satria Tama | 5027251124 | 1–10 |
| Donnavie Aulia | 5027251093 | 11–20 |



## 1. Pembagian subnet dengan VLSM

**Tujuan soal:** membagi `192.217.0.0/16` untuk 17 LAN dan 16 link antar-router dengan ukuran minimum, kebutuhan terbesar lebih dahulu. Kebutuhan LAN adalah jumlah host pada soal **ditambah satu IP gateway**.

**Kalimat demo:** “Kami memakai VLSM supaya setiap segmen memperoleh kapasitas sesuai kebutuhannya. Gateway memakai usable pertama, sedangkan endpoint link router memakai dua usable pada subnet /30.”

Contoh Garden: `14 host + 1 gateway = 15 usable`. `/28` hanya menyediakan 14 usable sehingga kurang. Dipilih `/27`, yang menyediakan 30 usable. Hasilnya network `192.217.4.0`, gateway `192.217.4.1`, broadcast `192.217.4.31`, dan sisa kapasitas 15 usable.

Tunjukkan [tabel VLSM lengkap](VLSM-K12.csv) dan [pohon IP](assets/pohon-ip-k12.svg). SVG merupakan diagram perencanaan, bukan screenshot. Jalur yang dilingkari ialah **A09 → L13 → L03 → L06 → A13**, yaitu Dummy-Plug → Ritsuko → Asuka → Gendo → Shigeru → Armisael.

| ID | LAN | Network/prefix | Gateway | Broadcast | Kebutuhan | Sisa usable |
| --- | --- | --- | --- | --- | --- | --- |
| A01 | Quarters | 192.217.0.0/23 | 192.217.0.1 | 192.217.1.255 | 501 | 9 |
| A02 | Comm | 192.217.2.0/24 | 192.217.2.1 | 192.217.2.255 | 201 | 53 |
| A03 | Hangar | 192.217.3.0/25 | 192.217.3.1 | 192.217.3.127 | 101 | 25 |
| A04 | Bunker | 192.217.3.128/26 | 192.217.3.129 | 192.217.3.191 | 56 | 6 |
| A05 | Medic | 192.217.3.192/27 | 192.217.3.193 | 192.217.3.223 | 27 | 3 |
| A06 | Relay | 192.217.3.224/27 | 192.217.3.225 | 192.217.3.255 | 26 | 4 |
| A07 | Garden | 192.217.4.0/27 | 192.217.4.1 | 192.217.4.31 | 15 | 15 |
| A08 | Dock | 192.217.4.32/28 | 192.217.4.33 | 192.217.4.47 | 13 | 1 |
| A09 | Lab | 192.217.4.48/29 | 192.217.4.49 | 192.217.4.55 | 6 | 0 |
| A10 | Terminal | 192.217.4.56/29 | 192.217.4.57 | 192.217.4.63 | 4 | 2 |
| A11 | Cage | 192.217.4.64/29 | 192.217.4.65 | 192.217.4.71 | 4 | 2 |
| A12 | Dogma | 192.217.4.72/29 | 192.217.4.73 | 192.217.4.79 | 3 | 3 |
| A13 | Monolith | 192.217.4.80/29 | 192.217.4.81 | 192.217.4.87 | 3 | 3 |
| A14 | Radar | 192.217.4.88/29 | 192.217.4.89 | 192.217.4.95 | 5 | 1 |
| A15 | Archive | 192.217.4.96/30 | 192.217.4.97 | 192.217.4.99 | 2 | 0 |
| A16 | Intel | 192.217.4.100/30 | 192.217.4.101 | 192.217.4.103 | 2 | 0 |
| A17 | Cmd | 192.217.4.104/30 | 192.217.4.105 | 192.217.4.107 | 2 | 0 |

Total blok teralokasi adalah 1.196 alamat, termasuk network dan broadcast semua subnet; sisa `/16` adalah 64.340 alamat. Link antar-router seluruhnya `/30`, berisi dua usable dan tanpa sisa usable.

## 2. IP router dan IPv4 forwarding

**Tujuan soal:** seluruh interface router memiliki alamat sesuai VLSM dan router dapat meneruskan paket. Hanya Gendo menuju NAT1 yang memperoleh IP melalui DHCP.

**Penjelasan konfigurasi:** action `network` pada script node menulis `/etc/network/interfaces`, menerapkan IP interface, mengaktifkan loopback, dan mengatur `net.ipv4.ip_forward=1` pada 17 router. Di Gendo, `eth8` adalah WAN DHCP dan `eth7` adalah LAN Tokyo3-Core. Semua alamat internal statis.

**Console: setiap router**, bukan host. Untuk demo singkat tunjukkan Gendo, lalu Shigeru/Yui; bila diminta bukti lengkap jalankan pada seluruh 17 router.

```sh
sh /root/demo-k12/demo.sh cek2
```

Command mentah yang dijalankan:

```sh
ip -br -4 addr
cat /proc/sys/net/ipv4/ip_forward

# Gendo → Yui, lalu cek arah sebaliknya pada console Yui.
ping -c 2 -W 2 -I eth0 192.217.4.110
```

Pada Yui:

```sh
ping -c 2 -W 2 -I eth0 192.217.4.109
```

| Output | Penjelasan saat demo |
| --- | --- |
| Gendo `eth0 192.217.4.109/30` | IP link menuju Yui. Yui memakai `192.217.4.110/30`. |
| Gendo `eth7 192.217.4.105/30` | Gateway LAN Tokyo3-Core. |
| Gendo `eth8 <IP DHCP>/24` | Alamat WAN dapat berubah; jangan mengharuskan IP sama dengan sesi sebelumnya. |
| `1` dari `ip_forward` | Paket dapat diteruskan antar-interface. |
| `2 packets transmitted, 2 received, 0% packet loss` | Dua endpoint link saling terjangkau. |
| State interface `UNKNOWN` pada container | State operasional virtual tidak selalu dilaporkan sebagai UP; nilai IP, link, dan hasil ping menjadi pemeriksaan utama. |

Ada 16 link router; pemeriksaan pada kedua ujung berarti 32 pemeriksaan endpoint. Helper memakai nomor interface yang dibaca dari kabel project ketika persiapan dijalankan.

## 3. Routing statis dan ringkasan CIDR

**Tujuan soal:** semua subnet saling terhubung dengan routing statis yang diringkas tepat. Router selain Gendo mempunyai satu default route ke induknya dan rute spesifik ke subnet di bawahnya.

**Penjelasan konfigurasi:** action `routes` memakai `ip route replace`, sehingga pengulangan tidak membuat rute yang sama bertumpuk. Connected route dibuat kernel. Gendo mempertahankan default route NAT1 dari DHCP.

**Console: Armisael.**

```sh
sh /root/demo-k12/demo.sh cek3
```

Setara dengan:

```sh
ping -c 2 -W 2 192.217.4.74
ping -c 2 -W 2 192.217.3.130
ping -c 2 -W 2 192.217.2.2
```

Ketiga target adalah **Lilith, Sachiel, dan Comm-Net**. `0% packet loss` pada ketiganya menunjukkan paket mencapai cabang berbeda dan balasannya dapat kembali.

**Console: Gendo**, lalu **Shigeru** untuk membandingkan tabel rute:

```sh
sh /root/demo-k12/demo.sh rute
```

| Contoh output | Penjelasan |
| --- | --- |
| Gendo: `192.217.4.80/28 via 192.217.4.130 dev eth5` | Ringkasan Monolith `/29` dan Radar `/29` menuju Shigeru. |
| Gendo: `192.217.4.136/29 via 192.217.4.110 dev eth0` | Ringkasan link Yui–Rei dan Yui–Mari. |
| Gendo: `192.217.4.152/29 via 192.217.4.118 dev eth2` | Ringkasan link Asuka–Kensuke dan Asuka–Ritsuko. |
| Shigeru: `default via 192.217.4.129 dev eth0` | Tujuan di luar cabangnya dikirim ke Gendo. |
| Shigeru: `192.217.4.88/29 via 192.217.4.162 dev eth2` | LAN Radar berada di bawah Makoto. |
| `proto kernel scope link` | Jaringan langsung terhubung, bukan static route tambahan. |

Gendo mempunyai 22 static route cabang, di luar default dan connected route. Lihat [rute lengkap](RUTE-STATIS.md) jika penguji meminta router lain. Ringkasan hanya dibuat untuk blok yang bersebelahan, tepat membentuk CIDR, dan mempunyai next hop sama.

## 4. Akses internet, DNS, dan NAT dinamis

**Tujuan soal:** seluruh prefix internal dapat mengakses internet melalui satu pintu, tanpa perlu mengubah rule ketika IP WAN DHCP berganti. Antar-LAN tetap memakai source asli.

**Penjelasan konfigurasi:** di Gendo digunakan rule berikut:

```sh
iptables -t nat -A POSTROUTING -s 192.217.0.0/16 -o eth8 -j MASQUERADE
```

Script memasang rule hanya jika rule yang sama belum ada. `-s` membatasi sumber internal dan `-o eth8` membatasi penerjemahan ke interface WAN. Paket antar-LAN keluar melalui interface internal, sehingga tidak cocok dengan rule ini. MASQUERADE mengambil alamat aktif pada interface WAN secara dinamis.

**Console: Armisael**, lalu ulangi di **Lilith**:

```sh
sh /root/demo-k12/demo.sh cek4
```

Command mentah:

```sh
ping -c 2 -W 2 8.8.8.8
ping -c 2 -W 2 deb.debian.org
cat /etc/resolv.conf
```

**Console: Gendo**, setelah ping dari host:

```sh
sh /root/demo-k12/demo.sh cek4
```

| Output | Penjelasan |
| --- | --- |
| Ping `8.8.8.8` berhasil | Jalur routing, firewall, dan NAT untuk akses internet berfungsi. |
| `PING deb.debian.org (<IP hasil resolusi>)` lalu ada balasan | Resolusi DNS dan konektivitas ke tujuan berhasil; IP domain dapat berbeda. |
| Target `MASQUERADE`, sumber `192.217.0.0/16`, output `eth8` | Aturan NAT sesuai sumber dan arah keluar yang diminta. |
| Kolom `pkts` dan `bytes` naik setelah trafik baru | Paket baru mengenai rule NAT. Counter NAT menghitung paket pertama aliran yang membentuk pemetaan, bukan setiap paket pada aliran established. |

Resolver paket ini adalah `192.168.122.1`, `1.1.1.1`, dan `8.8.8.8`. Jika ping IP berhasil tetapi nama domain gagal, periksa resolver dan jalur DNS sebelum menyimpulkan NAT rusak.

## 5. Firewall Gendo

**Tujuan soal:** koneksi baru dari NAT1 dibatasi, sementara trafik internal, balasan koneksi, loopback, dan DHCP tetap diizinkan.

**Penjelasan konfigurasi:** action `firewall` membentuk chain `GF_INPUT` dan `GF_FORWARD`, menghubungkannya ke chain utama, lalu menetapkan policy INPUT/FORWARD DROP dan OUTPUT ACCEPT. Aturan izin mendahului DROP terakhir.

**Console: Gendo.**

```sh
sh /root/demo-k12/demo.sh cek5
```

Command mentah:

```sh
iptables -S
iptables -t nat -S
```

| Baris yang dicari | Arti |
| --- | --- |
| `-P INPUT DROP` | Paket menuju Gendo yang tidak cocok dengan pengecualian dibuang. |
| `-P FORWARD DROP` | Paket transit yang tidak diizinkan dibuang. |
| `-P OUTPUT ACCEPT` | Trafik yang berasal dari Gendo diizinkan. |
| `--ctstate ESTABLISHED,RELATED -j ACCEPT` | Balasan koneksi dan trafik terkait diterima. |
| `-i lo -j ACCEPT` | Komunikasi loopback tetap berjalan. |
| WAN UDP `--sport 67 --dport 68` | Balasan DHCP NAT1 untuk Gendo diizinkan. |
| Internal `-s 192.217.0.0/16` menuju WAN | Host internal boleh memulai akses keluar. |
| Internal menuju internal | Antar-LAN tetap boleh lewat. |
| Internal menuju `GF_INPUT` | Host internal boleh mengakses Gendo sendiri. |
| DROP terakhir | Trafik lain, termasuk koneksi baru dari WAN, tidak mendapat izin. |

**Console: Armisael.**

```sh
sh /root/demo-k12/demo.sh cek5
```

Ping Gendo `192.217.4.105`, Lilith `192.217.4.74`, dan `8.8.8.8` harus tetap berhasil. Ini membuktikan pengecualian internal dan koneksi keluar tetap berjalan; pengujian tersebut bukan uji koneksi masuk dari WAN. Untuk ketentuan WAN, tunjukkan arah interface, aturan izin, dan DROP pada tabel Gendo.

## 6. IP statis host dan ketahanan setelah restart

**Tujuan soal:** seluruh 25 host mempunyai IP statis serta gateway yang benar, dan konfigurasi tetap aktif setelah restart.

**Penjelasan konfigurasi:** IP host disimpan dalam `/etc/network/interfaces`. Script node mandiri ada di `/root/<nama>.sh`. Start command GNS3 membaca role dan menjalankan action `boot`, yang menerapkan ulang tahap konfigurasi tersimpan. Direktori `/root` harus persisten pada template; peluncur memeriksanya sebelum konfigurasi penuh.

**Console: Unit-01.**

```sh
sh /root/demo-k12/demo.sh cek6
```

Command mentah:

```sh
ip -br -4 addr
ip -4 route
ping -c 2 -W 2 192.217.4.65
tail -n 3 /root/geofront-boot.log
```

| Output Unit-01 | Arti |
| --- | --- |
| `eth0 ... 192.217.4.66/29` | IP statis Unit-01 dalam Cage. |
| `default via 192.217.4.65 dev eth0` | Tujuan di luar Cage dikirim ke Misato. |
| `192.217.4.64/29 ... scope link` | Jaringan Cage terhubung langsung. |
| Ping gateway `0% packet loss` | Link host–gateway berfungsi. |
| `BOOT OK: Unit-01 stage=6` | Script startup telah menyelesaikan konfigurasi tahap host. |

Untuk demo persistence, **Stop lalu Start Unit-01 saja melalui GNS3**, tunggu console siap, lalu ulangi command di atas. Jangan jalankan ulang action `network` sebelum membacanya, karena itu akan menutupi pengujian persistence. Router tetap menyala.

### Referensi alamat seluruh host

| Host | IP/prefix | Gateway |
| --- | --- | --- |
| Quarters | 192.217.0.2/23 | 192.217.0.1 |
| Comm-Net | 192.217.2.2/24 | 192.217.2.1 |
| Hangar-Crew | 192.217.3.2/25 | 192.217.3.1 |
| Sachiel | 192.217.3.130/26 | 192.217.3.129 |
| Medic-Bay | 192.217.3.194/27 | 192.217.3.193 |
| Pen-Pen | 192.217.3.195/27 | 192.217.3.193 |
| Relay-Node | 192.217.3.226/27 | 192.217.3.225 |
| Garden-Staff | 192.217.4.2/27 | 192.217.4.1 |
| Dock-Crew | 192.217.4.34/28 | 192.217.4.33 |
| Entry-Plug | 192.217.4.50/29 | 192.217.4.49 |
| Dummy-Plug | 192.217.4.51/29 | 192.217.4.49 |
| Magi-Casper | 192.217.4.58/29 | 192.217.4.57 |
| Magi-Balthasar | 192.217.4.59/29 | 192.217.4.57 |
| Magi-Melchior | 192.217.4.60/29 | 192.217.4.57 |
| Unit-01 | 192.217.4.66/29 | 192.217.4.65 |
| Unit-02 | 192.217.4.67/29 | 192.217.4.65 |
| Unit-00 | 192.217.4.68/29 | 192.217.4.65 |
| Lilith | 192.217.4.74/29 | 192.217.4.73 |
| Adam | 192.217.4.75/29 | 192.217.4.73 |
| Zeruel | 192.217.4.82/29 | 192.217.4.81 |
| Armisael | 192.217.4.83/29 | 192.217.4.81 |
| Radar-Array | 192.217.4.90/29 | 192.217.4.89 |
| Archive-Vault | 192.217.4.98/30 | 192.217.4.97 |
| Spy | 192.217.4.102/30 | 192.217.4.101 |
| Tokyo3-Core | 192.217.4.106/30 | 192.217.4.105 |

Urutan host mengikuti gambar asli PDF soal. Medic-Bay memakai `192.217.3.194`, sedangkan Pen-Pen `192.217.3.195`; nomor port switch tidak mengubah urutan alokasi IP.

## 7. Listener MAGI dan pesan Lilith

**Tujuan soal:** memasang `iptables` dan **`netcat-traditional`** lewat script tiga MAGI, lalu menerima pesan dari Lilith di empat layanan.

**Penjelasan konfigurasi:** versi engine ini sudah memuat perbaikan traditional. Pada MAGI Debinet, script memeriksa paket Debian, memasang paket yang belum tersedia, dan memilih `nc.traditional` secara eksplisit. Supervisor mengulang listener agar dapat menerima koneksi berikutnya. Opsi `-q -1` pada penerima mencegah EOF stdin menghentikan penerimaan terlalu awal.

| Penerima | IP | Port TCP |
| --- | --- | --- |
| Magi-Casper | 192.217.4.58 | 5000 |
| Magi-Balthasar | 192.217.4.59 | 5000, 5001 |
| Magi-Melchior | 192.217.4.60 | 5000 |

**Console: Lilith.**

```sh
sh /root/demo-k12/demo.sh kirim7
```

Helper mengirim empat tag unik `DEMO_K12_<waktu>_<pid>-<penerima>-<port>` dan mencetak `nc_exit=0` untuk setiap pengiriman yang selesai. Tag yang baru dipakai perlu terlihat di penerima; keberhasilan koneksi saja belum membuktikan isi pesan diterima.

Contoh command mentah satu pengiriman:

```sh
nc_binary=$(sh /root/lilith.sh client-bin) || exit 127
printf '%s\n' 'DEMO_K12_CASPER_UJI_BARU' | "$nc_binary" -q 1 -w 5 192.217.4.58 5000
```

**Console: masing-masing MAGI**, setelah pengiriman:

```sh
sh /root/demo-k12/demo.sh cek7
```

Command mentah contoh Casper:

```sh
dpkg-query -W -f='${binary:Package}: ${Status}\n' iptables netcat-traditional
ss -ltnp
tail -n 6 /root/listeners/magi-casper-5000.received.log
```

| Output | Arti |
| --- | --- |
| `iptables: install ok installed` | Paket iptables terpasang. |
| `netcat-traditional: install ok installed` | Paket yang diminta modul benar-benar terpasang. |
| `LISTEN ... 0.0.0.0:5000 ... nc.traditional` | Program traditional sedang mendengarkan di port tersebut. |
| Balthasar memiliki 5000 dan 5001 | Dua layanan aktif pada node yang sama. |
| `/usr/bin/nc.traditional` dari `/proc/<pid>/exe` | Binary proses aktual adalah traditional. |
| Tag baru Lilith tampil pada file `received.log` yang benar | Pesan mencapai penerima dan port yang dituju. |

Jika perlu mengaktifkan ulang layanan, command konfigurasi pada tiap MAGI ialah `sh /root/<nama>.sh services`. Ini me-restart listener milik layanan tersebut; untuk demo normal cukup gunakan command cek.

## 8. Banner layanan normal dan port tertutup

**Tujuan soal:** mengenali layanan normal Pen-Pen dan Tokyo3-Core, serta membedakan port aktif dengan port yang tidak melayani koneksi.

**Penjelasan konfigurasi:** Pen-Pen melayani TCP 80; Tokyo3-Core TCP 80 dan 8080. Listener mengirim banner dari file yang sudah disiapkan, lalu supervisor menyiapkan koneksi berikutnya.

**Console: Lilith.**

```sh
sh /root/demo-k12/demo.sh cek8
```

| Tujuan | Balasan yang diharapkan |
| --- | --- |
| `192.217.3.195:80` | `Welcome to Pen-Pen` |
| `192.217.4.106:80` | `Welcome to Tokyo3-Core` |
| `192.217.4.106:8080` | `syifa imutz` |
| Port 22 kedua node | `CLOSED_EXIT` bukan 0 dan `DURATION` singkat, biasanya 0–1 detik. |

Command mentah contoh:

```sh
nc_binary=$(sh /root/lilith.sh client-bin) || exit 127
printf '\n' | "$nc_binary" -q 1 -w 5 192.217.3.195 80
printf '\n' | "$nc_binary" -q 1 -w 5 192.217.4.106 8080
"$nc_binary" -q 1 -w 5 192.217.3.195 22 < /dev/null
echo "exit=$?"
```

`LISTEN`/banner menandakan layanan aktif. `Connection refused` atau kegagalan segera pada port 22 menunjukkan koneksi ditolak segera; jika menunggu sampai timeout, gejalanya berbeda dan bisa disebabkan DROP atau gangguan jalur. Batas helper adalah kurang dari 4 detik dengan timeout koneksi 5 detik.

## 9. Gangguan routing Shigeru

**Tujuan soal:** menemukan semua penyebab kerusakan routing dan membuktikan perbaikan melalui pengujian sebelum, saat rusak, dan setelah pulih.

### A. Kondisi awal

**Console: Lilith**, kemudian **Shigeru**:

```sh
sh /root/demo-k12/demo.sh cek9
```

Pada Lilith, ping Armisael `192.217.4.83` berhasil. Pada Shigeru, forwarding bernilai 1, default menuju `192.217.4.129` di `eth0`, tidak ada blackhole Dogma, dan tidak ada rule priority 90 menuju table 100.

### B. Jalankan gangguan

**Console: Shigeru.**

```sh
sh /root/demo-k12/demo.sh rusak9
sh /root/demo-k12/demo.sh cek9
```

Helper menjalankan script `break_routing.sh` yang sama dengan soal dan memasang pemulihan otomatis lima menit. Tampilkan empat gejala berikut:

| Output rusak | Penyebab dan efek |
| --- | --- |
| `ip_forward=0` | Shigeru tidak meneruskan paket. |
| `default via 192.217.4.162 dev eth2` | Default salah mengarah ke Makoto, bukan Gendo. |
| `blackhole 192.217.4.72/29` | Trafik menuju subnet Dogma/Lilith sengaja dibuang. |
| `90: ... iif eth1 lookup 100` dan `unreachable default` di table 100 | Trafik dari Monolith diputus oleh policy routing sebelum tabel main dipakai. |

**Console: Lilith**, ping harus gagal:

```sh
sh /root/demo-k12/demo.sh cek9
```

**Console: Armisael**, gateway lokal masih harus membalas:

```sh
sh /root/demo-k12/demo.sh cek9
```

Kegagalan ping Lilith → Armisael dan keberhasilan Armisael → `192.217.4.81` menunjukkan link LAN lokal masih hidup; masalah ada pada penerusan/routing, bukan alamat host semata.

### C. Pulihkan semua penyebab

**Console: Shigeru.**

```sh
sh /root/demo-k12/demo.sh pulih9
sh /root/demo-k12/demo.sh cek9
```

Helper menghapus rule priority 90, membersihkan table 100 milik sabotase, menghapus blackhole Dogma, mengembalikan rute normal, dan mengaktifkan forwarding. Timer demo dibatalkan setelah perbaikan berhasil.

Command pemeriksaan mentah:

```sh
cat /proc/sys/net/ipv4/ip_forward
ip -4 route
ip -4 rule
ip -4 route show table 100
```

**Console: Lilith**, ulangi `cek9`; ping Armisael harus kembali berhasil. Mengaktifkan forwarding saja tidak memperbaiki tiga penyebab lain, jadi perbaikan dinilai dari tabel routing sekaligus hasil ping.

## 10. Gangguan NAT Cage di Misato dan Gendo

**Tujuan soal:** menjelaskan mengapa tiga Unit Cage kehilangan internet tetapi antar-LAN tetap berjalan dan Spy tidak terpengaruh, lalu menunjukkan router yang sebenarnya menerjemahkan source.

### A. Kondisi awal

**Console: Unit-01**, lalu **Spy**:

```sh
sh /root/demo-k12/demo.sh cek10
```

Ping Lilith `192.217.4.74` dan internet `8.8.8.8` harus berhasil.

### B. Jalankan gangguan pada kedua router

**Console: Misato**, lalu **Gendo**; jalankan blok yang sama pada kedua node:

```sh
sh /root/demo-k12/demo.sh rusak10
sh /root/demo-k12/demo.sh cek10
```

| Node | Rule rusak | Efek |
| --- | --- | --- |
| Misato | `-s 192.217.4.64/29 ! -d 192.217.0.0/16 -o eth0 -j SNAT --to-source 172.31.99.1` | Source Cage untuk tujuan luar prefix diubah ke alamat salah sebelum mencapai Gendo. |
| Gendo | `-s 192.217.4.64/29 -o eth8 -j RETURN` sebelum MASQUERADE | Jika source Cage masih asli, rule menghentikan pemrosesan POSTROUTING sebelum MASQUERADE. |

Helper membersihkan state conntrack khusus pengujian Cage supaya koneksi lama tidak menutupi efek rule baru. Rule Misato memakai `! -d prefix`, sehingga akses Cage ke Lilith tetap membawa source asli. Spy berasal dari `192.217.4.100/30`, bukan Cage, sehingga tidak cocok dengan dua rule sabotase.

**Console: masing-masing Unit-01, Unit-02, Unit-00**, lalu **Spy**:

```sh
sh /root/demo-k12/demo.sh cek10
```

Tiga Unit harus tetap dapat ping Lilith tetapi gagal ke `8.8.8.8`; Spy tetap dapat ping internet. Ping gagal pada tahap ini adalah gejala yang memang sedang diperagakan.

### C. Perbaikan tahap pertama: Misato saja

**Console: Misato.**

```sh
sh /root/demo-k12/demo.sh pulih10
```

**Console: Gendo**, bersihkan state khusus Cage tanpa menghapus rule RETURN:

```sh
GEOFRONT_FIXED_ROLE=gendo sh /root/demo-k12/geofront.sh clear-cage
```

**Console: Unit-01**, ulangi `cek10`. Internet masih dapat gagal karena RETURN Gendo masih ada. Pada **Gendo**, `cek10` menampilkan counter RETURN yang dapat naik sekarang. Ketika SNAT salah Misato masih aktif, counter RETURN Gendo dapat tetap nol karena source sudah berubah sebelum mencapai rule tersebut; nol counter tidak berarti rule itu benar.

### D. Perbaikan akhir: Gendo juga

**Console: Gendo.**

```sh
sh /root/demo-k12/demo.sh pulih10
sh /root/demo-k12/demo.sh cek10
```

Setelah kedua router pulih, SNAT salah di Misato dan RETURN di Gendo sudah hilang. MASQUERADE prefix internal menuju WAN tetap ada. Timer pemulihan dibatalkan pada masing-masing node setelah action pemulihannya berhasil.

**Console: tiga Unit dan Spy**, ulangi:

```sh
sh /root/demo-k12/demo.sh cek10
```

Ping antar-LAN dan internet kembali berhasil. Jika timer lima menit keburu berjalan, kondisi dapat pulih otomatis; ulangi urutan demo dari keadaan normal bila perlu menunjukkan tahap antara.

### E. Tunjukkan titik translasi source

**Console: Gendo**, jalankan:

```sh
sh /root/demo-k12/demo.sh translasi10
```

Selama capture 20 detik berlangsung, **console Unit-01** menjalankan:

```sh
ping -c 3 -W 2 8.8.8.8
```

| Sisi / output | Cara menjelaskannya |
| --- | --- |
| Internal Gendo `eth4`: `192.217.4.66 > 8.8.8.8` | Paket datang dari Misato dengan source asli Unit-01. |
| WAN Gendo `eth8`: `<IP WAN Gendo> > 8.8.8.8` | Source berubah ketika paket keluar Gendo. |
| `conntrack`: tuple asli `src=192.217.4.66 dst=8.8.8.8` | Merekam pengirim dan tujuan sebelum NAT. |
| Tuple balasan `src=8.8.8.8 dst=<IP WAN Gendo>` | Balasan menuju alamat hasil pemetaan WAN Gendo. |

**Kalimat demo:** “Di topologi internal, Misato merutekan paket tanpa menerjemahkan source. Perubahan source terjadi di Gendo pada nat/POSTROUTING melalui MASQUERADE. NAT1 dapat melakukan translasi lanjutan di luar Gendo.”

IP WAN pada demo lama adalah `192.168.122.79`, tetapi **gunakan hasil `ip -4 addr show eth8` pada saat demo sekarang**; rule tidak mengunci IP tersebut.
