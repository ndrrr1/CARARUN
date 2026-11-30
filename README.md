# Demo Praktikum Modul 5 — K12, Soal 1–10

**Prefix `192.217.0.0/16` · Project `K-12-MODUL-5`**

| Anggota | NRP | Pembagian soal |
| --- | --- | --- |
| Ndaru Satria Tama | 5027251124 | 1–10 |
| Donnavie Aulia | 5027251093 | 11–20 |

Helper demo sudah disiapkan melalui `SIAPKAN-DEMO.cmd` sebelum rekaman.

Command `cek*` dipakai untuk pemeriksaan. Command `rusak9` dan `rusak10` sengaja membuat gangguan; `pulih9` dan `pulih10` memperbaikinya. Timer pemulihan otomatis adalah lima menit pada node yang dirusak.

## 1. Pembagian subnet dengan VLSM

**Tujuan soal:** membagi `192.217.0.0/16` untuk 17 LAN dan 16 link antar-router dengan ukuran minimum, kebutuhan terbesar lebih dahulu.

Kebutuhan LAN adalah jumlah host pada soal **ditambah satu IP gateway**. Kolom kebutuhan menghitung host logis soal, bukan jumlah container yang dibuat.

### A. Tabel 17 LAN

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

### B. Tabel 16 link antar-router

Semua link menggunakan `/30`, dengan dua usable yang dipakai oleh kedua endpoint. Link point-to-point tidak memerlukan gateway ketiga.

| ID | Link | Network/prefix | Endpoint 1 | Endpoint 2 | Broadcast | Terpakai | Sisa usable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| L01 | Gendo–Yui | 192.217.4.108/30 | 192.217.4.109 | 192.217.4.110 | 192.217.4.111 | 2 | 0 |
| L02 | Gendo–Hikari | 192.217.4.112/30 | 192.217.4.113 | 192.217.4.114 | 192.217.4.115 | 2 | 0 |
| L03 | Gendo–Asuka | 192.217.4.116/30 | 192.217.4.117 | 192.217.4.118 | 192.217.4.119 | 2 | 0 |
| L04 | Gendo–Kaji | 192.217.4.120/30 | 192.217.4.121 | 192.217.4.122 | 192.217.4.123 | 2 | 0 |
| L05 | Gendo–Misato | 192.217.4.124/30 | 192.217.4.125 | 192.217.4.126 | 192.217.4.127 | 2 | 0 |
| L06 | Gendo–Shigeru | 192.217.4.128/30 | 192.217.4.129 | 192.217.4.130 | 192.217.4.131 | 2 | 0 |
| L07 | Gendo–Fuyutsuki | 192.217.4.132/30 | 192.217.4.133 | 192.217.4.134 | 192.217.4.135 | 2 | 0 |
| L08 | Yui–Rei | 192.217.4.136/30 | 192.217.4.137 | 192.217.4.138 | 192.217.4.139 | 2 | 0 |
| L09 | Yui–Mari | 192.217.4.140/30 | 192.217.4.141 | 192.217.4.142 | 192.217.4.143 | 2 | 0 |
| L10 | Yui–Shinji | 192.217.4.144/30 | 192.217.4.145 | 192.217.4.146 | 192.217.4.147 | 2 | 0 |
| L11 | Hikari–Kaworu | 192.217.4.148/30 | 192.217.4.149 | 192.217.4.150 | 192.217.4.151 | 2 | 0 |
| L12 | Asuka–Kensuke | 192.217.4.152/30 | 192.217.4.153 | 192.217.4.154 | 192.217.4.155 | 2 | 0 |
| L13 | Asuka–Ritsuko | 192.217.4.156/30 | 192.217.4.157 | 192.217.4.158 | 192.217.4.159 | 2 | 0 |
| L14 | Shigeru–Makoto | 192.217.4.160/30 | 192.217.4.161 | 192.217.4.162 | 192.217.4.163 | 2 | 0 |
| L15 | Fuyutsuki–Maya | 192.217.4.164/30 | 192.217.4.165 | 192.217.4.166 | 192.217.4.167 | 2 | 0 |
| L16 | Fuyutsuki–Toji | 192.217.4.168/30 | 192.217.4.169 | 192.217.4.170 | 192.217.4.171 | 2 | 0 |

### C. Contoh perhitungan Garden

```text
Kebutuhan = 14 host + 1 gateway = 15 usable

/28 menyediakan 2^4 − 2 = 14 usable → tidak cukup
/27 menyediakan 2^5 − 2 = 30 usable → cukup

Network   : 192.217.4.0/27
Gateway   : 192.217.4.1
Broadcast : 192.217.4.31
Sisa      : 30 − 15 = 15 usable
```

### D. Pohon IP dan jalur Dummy-Plug–Armisael

Tampilkan gambar `assets/pohon-ip-k12.svg` dari paket demo.

```text
Dummy-Plug → Ritsuko → Asuka → Gendo → Shigeru → Armisael

A09 → L13 → L03 → L06 → A13

192.217.4.48/29
192.217.4.156/30
192.217.4.116/30
192.217.4.128/30
192.217.4.80/29
```

Kelima subnet tersebut dilingkari pada gambar pohon IP.

## 2. IP router dan IPv4 forwarding

**Tujuan soal:** seluruh interface router memiliki alamat sesuai VLSM dan router dapat meneruskan paket. Hanya Gendo menuju NAT1 yang memperoleh IP melalui DHCP.

**Console: setiap router, satu per satu.**

Gendo, Yui, Hikari, Asuka, Kaji, Misato, Shigeru, Fuyutsuki, Rei, Mari, Shinji, Kaworu, Kensuke, Ritsuko, Makoto, Maya, dan Toji.

```sh
sh /root/demo-k12/demo.sh cek2
```

Helper menampilkan alamat, nilai forwarding, dan ping ke peer router pada node tersebut. Pemeriksaan seluruh router mencakup 16 link yang diuji dua arah.

### Contoh command mentah pada Gendo

```sh
ip -br -4 addr
cat /proc/sys/net/ipv4/ip_forward
ping -c 2 -W 2 -I eth0 192.217.4.110
```

### Arah sebaliknya pada Yui

```sh
ip -br -4 addr
cat /proc/sys/net/ipv4/ip_forward
ping -c 2 -W 2 -I eth0 192.217.4.109
```

Nilai forwarding yang diharapkan adalah `1`, dengan balasan ping dari setiap peer.

## 3. Routing statis dan ringkasan CIDR

**Tujuan soal:** semua subnet saling terhubung dengan routing statis yang diringkas tepat. Router selain Gendo mempunyai satu default route ke induknya dan rute spesifik ke subnet di bawahnya.

### A. Pengujian lintas cabang

**Console: Armisael.**

```sh
sh /root/demo-k12/demo.sh cek3
```

Isi pemeriksaannya:

```sh
ping -c 2 -W 2 192.217.4.74
ping -c 2 -W 2 192.217.3.130
ping -c 2 -W 2 192.217.2.2
```

Targetnya adalah Lilith, Sachiel, dan Comm-Net.

### B. Tabel rute

**Console: Gendo**, lalu **Shigeru**:

```sh
sh /root/demo-k12/demo.sh rute
```

Isi pemeriksaannya:

```sh
ip -4 route
ip -4 rule
```

### C. Ringkasan yang ditunjukkan pada Gendo

| Subnet asal | Ringkasan | Next hop |
| --- | --- | --- |
| Monolith 192.217.4.80/29 + Radar 192.217.4.88/29 | 192.217.4.80/28 | 192.217.4.130 |
| L08 192.217.4.136/30 + L09 192.217.4.140/30 | 192.217.4.136/29 | 192.217.4.110 |
| L12 192.217.4.152/30 + L13 192.217.4.156/30 | 192.217.4.152/29 | 192.217.4.118 |

## 4. Akses internet, DNS, dan NAT dinamis

**Tujuan soal:** seluruh prefix internal dapat mengakses internet melalui Gendo tanpa mengubah rule ketika IP WAN DHCP berganti. Antar-LAN tetap memakai source asli.

### A. Pengujian internet dan DNS

**Console: Armisael**, lalu **Lilith**:

```sh
sh /root/demo-k12/demo.sh cek4
```

Isi pemeriksaannya:

```sh
cat /etc/resolv.conf
ping -c 2 -W 2 8.8.8.8
ping -c 2 -W 2 deb.debian.org
```

### B. Pemeriksaan NAT dan counter

**Console: Gendo**, setelah ping dari host:

```sh
sh /root/demo-k12/demo.sh cek4
```

Command mentah pemeriksaan:

```sh
ip -br -4 addr
ip -4 route show default
iptables -t nat -S POSTROUTING
iptables -t nat -nvL POSTROUTING --line-numbers
```

Rule yang dicari adalah MASQUERADE dengan sumber `192.217.0.0/16` dan interface keluar `eth8`.

Pada tahap pemeriksaan ini, rule cukup dibaca; tidak perlu ditambahkan kembali menggunakan `-A`.

## 5. Firewall Gendo

**Tujuan soal:** koneksi baru dari NAT1 dibatasi, sementara trafik internal, balasan koneksi, loopback, dan DHCP tetap diizinkan.

### A. Pemeriksaan aturan

**Console: Gendo.**

```sh
sh /root/demo-k12/demo.sh cek5
```

Isi pemeriksaannya:

```sh
iptables -S
iptables -t nat -S
```

Periksa:

- Policy INPUT dan FORWARD adalah DROP.
- Balasan ESTABLISHED,RELATED diizinkan.
- Loopback dan DHCP WAN tetap diizinkan.
- Trafik internal menuju Gendo, antar-LAN, dan menuju internet diizinkan.

### B. Pengujian koneksi yang tetap diizinkan

**Console: Armisael.**

```sh
sh /root/demo-k12/demo.sh cek5
```

Isi pemeriksaannya:

```sh
ping -c 2 -W 2 192.217.4.105
ping -c 2 -W 2 192.217.4.74
ping -c 2 -W 2 8.8.8.8
```

Ketiga target mewakili Gendo, antar-LAN, dan internet.

## 6. IP statis host dan ketahanan setelah restart

**Tujuan soal:** seluruh 25 host mempunyai IP statis serta gateway yang benar, dan konfigurasi tetap aktif setelah restart.

### A. Pemeriksaan sebelum restart

**Console: Unit-01.**

```sh
sh /root/demo-k12/demo.sh cek6
```

Isi pemeriksaannya:

```sh
ip -br -4 addr
ip -4 route
ping -c 2 -W 2 192.217.4.65
tail -n 3 /root/geofront-boot.log
```

### B. Restart melalui GNS3

Lakukan **Stop → Start Unit-01** melalui GNS3.

Router lain tetap menyala. Tunggu console Unit-01 siap, tanpa menjalankan ulang konfigurasi IP secara manual.

### C. Pemeriksaan setelah restart

**Console: Unit-01.**

```sh
sh /root/demo-k12/demo.sh cek6
```

Pastikan IP tetap `192.217.4.66/29`, default gateway tetap `192.217.4.65`, dan ping gateway berhasil.

### D. Referensi alamat seluruh host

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

## 7. Listener MAGI dan pesan Lilith

**Tujuan soal:** memasang `iptables` dan `netcat-traditional` lewat script tiga MAGI, lalu menerima pesan Lilith pada empat layanan.

| Node | IP | Port TCP |
| --- | --- | --- |
| Magi-Casper | 192.217.4.58 | 5000 |
| Magi-Balthasar | 192.217.4.59 | 5000, 5001 |
| Magi-Melchior | 192.217.4.60 | 5000 |

### A. Pengiriman empat pesan

**Console: Lilith.**

```sh
sh /root/demo-k12/demo.sh kirim7
```

Contoh command mentah untuk empat pengiriman:

```sh
nc_binary=$(sh /root/lilith.sh client-bin) || exit 127
tag="DEMO_K12_$(date +%Y%m%d-%H%M%S)_$$"

printf '%s\n' "$tag-magi-casper-5000" |
    "$nc_binary" -q 1 -w 5 192.217.4.58 5000

printf '%s\n' "$tag-magi-balthasar-5000" |
    "$nc_binary" -q 1 -w 5 192.217.4.59 5000

printf '%s\n' "$tag-magi-melchior-5000" |
    "$nc_binary" -q 1 -w 5 192.217.4.60 5000

printf '%s\n' "$tag-magi-balthasar-5001" |
    "$nc_binary" -q 1 -w 5 192.217.4.59 5001
```

### B. Pemeriksaan paket, listener, dan pesan

**Console: Magi-Casper, Magi-Balthasar, dan Magi-Melchior**, masing-masing setelah pengiriman:

```sh
sh /root/demo-k12/demo.sh cek7
```

### C. Command mentah pada Casper

```sh
dpkg-query -W -f='${binary:Package}: ${Status}\n' iptables netcat-traditional
ss -ltnp
tail -n 6 /root/listeners/magi-casper-5000.received.log
```

### D. Command mentah pada Balthasar

```sh
dpkg-query -W -f='${binary:Package}: ${Status}\n' iptables netcat-traditional
ss -ltnp
tail -n 6 /root/listeners/magi-balthasar-5000.received.log
tail -n 6 /root/listeners/magi-balthasar-5001.received.log
```

### E. Command mentah pada Melchior

```sh
dpkg-query -W -f='${binary:Package}: ${Status}\n' iptables netcat-traditional
ss -ltnp
tail -n 6 /root/listeners/magi-melchior-5000.received.log
```

Cocokkan tag pesan baru pada penerima dengan tag yang dikirim Lilith.

## 8. Banner layanan normal dan port tertutup

**Tujuan soal:** mengenali layanan normal Pen-Pen dan Tokyo3-Core, serta membedakan port aktif dengan port yang tidak melayani koneksi.

**Console: Lilith.**

```sh
sh /root/demo-k12/demo.sh cek8
```

### A. Command mentah untuk tiga banner

```sh
nc_binary=$(sh /root/lilith.sh client-bin) || exit 127

printf '\n' | "$nc_binary" -q 1 -w 5 192.217.3.195 80
printf '\n' | "$nc_binary" -q 1 -w 5 192.217.4.106 80
printf '\n' | "$nc_binary" -q 1 -w 5 192.217.4.106 8080
```

| Tujuan | Banner |
| --- | --- |
| Pen-Pen port 80 | Welcome to Pen-Pen |
| Tokyo3-Core port 80 | Welcome to Tokyo3-Core |
| Tokyo3-Core port 8080 | syifa imutz |

### B. Command mentah untuk port 22 kedua server

```sh
for address in 192.217.3.195 192.217.4.106; do
    start=$(date +%s)

    if "$nc_binary" -q 1 -w 5 "$address" 22 < /dev/null; then
        rc=0
    else
        rc=$?
    fi

    end=$(date +%s)
    echo "PORT22=$address CLOSED_EXIT=$rc DURATION=$((end-start))"
done
```

Port 22 diharapkan gagal segera: exit bukan nol dan durasi singkat, bukan menunggu timeout penuh.

## 9. Gangguan routing Shigeru

**Tujuan soal:** menemukan semua penyebab kerusakan routing dan membuktikan keadaan sebelum, saat rusak, serta setelah pulih.

### A. Kondisi awal

**Console: Lilith.**

```sh
sh /root/demo-k12/demo.sh cek9
```

Ping Armisael harus berhasil.

**Console: Shigeru.**

```sh
sh /root/demo-k12/demo.sh cek9
```

### B. Jalankan gangguan

**Console: Shigeru.**

```sh
sh /root/demo-k12/demo.sh rusak9
sh /root/demo-k12/demo.sh cek9
```

Periksa empat perubahan:

- Forwarding menjadi 0.
- Default route salah menuju Makoto.
- Blackhole subnet Dogma `192.217.4.72/29`.
- Rule priority 90 menuju table 100 yang berisi unreachable default.

### C. Pengujian saat rusak

**Console: Lilith.**

```sh
sh /root/demo-k12/demo.sh cek9
```

Ping Armisael diharapkan gagal.

**Console: Armisael.**

```sh
sh /root/demo-k12/demo.sh cek9
```

Ping gateway lokal `192.217.4.81` harus tetap berhasil.

### D. Pulihkan semua penyebab

**Console: Shigeru.**

```sh
sh /root/demo-k12/demo.sh pulih9
sh /root/demo-k12/demo.sh cek9
```

Command pemeriksaan mentah:

```sh
cat /proc/sys/net/ipv4/ip_forward
ip -4 route
ip -4 rule
ip -4 route show table 100 2>/dev/null || true
```

### E. Pengujian setelah pulih

**Console: Lilith.**

```sh
sh /root/demo-k12/demo.sh cek9
```

Ping Armisael harus kembali berhasil.

**Console: Armisael**, periksa arah balik dan internet:

```sh
ping -c 2 -W 2 192.217.4.74
ping -c 2 -W 2 8.8.8.8
```

## 10. Gangguan NAT Cage di Misato dan Gendo

**Tujuan soal:** menjelaskan mengapa tiga Unit Cage kehilangan internet tetapi antar-LAN tetap berjalan dan Spy tidak terpengaruh, lalu menunjukkan titik translasi source.

### A. Kondisi awal

**Console: Unit-01**, lalu **Spy**, masing-masing:

```sh
sh /root/demo-k12/demo.sh cek10
```

Ping Lilith dan `8.8.8.8` harus berhasil.

### B. Jalankan gangguan pada kedua router

**Console: Misato.**

```sh
sh /root/demo-k12/demo.sh rusak10
sh /root/demo-k12/demo.sh cek10
```

**Console: Gendo.**

```sh
sh /root/demo-k12/demo.sh rusak10
sh /root/demo-k12/demo.sh cek10
```

### C. Pengujian saat rusak

**Console: Unit-01, Unit-02, dan Unit-00**, masing-masing:

```sh
sh /root/demo-k12/demo.sh cek10
```

Ping Lilith tetap berhasil, sedangkan ping `8.8.8.8` diharapkan gagal.

**Console: Spy.**

```sh
sh /root/demo-k12/demo.sh cek10
```

Spy harus tetap dapat mengakses internet.

### D. Perbaikan pertama: Misato saja

**Console: Misato.**

```sh
sh /root/demo-k12/demo.sh pulih10
```

**Console: Gendo**, bersihkan state Cage tanpa menghapus RETURN:

```sh
GEOFRONT_FIXED_ROLE=gendo sh /root/demo-k12/geofront.sh clear-cage
```

### E. Pengujian tahap antara

**Console: Unit-01.**

```sh
sh /root/demo-k12/demo.sh cek10
```

Internet masih diharapkan gagal selama RETURN Gendo aktif.

**Console: Gendo.**

```sh
sh /root/demo-k12/demo.sh cek10
```

Tunjukkan bahwa rule RETURN Cage masih berada sebelum MASQUERADE. Counter RETURN dapat naik setelah source Cage kembali asli.

### F. Perbaikan kedua: Gendo

**Console: Gendo.**

```sh
sh /root/demo-k12/demo.sh pulih10
sh /root/demo-k12/demo.sh cek10
```

### G. Pengujian setelah kedua router pulih

**Console: Unit-01, Unit-02, Unit-00, dan Spy**, masing-masing:

```sh
sh /root/demo-k12/demo.sh cek10
```

Ping Lilith dan internet harus kembali berhasil.

### H. Tunjukkan titik translasi source

**Console: Gendo.**

```sh
sh /root/demo-k12/demo.sh translasi10
```

Saat muncul pesan capture aktif, segera jalankan di **console Unit-01**:

```sh
ping -c 3 -W 2 8.8.8.8
```

Setelah capture 20 detik selesai, kembali ke console Gendo.

Bandingkan:

- Sisi internal `eth4`: source masih `192.217.4.66`.
- Sisi WAN `eth8`: source menjadi IP WAN Gendo saat ini.
- Tuple conntrack: alamat asli Unit-01 dan alamat hasil pemetaan NAT.

IP WAN dibaca dari keadaan saat demo; tidak harus sama dengan sesi sebelumnya.

## Cek akhir

Pastikan seluruh gangguan sudah dipulihkan.

**Console: Shigeru.**

```sh
sh /root/demo-k12/demo.sh pulih9
```

**Console: Misato**, lalu **Gendo**, masing-masing:

```sh
sh /root/demo-k12/demo.sh pulih10
```

**Console: Unit-01 dan Spy**, masing-masing:

```sh
sh /root/demo-k12/demo.sh cek10
```
