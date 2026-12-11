# 01 — Routing Static di Cisco Packet Tracer

> Catatan belajar untuk mengingat kembali dari nol. Ditulis pelan-pelan, langkah demi langkah, supaya bisa diikuti walaupun sudah bertahun-tahun tidak menyentuh Cisco.

---

## Daftar Isi

1. [Konsep dasar yang perlu diingat lagi](#1-konsep-dasar-yang-perlu-diingat-lagi)
2. [Tujuan praktik](#2-tujuan-praktik)
3. [Gambar topologi](#3-gambar-topologi)
4. [Tabel pengalamatan IP](#4-tabel-pengalamatan-ip)
5. [Langkah 1 — Menyiapkan perangkat](#5-langkah-1--menyiapkan-perangkat)
6. [Langkah 2 — Menyambungkan kabel](#6-langkah-2--menyambungkan-kabel)
7. [Langkah 3 — Memberi IP pada interface router](#7-langkah-3--memberi-ip-pada-interface-router)
8. [Langkah 4 — Memberi IP pada PC](#8-langkah-4--memberi-ip-pada-pc)
9. [Langkah 5 — Membuat routing static](#9-langkah-5--membuat-routing-static)
10. [Langkah 6 — Menguji koneksi](#10-langkah-6--menguji-koneksi)
11. [Langkah 7 — Menyimpan konfigurasi](#11-langkah-7--menyimpan-konfigurasi)
12. [Troubleshooting](#12-troubleshooting)
13. [Ringkasan perintah](#13-ringkasan-perintah)

---

## 1. Konsep dasar yang perlu diingat lagi

Sebelum praktik, ingat lagi beberapa istilah ini:

**IP Address** adalah alamat sebuah perangkat di jaringan, contohnya `192.168.10.10`. Setiap perangkat dalam satu jaringan harus punya IP yang berbeda.

**Subnet mask** menentukan bagian mana dari IP yang merupakan "nama jaringan" dan bagian mana yang merupakan "nomor perangkat". Dengan mask `255.255.255.0` (sering ditulis `/24`), tiga angka pertama adalah jaringan dan angka terakhir adalah perangkat. Jadi `192.168.10.10` dan `192.168.10.11` berada di jaringan yang sama, yaitu `192.168.10.0`.

**Network address** adalah alamat jaringannya itu sendiri, angka terakhirnya 0. Contoh: `192.168.10.0`. Alamat ini tidak dipakai oleh perangkat mana pun.

**Switch** menghubungkan perangkat-perangkat di **jaringan yang sama**. Switch tidak bisa menghubungkan dua jaringan yang berbeda.

**Router** menghubungkan **jaringan yang berbeda**. Router punya beberapa "pintu" yang disebut **interface** (misalnya `GigabitEthernet0/0`, disingkat `G0/0`), dan setiap interface berada di jaringan yang berbeda.

**Default gateway** adalah IP router yang dipakai PC sebagai "pintu keluar" ketika PC ingin mengirim data ke jaringan lain. Biasanya ini adalah IP interface router yang terhubung ke jaringan PC tersebut.

**Routing table** adalah "peta" di dalam router. Router hanya tahu jaringan yang **langsung tersambung** ke interfacenya. Jaringan lain yang jauh **tidak diketahui** oleh router sampai kita memberitahunya.

**Routing static** adalah cara memberitahu router secara **manual**: "kalau mau ke jaringan X, kirim lewat router tetangga yang beralamat Y". Alamat router tetangga itu disebut **next hop**.

> Analogi: Router 1 itu seperti satpam kompleks A. Dia hafal semua rumah di kompleks A, tapi tidak tahu jalan ke kompleks B. Routing static adalah papan petunjuk yang kita pasang: "Ke kompleks B? Lewat gerbang tetangga di alamat 10.10.10.20."

---

## 2. Tujuan praktik

Membuat dua jaringan yang terpisah (`192.168.10.0` dan `192.168.20.0`), lalu menghubungkannya dengan dua router memakai **routing static**, sehingga PC di jaringan 10 bisa `ping` PC di jaringan 20 dan sebaliknya.

---

## 3. Gambar topologi

```
   PC0          PC1                                   PC2          PC3
192.168.10.10 192.168.10.11                       192.168.20.10 192.168.20.11
     |            |                                     |            |
   Fa0/1        Fa0/2                                 Fa0/1        Fa0/2
     \           /                                      \           /
      [ Switch0 2960 ]                                   [ Switch1 2960 ]
           Gig0/1                                             Gig0/1
             |                                                  |
           G0/1  192.168.10.1                  192.168.20.1   G0/1
        [ Router0 2911 ] G0/0 ------------------- G0/0 [ Router1 2911 ]
                    10.10.10.10              10.10.10.20

   |------ Jaringan 192.168.10.0 ------|-- 10.10.10.0 --|------ Jaringan 192.168.20.0 ------|
```

Ada **tiga jaringan** di topologi ini:

| Jaringan | Isinya |
|---|---|
| `192.168.10.0/24` | PC0, PC1, Switch0, Router0 G0/1 |
| `10.10.10.0/24` | Kabel antar-router (Router0 G0/0 dan Router1 G0/0) |
| `192.168.20.0/24` | PC2, PC3, Switch1, Router1 G0/1 |

> Di Packet Tracer, perangkat pertama otomatis diberi nama **Router0** dan **Router1**. Di catatan ini, Router0 = "Router 1" dan Router1 = "Router 2".

---

## 4. Tabel pengalamatan IP

| Perangkat | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| Router0 (Router 1) | G0/0 | 10.10.10.10 | 255.255.255.0 | — |
| Router0 (Router 1) | G0/1 | 192.168.10.1 | 255.255.255.0 | — |
| Router1 (Router 2) | G0/0 | 10.10.10.20 | 255.255.255.0 | — |
| Router1 (Router 2) | G0/1 | 192.168.20.1 | 255.255.255.0 | — |
| PC0 | NIC | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 | NIC | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC2 | NIC | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC3 | NIC | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |

> Router tidak punya default gateway; router sendiri yang menjadi gateway.
>
> Switch 2960 di praktik ini tidak perlu diberi IP. Cukup dicolok saja, switch langsung bekerja.

---

## 5. Langkah 1 — Menyiapkan perangkat

Buka Cisco Packet Tracer. Di bagian **bawah kiri** layar ada kotak kategori perangkat.

1. **Router**: klik ikon kategori **Network Devices** → **Routers** → pilih **2911**. Klik lalu klik lagi di area kerja (workspace). Ulangi sampai ada **2 router**.
2. **Switch**: klik **Network Devices** → **Switches** → pilih **2960**. Taruh **2 switch**.
3. **PC**: klik **End Devices** → **End Devices** → pilih **PC**. Taruh **4 PC**.

Atur posisinya seperti gambar topologi: PC0 dan PC1 di dekat Switch0 dan Router0 (kiri), PC2 dan PC3 di dekat Switch1 dan Router1 (kanan).

> Tips: arahkan mouse ke ikon perangkat untuk melihat namanya kalau lupa yang mana.

---

## 6. Langkah 2 — Menyambungkan kabel

Klik kategori **Connections** (ikon petir/kabel). Kita pakai dua jenis kabel:

- **Copper Straight-Through** (garis hitam lurus): untuk perangkat **berbeda jenis**, misalnya PC ↔ Switch, Switch ↔ Router.
- **Copper Cross-Over** (garis hitam putus-putus): untuk perangkat **sejenis**, misalnya Router ↔ Router.

> Cara gampang mengingat: beda jenis = straight, sama jenis = cross. Kalau ragu, pakai kabel **petir oranye (Automatically Choose Connection Type)**, Packet Tracer akan memilihkan sendiri. Tapi tetap usahakan paham alasannya.

Cara menyambung: klik jenis kabel → klik perangkat pertama → pilih port → klik perangkat kedua → pilih port.

| Dari | Port | Ke | Port | Kabel |
|---|---|---|---|---|
| Router0 | GigabitEthernet0/0 | Router1 | GigabitEthernet0/0 | Cross-Over |
| Router0 | GigabitEthernet0/1 | Switch0 | GigabitEthernet0/1 | Straight-Through |
| Router1 | GigabitEthernet0/1 | Switch1 | GigabitEthernet0/1 | Straight-Through |
| PC0 | FastEthernet0 | Switch0 | FastEthernet0/1 | Straight-Through |
| PC1 | FastEthernet0 | Switch0 | FastEthernet0/2 | Straight-Through |
| PC2 | FastEthernet0 | Switch1 | FastEthernet0/1 | Straight-Through |
| PC3 | FastEthernet0 | Switch1 | FastEthernet0/2 | Straight-Through |

**Arti warna titik di ujung kabel:**

- **Merah**: port mati. Normal untuk port router sebelum dinyalakan (router 2911 portnya mati secara default).
- **Oranye**: sedang menyesuaikan (biasanya di switch). Tunggu sekitar 30 detik, nanti berubah hijau.
- **Hijau**: tersambung dan aktif.

> Jangan panik kalau port router merah. Itu akan kita nyalakan di langkah berikutnya.

---

## 7. Langkah 3 — Memberi IP pada interface router

Ada **dua cara**: lewat menu grafis (tab **Config**) atau lewat ketikan perintah (tab **CLI**). Pelajari keduanya. Cara GUI enak untuk pemula, tapi di dunia nyata dan di ujian yang dipakai adalah CLI.

### Cara A — Lewat tab Config (GUI)

**Router0:**

1. Klik **Router0** → buka tab **Config**.
2. Di kolom kiri, bagian **INTERFACE**, klik **GigabitEthernet0/0**.
3. Centang **Port Status: On**.
4. Isi **IPv4 Address**: `10.10.10.10`
5. Isi **Subnet Mask**: `255.255.255.0`
   > Packet Tracer akan otomatis mengisi `255.0.0.0` karena 10.x.x.x termasuk kelas A. Hapus dan ganti dengan `255.255.255.0` supaya sama dengan Router1. Yang penting, **kedua ujung kabel antar-router harus memakai mask yang sama**.
6. Klik **GigabitEthernet0/1**, centang **On**, IP `192.168.10.1`, mask `255.255.255.0`.

**Router1:**

1. Klik **Router1** → tab **Config**.
2. **GigabitEthernet0/0**: On, IP `10.10.10.20`, mask `255.255.255.0`.
3. **GigabitEthernet0/1**: On, IP `192.168.20.1`, mask `255.255.255.0`.

Perhatikan bagian bawah jendela Config, ada kotak **Equivalent IOS Commands**. Di sana terlihat perintah CLI yang setara dengan klik yang kamu lakukan. Ini cara bagus untuk belajar CLI.

### Cara B — Lewat tab CLI (perintah)

Klik **Router0** → tab **CLI**. Kalau muncul pertanyaan:

```
Would you like to enter the initial configuration dialog? [yes/no]:
```

ketik `no` lalu Enter. Tekan Enter sekali lagi sampai muncul `Router>`.

**Kenali dulu "tingkatan mode" di router Cisco:**

| Tampilan prompt | Nama mode | Gunanya | Cara masuk |
|---|---|---|---|
| `Router>` | User EXEC | Hanya melihat sedikit info | Default saat masuk |
| `Router#` | Privileged EXEC | Melihat semua info, menyimpan config | ketik `enable` |
| `Router(config)#` | Global Config | Mengubah konfigurasi | ketik `configure terminal` |
| `Router(config-if)#` | Interface Config | Mengatur satu interface | ketik `interface g0/0` |

Untuk mundur satu tingkat ketik `exit`. Untuk langsung kembali ke `Router#` ketik `end`.

**Router0:**

```
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# interface g0/0
R1(config-if)# ip address 10.10.10.10 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface g0/1
R1(config-if)# ip address 192.168.10.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# end
```

**Router1:**

```
Router> enable
Router# configure terminal
Router(config)# hostname R2
R2(config)# interface g0/0
R2(config-if)# ip address 10.10.10.20 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit
R2(config)# interface g0/1
R2(config-if)# ip address 192.168.20.1 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# end
```

**Penjelasan perintah:**

- `hostname R1` mengganti nama router supaya tidak tertukar. Opsional tapi sangat membantu.
- `interface g0/0` masuk ke pengaturan interface GigabitEthernet0/0. `g0/0` adalah singkatan; Cisco menerima singkatan selama tidak ambigu.
- `ip address <IP> <mask>` memberi IP pada interface.
- `no shutdown` **menyalakan** interface. Ini sering terlupa! Tanpa perintah ini interface tetap mati (merah).

> Tips CLI: tekan **Tab** untuk melengkapi perintah otomatis, dan ketik **?** untuk melihat pilihan perintah yang tersedia.

### Cek hasilnya

Di mode `#`, ketik:

```
R1# show ip interface brief
```

Contoh hasil yang benar:

```
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     10.10.10.10     YES manual up                    up
GigabitEthernet0/1     192.168.10.1    YES manual up                    up
GigabitEthernet0/2     unassigned      YES unset  administratively down down
```

Yang penting: kolom **Status** dan **Protocol** untuk G0/0 dan G0/1 harus **up / up**. G0/2 tidak dipakai, jadi wajar kalau down.

---

## 8. Langkah 4 — Memberi IP pada PC

1. Klik **PC0** → tab **Desktop** → klik **IP Configuration**.
2. Pilih **Static** (bukan DHCP).
3. Isi:
   - **IPv4 Address**: `192.168.10.10`
   - **Subnet Mask**: `255.255.255.0` (biasanya terisi otomatis setelah klik kolom mask)
   - **Default Gateway**: `192.168.10.1`
4. Tutup jendela. Packet Tracer menyimpan otomatis, tidak ada tombol Save.

Ulangi untuk PC lain sesuai tabel:

| PC | IP | Mask | Gateway |
|---|---|---|---|
| PC1 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC3 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |

> **Kenapa gateway PC0 adalah 192.168.10.1?** Karena itu IP router yang ada di jaringan PC0. PC0 hanya bisa "bicara" langsung dengan perangkat di jaringan yang sama, jadi pintu keluarnya harus berada di jaringan 192.168.10.0 juga.

---

## 9. Langkah 5 — Membuat routing static

### Kenapa harus dibuat?

Coba dulu, sebelum membuat routing static, lihat routing table R1:

```
R1# show ip route
```

Hasilnya kurang lebih:

```
C    10.10.10.0/24 is directly connected, GigabitEthernet0/0
L    10.10.10.10/32 is directly connected, GigabitEthernet0/0
C    192.168.10.0/24 is directly connected, GigabitEthernet0/1
L    192.168.10.1/32 is directly connected, GigabitEthernet0/1
```

- **C** = Connected, jaringan yang langsung tersambung.
- **L** = Local, IP milik router itu sendiri.

Perhatikan: **tidak ada `192.168.20.0`** di sini. Artinya R1 tidak tahu jalan ke jaringan PC2 dan PC3. Kalau PC0 ping ke PC2, paket sampai di R1 lalu dibuang karena R1 bingung mau dikirim ke mana. Hal yang sama terjadi di R2 untuk jaringan `192.168.10.0`.

Jadi kita perlu memberitahu:

- **R1**: "Untuk ke `192.168.20.0`, kirim ke `10.10.10.20` (R2)."
- **R2**: "Untuk ke `192.168.10.0`, kirim ke `10.10.10.10` (R1)."

> **Aturan penting next hop:** next hop selalu IP **router tetangga** yang berada di jaringan yang sama dengan router kita (di sini jaringan 10.10.10.0). Bukan IP router sendiri, dan bukan IP PC tujuan.

### Cara A — Lewat tab Config (GUI)

**Router0 (R1):**

1. Klik **Router0** → tab **Config**.
2. Di kolom kiri, bagian **ROUTING**, klik **Static**.
3. Isi:
   - **Network**: `192.168.20.0`
   - **Mask**: `255.255.255.0`
   - **Next Hop**: `10.10.10.20`
4. Klik **Add**. Rute akan muncul di daftar **Network Address** di bawahnya.

**Router1 (R2):**

1. Klik **Router1** → tab **Config** → **ROUTING** → **Static**.
2. Isi:
   - **Network**: `192.168.10.0`
   - **Mask**: `255.255.255.0`
   - **Next Hop**: `10.10.10.10`
3. Klik **Add**.

### Cara B — Lewat tab CLI

Format perintahnya:

```
ip route <network tujuan> <mask> <next hop>
```

**R1:**

```
R1# configure terminal
R1(config)# ip route 192.168.20.0 255.255.255.0 10.10.10.20
R1(config)# end
```

**R2:**

```
R2# configure terminal
R2(config)# ip route 192.168.10.0 255.255.255.0 10.10.10.10
R2(config)# end
```

### Cek routing table lagi

```
R1# show ip route
```

Sekarang harus muncul baris baru:

```
S    192.168.20.0/24 [1/0] via 10.10.10.20
```

- **S** = Static, rute yang kita buat manual.
- `[1/0]` = administrative distance 1 / metric 0 (cukup tahu saja: angka 1 berarti rute static sangat dipercaya router).
- `via 10.10.10.20` = lewat next hop R2.

Lakukan juga di R2, harus ada `S 192.168.10.0/24 [1/0] via 10.10.10.10`.

> **Ingat:** routing harus dibuat **di kedua arah**. Kalau hanya R1 yang punya rute, paket dari PC0 bisa sampai ke PC2, tapi balasan dari PC2 tidak bisa pulang, jadi ping tetap gagal.

---

## 10. Langkah 6 — Menguji koneksi

### Tes dengan ping

Klik **PC0** → tab **Desktop** → **Command Prompt**. Lakukan berurutan dari yang dekat ke yang jauh. Kalau ada yang gagal, berhenti dan perbaiki dulu bagian itu.

```
C:\> ping 192.168.10.11     (PC1, satu jaringan, tidak lewat router)
C:\> ping 192.168.10.1      (gateway, Router0 G0/1)
C:\> ping 10.10.10.10       (Router0 G0/0)
C:\> ping 10.10.10.20       (Router1 G0/0, butuh rute balik dari R2)
C:\> ping 192.168.20.1      (Router1 G0/1)
C:\> ping 192.168.20.10     (PC2, tujuan akhir)
```

Contoh hasil berhasil:

```
Reply from 192.168.20.10: bytes=32 time<1ms TTL=126
```

> **Normal kalau ping pertama "Request timed out".** Saat pertama kali, perangkat sedang mencari MAC address tujuan (proses ARP). Ulangi ping, biasanya langsung berhasil.
>
> **TTL=126** artinya paket melewati 2 router (TTL awal PC = 128, berkurang 1 setiap lewat router).

### Tes dengan tracert

```
C:\> tracert 192.168.20.10
```

Hasilnya menunjukkan jalur yang dilewati:

```
1   0 ms   0 ms   0 ms   192.168.10.1
2   0 ms   0 ms   0 ms   10.10.10.20
3   0 ms   0 ms   0 ms   192.168.20.10
```

Dari sini terlihat paket lewat R1 → R2 → PC2. Kalau tracert berhenti di salah satu hop, masalahnya ada di sekitar hop itu.

### Tes dengan mode Simulation (opsional, bagus untuk memahami)

1. Di pojok kanan bawah, klik **Simulation** (sebelahnya **Realtime**).
2. Klik ikon **amplop tertutup (Add Simple PDU)** di toolbar kanan.
3. Klik PC0, lalu klik PC2.
4. Klik **Play** atau **Capture/Forward** untuk melihat amplop bergerak langkah demi langkah.
5. Klik amplop di daftar Event List untuk melihat isi paket di setiap lapisan.

Kembali ke **Realtime** setelah selesai.

---

## 11. Langkah 7 — Menyimpan konfigurasi

Konfigurasi router yang sedang berjalan disimpan di **running-config** (RAM). Kalau router dimatikan, hilang. Agar tersimpan permanen, salin ke **startup-config** (NVRAM).

Di setiap router:

```
R1# copy running-config startup-config
Destination filename [startup-config]?   (tekan Enter)
```

atau cara singkat:

```
R1# write memory
```

Lalu simpan juga file Packet Tracer-nya: **File → Save As** → beri nama, misalnya `01-routing-static.pkt`.

> Atau lewat GUI: tab **Config** → **Settings** → tombol **Save** di bagian NVRAM.

---

## 12. Troubleshooting

| Gejala | Kemungkinan penyebab | Cara cek / perbaiki |
|---|---|---|
| Titik kabel di router merah | Interface belum dinyalakan | `no shutdown` di interface, atau centang **On** di tab Config |
| Titik kabel di switch oranye lama | Switch sedang proses (STP) | Tunggu ±30 detik, atau klik **Fast Forward Time** di pojok kiri bawah |
| PC0 tidak bisa ping PC1 (satu jaringan) | IP/mask PC salah, kabel salah port | Cek IP Configuration, cek kabel |
| PC0 tidak bisa ping gateway 192.168.10.1 | IP gateway salah, interface router mati | `show ip interface brief` di R1 |
| PC0 bisa ping 10.10.10.10 tapi tidak 10.10.10.20 | R2 belum punya rute balik ke 192.168.10.0 | `show ip route` di R2 |
| Ping antar-router 10.10.10.10 ↔ 10.10.10.20 gagal | Mask beda (255.0.0.0 vs 255.255.255.0), kabel salah | Samakan mask, pakai kabel cross-over |
| Rute static tidak muncul di `show ip route` | Next hop salah atau tidak bisa dijangkau | Next hop harus IP router tetangga di jaringan 10.10.10.0 |
| Request timed out di ping pertama saja | Proses ARP | Normal, ping ulang |
| Default gateway PC salah ketik | Paket tidak tahu jalan keluar | Cek IP Configuration di PC |

**Perintah cek yang paling sering dipakai:**

```
show ip interface brief     → status dan IP semua interface
show ip route               → isi routing table
show running-config         → seluruh konfigurasi yang sedang aktif
```

Di PC:

```
ipconfig                    → lihat IP, mask, gateway PC
ping <IP>                   → tes koneksi
tracert <IP>                → lihat jalur paket
```

---

## 13. Ringkasan perintah

**R1 (Router0):**

```
enable
configure terminal
hostname R1
interface g0/0
 ip address 10.10.10.10 255.255.255.0
 no shutdown
exit
interface g0/1
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit
ip route 192.168.20.0 255.255.255.0 10.10.10.20
end
write memory
```

**R2 (Router1):**

```
enable
configure terminal
hostname R2
interface g0/0
 ip address 10.10.10.20 255.255.255.0
 no shutdown
exit
interface g0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit
ip route 192.168.10.0 255.255.255.0 10.10.10.10
end
write memory
```

**Inti yang harus diingat:**

1. Switch = satu jaringan. Router = penghubung antar-jaringan.
2. Interface router harus diberi IP **dan** dinyalakan (`no shutdown`).
3. PC wajib punya default gateway = IP router di jaringannya.
4. Router hanya tahu jaringan yang langsung tersambung; sisanya harus diajari lewat routing.
5. Routing static: `ip route <jaringan tujuan> <mask> <next hop>`.
6. Rute dibuat **dua arah**, di setiap router.
7. Next hop = IP router tetangga.
