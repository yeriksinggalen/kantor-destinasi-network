# Alur Sistem Kantor-Destinasi-Network

## 1. Topologi logis

```mermaid
flowchart TB
  R[Router Kantor<br>G0/0/0.10 .20 .30 .40 .99] ---|trunk 802.1Q| S[Switch Kantor]
  S --- V99[VLAN 99 Server<br>192.168.99.10]
  S --- V10[VLAN 10 Admin]
  S --- V20[VLAN 20 Pemasaran]
  S --- V30[VLAN 30 Loket]
  S --- V40[VLAN 40 Tamu<br>AP Wi-Fi]
```

## 2. Alur paket dari Wi-Fi tamu

```mermaid
sequenceDiagram
  participant T as Tablet Tamu
  participant R as Router (ACL TAMU-MASUK)
  participant S as Server Kantor
  participant A as PC Admin
  T->>R: DHCP Discover
  R-->>T: Alamat 192.168.40.11
  T->>R: DNS portal.destinasi.local
  R->>S: diizinkan (udp 53)
  T->>R: HTTP ke 192.168.99.10
  R->>S: diizinkan (tcp 80)
  T->>R: Ping ke PC Admin
  R-->>T: ditolak (deny 192.168.0.0/16)
```

## 3. Cara membaca ACL

ACL diperiksa dari atas ke bawah. Aturan pertama yang cocok langsung dipakai, dan di akhir setiap ACL terdapat aturan tersirat *deny any*. Karena itu, aturan izin yang spesifik (DHCP, DNS, web) ditulis lebih dulu, lalu penolakan ke jaringan internal, lalu `permit ip any any` agar akses internet tetap berjalan.
