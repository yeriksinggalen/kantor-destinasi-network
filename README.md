# Kantor-Destinasi-Network: Simulasi VLAN, DHCP, dan ACL Kantor Pengelola Destinasi Wisata

<p align="center">
  <a href="https://yeriksinggalen.github.io/karya-inovasi/kantor-destinasi/"><img alt="Coba Versi Online" src="https://img.shields.io/badge/Coba%20Versi%20Online-Buka%20Simulasi-2563EB?style=for-the-badge&logo=googlechrome&logoColor=white"></a>
</p>

<p align="center">
  <b>Versi online:</b> <a href="https://yeriksinggalen.github.io/karya-inovasi/kantor-destinasi/">https://yeriksinggalen.github.io/karya-inovasi/kantor-destinasi/</a><br>
  <sub>Latihan membaca ACL antar-VLAN di portal Karya Inovasi, dapat dibuka langsung di peramban tanpa instalasi dan tanpa login. Simulasi lengkap tetap dijalankan dengan Cisco Packet Tracer 9.0.</sub>
</p>

Repositori ini berisi simulasi jaringan kantor pengelola destinasi wisata yang dibuat dengan **Cisco Packet Tracer 9.0**. Simulasi ini memperlihatkan pemisahan jaringan per unit kerja dengan **VLAN**, pembagian alamat otomatis dengan **DHCP**, routing antar-VLAN dengan **router-on-a-stick**, dan pembatasan akses dengan **access control list (ACL)**.

Simulasi ini dipakai sebagai contoh spesifik dalam buku *Sistem Informasi Manajemen* (BUKU SIM), subbab 2.6 *Jaringan Komputer* dan subbab 7.8 *Access Control*.

![Topologi di Packet Tracer](images/01-topologi-packet-tracer.jpg)

## Isi repositori

| Berkas | Keterangan |
|---|---|
| `Kantor-Destinasi-VLAN-ACL.pkt` | Berkas simulasi Packet Tracer 9.0 |
| `config/R-Destinasi.txt` | Konfigurasi router: subinterface, DHCP, ACL |
| `config/SW-Kantor.txt` | Konfigurasi switch: VLAN, trunk, port akses |
| `images/01-topologi-packet-tracer.jpg` | Topologi di Packet Tracer |
| `images/02-uji-acl-loket.jpg` | Uji ping dari PC Loket Tiket |
| `images/03-uji-acl-tamu.jpg` | Uji ping dari Tablet Tamu |
| `images/04-portal-dari-wifi-tamu.jpg` | Portal yang tetap dapat dibuka dari Wi-Fi tamu |
| `images/05-topologi-vlan.png` | Diagram topologi logis VLAN |
| `images/06-matriks-acl.png` | Matriks hak akses antar-VLAN |
| `docs/ALUR-SISTEM.md` | Panduan alur sistem untuk pemula (Mermaid) |

## Skenario

Kantor pengelola destinasi memiliki empat kelompok pengguna, yaitu administrasi dan keuangan, pemasaran, loket tiket, dan wisatawan yang memakai Wi-Fi tamu. Semuanya terhubung ke satu *switch*. Tanpa pemisahan, wisatawan di Wi-Fi tamu berada di jaringan yang sama dengan komputer keuangan. Simulasi ini memisahkan setiap kelompok ke VLAN tersendiri dan mengatur siapa boleh berkomunikasi dengan siapa.

## Rencana VLAN dan alamat

| VLAN | Nama | Jaringan | Gerbang | Perangkat | Port switch |
|---|---|---|---|---|---|
| 10 | ADMIN | 192.168.10.0/24 | 192.168.10.1 | PC Admin | Fa0/3 |
| 20 | PEMASARAN | 192.168.20.0/24 | 192.168.20.1 | PC Pemasaran | Fa0/4 |
| 30 | LOKET | 192.168.30.0/24 | 192.168.30.1 | PC Loket Tiket | Fa0/5 |
| 40 | TAMU | 192.168.40.0/24 | 192.168.40.1 | AP Wi-Fi Tamu (SSID `Tamu-Destinasi`), Tablet Tamu | Fa0/6 |
| 99 | SERVER | 192.168.99.0/24 | 192.168.99.1 | Server Kantor 192.168.99.10 (DNS, web) | Fa0/2 |
| - | Trunk | 802.1Q | - | Router Kantor G0/0/0 | Fa0/1 |

Router membagikan alamat dengan DHCP mulai .11 pada setiap VLAN dan memberikan DNS 192.168.99.10. Server Kantor menyediakan nama `portal.destinasi.local`.

## Aturan ACL

| ACL | Dipasang di | Isi | Tujuan |
|---|---|---|---|
| `LOKET-MASUK` | G0/0/0.30 arah masuk | tolak 192.168.30.0/24 ke 192.168.10.0/24, izinkan lainnya | Komputer loket yang dipakai bergantian tidak dapat menjangkau data administrasi dan keuangan |
| `TAMU-MASUK` | G0/0/0.40 arah masuk | izinkan DHCP, DNS dan HTTP ke 192.168.99.10, tolak ke 192.168.0.0/16, izinkan lainnya | Wisatawan hanya dapat membuka portal dan internet, tidak dapat menjangkau jaringan internal |

![Matriks ACL](images/06-matriks-acl.png)

## Hasil uji

| Dari | Ke | Hasil |
|---|---|---|
| PC Loket Tiket 192.168.30.11 | Server 192.168.99.10 | Berhasil |
| PC Loket Tiket | PC Pemasaran 192.168.20.11 | Berhasil |
| PC Loket Tiket | PC Admin 192.168.10.11 | Ditolak (*Destination host unreachable*) |
| Tablet Tamu 192.168.40.11 | PC Admin | Ditolak |
| Tablet Tamu | Ping ke Server | Ditolak |
| Tablet Tamu | `http://portal.destinasi.local` | Berhasil |

## Cara menjalankan

1. Pasang **Cisco Packet Tracer 9.0** lalu buka `Kantor-Destinasi-VLAN-ACL.pkt`.
2. Klik **Fast Forward Time** beberapa kali agar semua perangkat memperoleh alamat dari DHCP.
3. Buka **PC Loket Tiket** → *Desktop* → *Command Prompt*, lalu jalankan `ping 192.168.10.11` (ditolak) dan `ping 192.168.99.10` (berhasil).
4. Buka **Tablet Tamu** → *Desktop* → *Web Browser*, lalu buka `http://portal.destinasi.local`.
5. Pada router, jalankan `show access-lists` untuk melihat jumlah paket yang cocok dengan setiap aturan.

## Catatan keamanan

- Simulasi ini tidak memakai kata sandi dan tidak berisi kredensial apa pun.
- Wi-Fi tamu sengaja dibuat terbuka untuk pembelajaran. Pada penerapan nyata, gunakan WPA2/WPA3 atau *captive portal*, kata sandi *enable secret* dan SSH pada router dan *switch*, serta matikan port yang tidak dipakai.

## Sitasi

Singgalen, Y. A. (2026). *Kantor-Destinasi-Network: Simulasi VLAN, DHCP, dan access control list kantor pengelola destinasi wisata dengan Cisco Packet Tracer* [Berkas simulasi]. GitHub. https://github.com/yeriksinggalen/kantor-destinasi-network

## Lisensi

MIT. Lihat `LICENSE`.
