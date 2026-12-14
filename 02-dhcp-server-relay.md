# 02 — DHCP Server dan DHCP Relay (ip helper-address) di Cisco Packet Tracer

> Lanjutan dari materi **01 — Routing Static**. Kalau ada istilah yang lupa (IP, mask, gateway, routing table, next hop), baca lagi bagian 1 di file sebelumnya.

---

## Daftar Isi

1. [Konsep DHCP](#1-konsep-dhcp)
2. [Tujuan praktik](#2-tujuan-praktik)
3. [Gambar topologi](#3-gambar-topologi)
4. [Tabel pengalamatan IP](#4-tabel-pengalamatan-ip)
5. [Langkah 1 — Menyiapkan perangkat](#5-langkah-1--menyiapkan-perangkat)
6. [Langkah 2 — Menyambungkan kabel](#6-langkah-2--menyambungkan-kabel)
7. [Langkah 3 — Memberi IP pada interface router](#7-langkah-3--memberi-ip-pada-interface-router)
8. [Langkah 4 — Membuat routing static](#8-langkah-4--membuat-routing-static)
9. [Langkah 5 — Memberi IP static pada server](#9-langkah-5--memberi-ip-static-pada-server)
10. [Langkah 6 — Mengaktifkan layanan DHCP di server](#10-langkah-6--mengaktifkan-layanan-dhcp-di-server)
11. [Langkah 7 — Memasang ip helper-address di router](#11-langkah-7--memasang-ip-helper-address-di-router)
12. [Langkah 8 — PC meminta IP lewat DHCP](#12-langkah-8--pc-meminta-ip-lewat-dhcp)
13. [Langkah 9 — Menguji dan menyimpan](#13-langkah-9--menguji-dan-menyimpan)
14. [Troubleshooting](#14-troubleshooting)
15. [Ringkasan perintah](#15-ringkasan-perintah)

---

## 1. Konsep DHCP

**DHCP (Dynamic Host Configuration Protocol)** adalah layanan yang membagikan IP secara **otomatis** ke perangkat. Di materi 01 kita mengetik IP PC satu per satu (static). Dengan DHCP, PC cukup diset ke "DHCP" dan langsung mendapat IP, subnet mask, default gateway, dan DNS dari server.

**Proses DHCP disebut DORA** (4 langkah):

| Langkah | Nama | Siapa ke siapa | Isinya |
|---|---|---|---|
| 1 | **D**iscover | PC → semua (broadcast) | "Ada server DHCP di sini? Saya butuh IP." |
| 2 | **O**ffer | Server → PC | "Saya punya IP 192.168.10.11, mau?" |
| 3 | **R**equest | PC → server | "Ya, saya ambil IP itu." |
| 4 | **A**cknowledge | Server → PC | "Oke, IP itu resmi milikmu." |

**Masalahnya:** pesan Discover dikirim sebagai **broadcast**, dan **router tidak meneruskan broadcast** ke jaringan lain. Jadi kalau server DHCP berada di jaringan yang berbeda dengan PC, permintaan PC berhenti di router dan tidak pernah sampai ke server.

**Solusinya: DHCP Relay** dengan perintah `ip helper-address`. Perintah ini dipasang di interface router yang menghadap ke PC. Artinya: "Kalau ada broadcast DHCP masuk ke interface ini, ubah jadi paket biasa (unicast) dan kirimkan ke IP server DHCP ini."

> Analogi: PC berteriak di dalam ruangan "Siapa yang bisa kasih saya nomor?" Teriakan tidak bisa menembus dinding (router). `ip helper-address` itu seperti resepsionis di pintu yang mendengar teriakan itu, lalu menelepon langsung ke kantor DHCP di gedung lain.

**DHCP Pool** adalah "persediaan IP" di server untuk satu jaringan. Satu pool berisi: jaringan mana, IP awal yang dibagikan, berapa banyak, gateway, dan DNS. Server tahu pool mana yang harus dipakai dari IP interface router yang meneruskan permintaan (misalnya permintaan datang lewat 192.168.10.1, maka server memakai pool yang gateway-nya 192.168.10.1).

---

## 2. Tujuan praktik

- Dua jaringan PC (`192.168.10.0` dan `192.168.20.0`) **tidak diberi IP manual**, melainkan mendapat IP dari DHCP.
- Dua server DHCP berada di jaringan sendiri-sendiri (`192.168.30.0` dan `192.168.40.0`).
- Setiap server punya pool untuk **kedua** jaringan PC, sehingga kalau satu server mati, server lain masih bisa melayani.
- Router meneruskan permintaan DHCP dengan `ip helper-address`.
- Semua jaringan terhubung dengan routing static.

---

## 3. Gambar topologi

Router 2911 punya tiga port Gigabit: G0/0, G0/1, G0/2. G0/0 untuk sesama router, G0/1 ke switch (PC), dan G0/2 ke server.

```
   PC0        PC1                                         PC2        PC3
  (DHCP)     (DHCP)                                      (DHCP)     (DHCP)
    |          |                                           |          |
  Fa0/1      Fa0/2                                       Fa0/1      Fa0/2
     \        /                                             \        /
    [ Switch0 2960 ]                                       [ Switch1 2960 ]
         Gig0/1                                                 Gig0/1
           |                                                      |
         G0/1 192.168.10.1                          192.168.20.1 G0/1
      [ Router0 2911 ] G0/0 ------------------------- G0/0 [ Router1 2911 ]
         G0/2      10.10.10.10                10.10.10.20       G0/2
     192.168.30.1                                          192.168.40.1
           |                                                      |
      [ Server0 ]                                            [ Server1 ]
     192.168.30.10                                          192.168.40.10
```

Ada **lima jaringan**:

| Jaringan | Isinya |
|---|---|
| `192.168.10.0/24` | PC0, PC1, Switch0, Router0 G0/1 |
| `192.168.20.0/24` | PC2, PC3, Switch1, Router1 G0/1 |
| `192.168.30.0/24` | Server0, Router0 G0/2 |
| `192.168.40.0/24` | Server1, Router1 G0/2 |
| `10.10.10.0/24` | Kabel antar-router |

> **Kenapa server tidak dicolok ke switch saja?** Karena switch hanya untuk satu jaringan. Switch0 berisi jaringan 192.168.10.0, sedangkan server memakai 192.168.30.0. Kalau server dicolok ke Switch0 dengan IP 192.168.30.10, server tidak bisa berkomunikasi dengan benar. Maka server disambung langsung ke port router G0/2 yang memang jaringannya 192.168.30.0.

---

## 4. Tabel pengalamatan IP

| Perangkat | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| Router0 (R1) | G0/0 | 10.10.10.10 | 255.255.255.0 | — |
| Router0 (R1) | G0/1 | 192.168.10.1 | 255.255.255.0 | — |
| Router0 (R1) | G0/2 | 192.168.30.1 | 255.255.255.0 | — |
| Router1 (R2) | G0/0 | 10.10.10.20 | 255.255.255.0 | — |
| Router1 (R2) | G0/1 | 192.168.20.1 | 255.255.255.0 | — |
| Router1 (R2) | G0/2 | 192.168.40.1 | 255.255.255.0 | — |
| Server0 | NIC | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| Server1 | NIC | 192.168.40.10 | 255.255.255.0 | 192.168.40.1 |
| PC0–PC1 | NIC | DHCP (dari 192.168.10.0) | otomatis | otomatis (192.168.10.1) |
| PC2–PC3 | NIC | DHCP (dari 192.168.20.0) | otomatis | otomatis (192.168.20.1) |

> **Catatan dari catatan asli:** di catatan awal tertulis helper-address `192.168.40.1`. Itu IP **router**, bukan server. Helper-address harus menunjuk ke **IP server DHCP**, jadi yang benar adalah `192.168.40.10`.

---

## 5. Langkah 1 — Menyiapkan perangkat

Di bagian bawah kiri Packet Tracer:

1. **Network Devices → Routers → 2911**: taruh **2 router**.
2. **Network Devices → Switches → 2960**: taruh **2 switch**.
3. **End Devices → End Devices → PC**: taruh **4 PC**.
4. **End Devices → End Devices → Server**: taruh **2 server**.

Atur posisinya seperti topologi: Server0 di bawah Router0, Server1 di bawah Router1.

---

## 6. Langkah 2 — Menyambungkan kabel

Ingat aturannya: **beda jenis = Straight-Through, sama jenis = Cross-Over**.

Khusus **Router ↔ Server** (atau Router ↔ PC) dipakai **Cross-Over**. Kenapa? Router dan PC/server sama-sama perangkat "ujung" yang memakai pasangan kabel kirim-terima yang sama, jadi perlu disilang. Ini pengecualian yang sering membingungkan, jadi catat baik-baik.

| Dari | Port | Ke | Port | Kabel |
|---|---|---|---|---|
| Router0 | GigabitEthernet0/0 | Router1 | GigabitEthernet0/0 | Cross-Over |
| Router0 | GigabitEthernet0/1 | Switch0 | GigabitEthernet0/1 | Straight-Through |
| Router0 | GigabitEthernet0/2 | Server0 | FastEthernet0 | Cross-Over |
| Router1 | GigabitEthernet0/1 | Switch1 | GigabitEthernet0/1 | Straight-Through |
| Router1 | GigabitEthernet0/2 | Server1 | FastEthernet0 | Cross-Over |
| PC0 | FastEthernet0 | Switch0 | FastEthernet0/1 | Straight-Through |
| PC1 | FastEthernet0 | Switch0 | FastEthernet0/2 | Straight-Through |
| PC2 | FastEthernet0 | Switch1 | FastEthernet0/1 | Straight-Through |
| PC3 | FastEthernet0 | Switch1 | FastEthernet0/2 | Straight-Through |

> Port router masih merah. Normal, nanti dinyalakan.

---

## 7. Langkah 3 — Memberi IP pada interface router

Sama seperti materi 01, tapi sekarang ada interface ketiga, **G0/2**.

### Cara A — Lewat tab Config (GUI)

**Router0:** tab **Config** → **INTERFACE**

| Interface | Port Status | IPv4 Address | Subnet Mask |
|---|---|---|---|
| GigabitEthernet0/0 | On | 10.10.10.10 | 255.255.255.0 (ganti dari 255.0.0.0) |
| GigabitEthernet0/1 | On | 192.168.10.1 | 255.255.255.0 |
| GigabitEthernet0/2 | On | 192.168.30.1 | 255.255.255.0 |

**Router1:** tab **Config** → **INTERFACE**

| Interface | Port Status | IPv4 Address | Subnet Mask |
|---|---|---|---|
| GigabitEthernet0/0 | On | 10.10.10.20 | 255.255.255.0 |
| GigabitEthernet0/1 | On | 192.168.20.1 | 255.255.255.0 |
| GigabitEthernet0/2 | On | 192.168.40.1 | 255.255.255.0 |

### Cara B — Lewat tab CLI

Kalau muncul pertanyaan *initial configuration dialog*, jawab `no`.

**R1 (Router0):**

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
R1(config-if)# exit
R1(config)# interface g0/2
R1(config-if)# ip address 192.168.30.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# end
```

**R2 (Router1):**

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
R2(config-if)# exit
R2(config)# interface g0/2
R2(config-if)# ip address 192.168.40.1 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# end
```

### Cek

```
R1# show ip interface brief
```

G0/0, G0/1, G0/2 harus **up / up**.

> Kalau G0/2 masih **down/down** padahal sudah `no shutdown`, biasanya karena server belum diberi IP atau kabelnya salah jenis. Lanjutkan dulu ke langkah server, nanti cek lagi.

---

## 8. Langkah 4 — Membuat routing static

### Kenapa rutenya lebih banyak dari materi 01?

Di catatan awal hanya ada rute ke `192.168.10.0` dan `192.168.20.0`. Itu **belum cukup** untuk topologi ini. Coba pikirkan:

- PC0 (jaringan 10) meminta IP. R1 meneruskannya ke Server1 di `192.168.40.10`. Apakah R1 tahu jalan ke `192.168.40.0`? **Tidak**, karena jaringan itu tersambung ke R2.
- Server1 membalas ke `192.168.10.1`. Apakah R2 tahu jalan ke `192.168.10.0`? Perlu rute juga.

Prinsipnya: **setiap router harus tahu semua jaringan yang tidak tersambung langsung kepadanya.**

| Router | Jaringan yang langsung tersambung (C) | Jaringan yang harus diajari (S) |
|---|---|---|
| R1 | 10.10.10.0, 192.168.10.0, 192.168.30.0 | **192.168.20.0**, **192.168.40.0** |
| R2 | 10.10.10.0, 192.168.20.0, 192.168.40.0 | **192.168.10.0**, **192.168.30.0** |

### Cara A — Lewat tab Config (GUI)

**Router0 (R1):** tab **Config** → **ROUTING** → **Static**. Masukkan satu per satu, klik **Add** setiap selesai satu rute.

| Network | Mask | Next Hop |
|---|---|---|
| 192.168.20.0 | 255.255.255.0 | 10.10.10.20 |
| 192.168.40.0 | 255.255.255.0 | 10.10.10.20 |

**Router1 (R2):** tab **Config** → **ROUTING** → **Static**.

| Network | Mask | Next Hop |
|---|---|---|
| 192.168.10.0 | 255.255.255.0 | 10.10.10.10 |
| 192.168.30.0 | 255.255.255.0 | 10.10.10.10 |

### Cara B — Lewat tab CLI

**R1:**

```
R1# configure terminal
R1(config)# ip route 192.168.20.0 255.255.255.0 10.10.10.20
R1(config)# ip route 192.168.40.0 255.255.255.0 10.10.10.20
R1(config)# end
```

**R2:**

```
R2# configure terminal
R2(config)# ip route 192.168.10.0 255.255.255.0 10.10.10.10
R2(config)# ip route 192.168.30.0 255.255.255.0 10.10.10.10
R2(config)# end
```

### Cek

```
R1# show ip route
```

Harus terlihat (selain baris C dan L):

```
S    192.168.20.0/24 [1/0] via 10.10.10.20
S    192.168.40.0/24 [1/0] via 10.10.10.20
```

Di R2:

```
S    192.168.10.0/24 [1/0] via 10.10.10.10
S    192.168.30.0/24 [1/0] via 10.10.10.10
```

---

## 9. Langkah 5 — Memberi IP static pada server

Server **tidak boleh** memakai DHCP. Server harus punya IP tetap supaya alamatnya bisa dituju oleh `ip helper-address`.

**Server0:**

1. Klik **Server0** → tab **Desktop** → **IP Configuration**.
2. Pilih **Static**.
3. Isi:
   - **IPv4 Address**: `192.168.30.10`
   - **Subnet Mask**: `255.255.255.0`
   - **Default Gateway**: `192.168.30.1`
   - **DNS Server**: boleh dikosongkan, atau isi `192.168.30.10`

**Server1:**

- **IPv4 Address**: `192.168.40.10`
- **Subnet Mask**: `255.255.255.0`
- **Default Gateway**: `192.168.40.1`

> **Default gateway server sangat penting di praktik ini.** Server harus mengirim balasan DHCP ke jaringan lain (10 dan 20). Tanpa gateway, server tidak tahu harus lewat mana dan PC tidak akan pernah menerima IP.

**Cek dulu sebelum lanjut:** buka **Command Prompt** di Server0, lalu:

```
C:\> ping 192.168.30.1      (gateway sendiri)
C:\> ping 192.168.40.10     (Server1, lewat dua router)
```

Kalau ping ke Server1 berhasil, berarti routing static sudah benar. Kalau gagal, kembali ke Langkah 4.

---

## 10. Langkah 6 — Mengaktifkan layanan DHCP di server

### Gambaran pembagian IP

Karena **kedua server melayani kedua jaringan**, kita harus membagi rentang IP supaya kedua server **tidak membagikan IP yang sama** ke dua PC berbeda (bentrok / IP conflict).

| Server | Pool untuk | Start IP | Jumlah | Rentang yang dibagikan |
|---|---|---|---|---|
| Server0 | 192.168.10.0 | 192.168.10.11 | 50 | 192.168.10.11 – .60 |
| Server0 | 192.168.20.0 | 192.168.20.11 | 50 | 192.168.20.11 – .60 |
| Server1 | 192.168.10.0 | 192.168.10.101 | 50 | 192.168.10.101 – .150 |
| Server1 | 192.168.20.0 | 192.168.20.101 | 50 | 192.168.20.101 – .150 |

> IP .1 sampai .10 sengaja tidak dibagikan, dicadangkan untuk router dan perangkat yang butuh IP tetap.

### Mengisi pool di Server0

1. Klik **Server0** → tab **Services** → klik **DHCP** di kolom kiri.
2. Pilih **Service: On**.
3. Di bawahnya sudah ada pool bawaan bernama **serverPool**. Pool bawaan ini **tidak bisa dihapus**, jadi kita **ubah** saja menjadi pool untuk jaringan 192.168.10.0:
   - Klik baris **serverPool** di tabel bawah supaya isinya muncul di form.
   - **Pool Name**: biarkan `serverPool`
   - **Default Gateway**: `192.168.10.1`
   - **DNS Server**: `192.168.30.10` (atau `0.0.0.0` kalau tidak memakai DNS)
   - **Start IP Address**: `192.168.10.11`
   - **Subnet Mask**: `255.255.255.0`
   - **Maximum Number of Users**: `50`
   - Klik **Save**.
4. Buat pool baru untuk jaringan 192.168.20.0:
   - **Pool Name**: `LAN20`
   - **Default Gateway**: `192.168.20.1`
   - **DNS Server**: `192.168.30.10`
   - **Start IP Address**: `192.168.20.11`
   - **Subnet Mask**: `255.255.255.0`
   - **Maximum Number of Users**: `50`
   - Klik **Add**.

> **Bedanya Save dan Add:** **Save** menyimpan perubahan pada pool yang sedang dipilih. **Add** membuat pool baru. Kalau mengubah serverPool tapi menekan Add, akan muncul error karena nama sudah dipakai. Kalau membuat pool baru tapi menekan Save, pool lama yang tertimpa.

### Mengisi pool di Server1

1. Klik **Server1** → tab **Services** → **DHCP** → **Service: On**.
2. Ubah **serverPool** (klik barisnya, lalu **Save**):
   - **Default Gateway**: `192.168.10.1`
   - **DNS Server**: `192.168.40.10`
   - **Start IP Address**: `192.168.10.101`
   - **Subnet Mask**: `255.255.255.0`
   - **Maximum Number of Users**: `50`
3. Tambah pool baru (**Add**):
   - **Pool Name**: `LAN20`
   - **Default Gateway**: `192.168.20.1`
   - **DNS Server**: `192.168.40.10`
   - **Start IP Address**: `192.168.20.101`
   - **Subnet Mask**: `255.255.255.0`
   - **Maximum Number of Users**: `50`

### Kenapa Default Gateway di pool itu penting?

Server memilih pool berdasarkan **IP interface router yang meneruskan permintaan**. Permintaan dari PC0 diteruskan oleh R1 lewat interface `192.168.10.1`, jadi server mencari pool yang gateway/jaringannya `192.168.10.x`. Kalau gateway di pool salah ketik, server tidak menemukan pool yang cocok dan PC tidak mendapat IP.

> Kita **tidak** membuat pool untuk jaringan 192.168.30.0 dan 192.168.40.0, karena di jaringan itu hanya ada server yang sudah memakai IP static.

---

## 11. Langkah 7 — Memasang ip helper-address di router

`ip helper-address` **hanya bisa lewat CLI**, tidak ada di tab Config.

Perintah ini dipasang di interface yang menghadap ke **PC** (yang menerima broadcast DHCP), yaitu:

- R1 → G0/1 (`192.168.10.1`)
- R2 → G0/1 (`192.168.20.1`)

Kita pasang **dua helper** di setiap interface, menunjuk ke kedua server. Router akan meneruskan setiap permintaan DHCP ke kedua server sekaligus, dan PC mengambil tawaran yang paling cepat datang.

**R1:**

```
R1# configure terminal
R1(config)# interface g0/1
R1(config-if)# ip helper-address 192.168.30.10
R1(config-if)# ip helper-address 192.168.40.10
R1(config-if)# end
```

**R2:**

```
R2# configure terminal
R2(config)# interface g0/1
R2(config-if)# ip helper-address 192.168.30.10
R2(config-if)# ip helper-address 192.168.40.10
R2(config-if)# end
```

> **Kesalahan umum:**
> - Memasang helper di G0/0 atau G0/2. Salah, harus di interface yang terhubung ke PC (G0/1).
> - Mengisi helper dengan IP router (`192.168.40.1`). Salah, harus IP **server** (`192.168.40.10`).

### Cek

```
R1# show running-config
```

Cari bagian ini:

```
interface GigabitEthernet0/1
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 192.168.30.10
 ip helper-address 192.168.40.10
```

---

## 12. Langkah 8 — PC meminta IP lewat DHCP

1. Klik **PC0** → tab **Desktop** → **IP Configuration**.
2. Pilih **DHCP**.
3. Tunggu beberapa detik. Akan muncul tulisan:
   - **DHCP request successful.** → berhasil. IP, mask, gateway, DNS terisi otomatis.
   - **DHCP failed. APIPA is being used.** → gagal, PC mendapat IP `169.254.x.x` (IP darurat). Lihat bagian Troubleshooting.
4. Ulangi untuk PC1, PC2, PC3.

**Contoh hasil yang diharapkan:**

| PC | IP yang didapat (contoh) | Gateway | Dari server |
|---|---|---|---|
| PC0 | 192.168.10.11 atau 192.168.10.101 | 192.168.10.1 | Server0 atau Server1 |
| PC1 | 192.168.10.12 atau 192.168.10.102 | 192.168.10.1 | Server0 atau Server1 |
| PC2 | 192.168.20.11 atau 192.168.20.101 | 192.168.20.1 | Server0 atau Server1 |
| PC3 | 192.168.20.12 atau 192.168.20.102 | 192.168.20.1 | Server0 atau Server1 |

> Dari IP-nya kamu bisa tahu server mana yang melayani: kalau angka belakangnya **.11–.60** berarti Server0, kalau **.101–.150** berarti Server1. Ini juga cara memastikan pembagian rentang sudah benar.

Cek di **Command Prompt** PC:

```
C:\> ipconfig /all
```

Lihat baris **DHCP Server** untuk tahu IP server yang memberikan alamat.

Kalau ingin minta IP ulang:

```
C:\> ipconfig /release
C:\> ipconfig /renew
```

---

## 13. Langkah 9 — Menguji dan menyimpan

### Uji ping

Dari PC0:

```
C:\> ping 192.168.10.1      (gateway)
C:\> ping 192.168.30.10     (Server0)
C:\> ping 192.168.40.10     (Server1, lewat 2 router)
C:\> ping <IP PC2>          (lihat IP PC2 dengan ipconfig di PC2)
```

### Uji redundansi (kenapa pakai dua server)

1. Klik **Server0** → **Services** → **DHCP** → **Service: Off**.
2. Di PC0: `ipconfig /release` lalu `ipconfig /renew`.
3. PC0 seharusnya tetap mendapat IP, kali ini dari Server1 (rentang .101–.150).
4. Nyalakan kembali Server0.

### Melihat proses DORA di mode Simulation

1. Klik **Simulation** di pojok kanan bawah.
2. Di **Edit Filters**, centang hanya **DHCP** supaya tampilan tidak ramai.
3. Di PC0, ganti IP Configuration ke **Static** lalu kembali ke **DHCP**.
4. Klik **Play** / **Capture/Forward**. Perhatikan amplop DHCP:
   - Berangkat dari PC0 ke switch, lalu ke R1 (Discover, broadcast).
   - R1 mengirimkannya ke Server0 dan Server1 (sudah jadi unicast karena helper-address).
   - Server membalas Offer ke R1, R1 meneruskannya ke PC0, dan seterusnya sampai Acknowledge.
5. Klik amplop di Event List untuk melihat isinya per lapisan OSI.

Kembali ke **Realtime** setelah selesai.

### Simpan

Di R1 dan R2:

```
R1# write memory
```

Lalu **File → Save As** → misalnya `02-dhcp-server-relay.pkt`.

---

## 14. Troubleshooting

| Gejala | Kemungkinan penyebab | Cara cek / perbaiki |
|---|---|---|
| PC dapat IP 169.254.x.x (APIPA) | Permintaan DHCP tidak sampai / balasan tidak kembali | Periksa satu per satu baris di bawah |
| PC gagal DHCP, padahal semua sudah benar | Packet Tracer kadang lambat | Pilih Static lalu DHCP lagi, atau klik **Fast Forward Time** beberapa kali |
| Helper-address tidak ada efeknya | Dipasang di interface yang salah | Harus di G0/1 (menghadap PC), cek `show running-config` |
| Helper menunjuk ke 192.168.40.1 | Salah IP | Ganti ke IP server `192.168.40.10` (hapus yang salah dengan `no ip helper-address 192.168.40.1`) |
| Hanya server lokal yang melayani, server jauh tidak | Rute ke jaringan server jauh belum ada | R1 butuh rute ke 192.168.40.0, R2 butuh rute ke 192.168.30.0 |
| Server tidak bisa membalas | Default gateway server kosong/salah | Server0 gateway 192.168.30.1, Server1 gateway 192.168.40.1 |
| DHCP Service lupa dinyalakan | Service masih Off | Services → DHCP → **On** |
| PC jaringan 20 tidak dapat IP, jaringan 10 bisa | Pool LAN20 belum dibuat atau gateway pool salah | Cek pool di kedua server, gateway harus 192.168.20.1 |
| Dua PC mendapat IP sama / IP conflict | Rentang pool kedua server tumpang tindih | Bedakan Start IP: Server0 mulai .11, Server1 mulai .101 |
| G0/2 router down/down | Kabel ke server salah jenis atau server belum diberi IP | Pakai Cross-Over, isi IP server |

**Perintah cek yang berguna:**

```
show ip interface brief     → status interface
show ip route               → apakah semua 5 jaringan dikenal
show running-config         → cek ip helper-address
```

Di PC/server:

```
ipconfig /all               → lihat IP dan DHCP Server
ipconfig /release           → lepas IP
ipconfig /renew             → minta IP baru
```

**Urutan berpikir kalau DHCP gagal:**

1. Apakah server bisa ping gateway-nya sendiri?
2. Apakah server bisa ping interface router yang menghadap PC (192.168.10.1 dan 192.168.20.1)? Kalau tidak, masalahnya di routing.
3. Apakah DHCP service server On dan pool-nya benar?
4. Apakah helper-address ada di interface yang benar dan menunjuk ke IP server yang benar?

---

## 15. Ringkasan perintah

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
 ip helper-address 192.168.30.10
 ip helper-address 192.168.40.10
 no shutdown
exit
interface g0/2
 ip address 192.168.30.1 255.255.255.0
 no shutdown
exit
ip route 192.168.20.0 255.255.255.0 10.10.10.20
ip route 192.168.40.0 255.255.255.0 10.10.10.20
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
 ip helper-address 192.168.30.10
 ip helper-address 192.168.40.10
 no shutdown
exit
interface g0/2
 ip address 192.168.40.1 255.255.255.0
 no shutdown
exit
ip route 192.168.10.0 255.255.255.0 10.10.10.10
ip route 192.168.30.0 255.255.255.0 10.10.10.10
end
write memory
```

**Server (GUI):**

| | Server0 | Server1 |
|---|---|---|
| IP / Mask / Gateway | 192.168.30.10 / 255.255.255.0 / 192.168.30.1 | 192.168.40.10 / 255.255.255.0 / 192.168.40.1 |
| DHCP Service | On | On |
| Pool jaringan 10 | GW 192.168.10.1, start .11, 50 user | GW 192.168.10.1, start .101, 50 user |
| Pool jaringan 20 | GW 192.168.20.1, start .11, 50 user | GW 192.168.20.1, start .101, 50 user |

**Inti yang harus diingat:**

1. DHCP membagikan IP otomatis lewat proses DORA (Discover, Offer, Request, Acknowledge).
2. Discover adalah broadcast, dan router tidak meneruskan broadcast.
3. `ip helper-address <IP server>` dipasang di interface router yang menghadap PC agar permintaan DHCP diteruskan ke server di jaringan lain.
4. Server wajib punya IP static dan default gateway.
5. Gateway di pool harus sama dengan IP interface router di jaringan PC tersebut.
6. Routing harus mencakup **semua** jaringan, termasuk jaringan server.
7. Kalau ada dua server untuk jaringan yang sama, bedakan rentang IP-nya.
