# Dokumentasi Infrastruktur Debian Server di Proxmox dan Berbasis dari Soal LKS ITNSA Dikmen Sidoarjo Tahun 2025

Repository: `dokumentasi-infrastruktur-debian-proxmox`

<div align="center">

![Proxmox](https://img.shields.io/badge/Proxmox-VE%209.2.2-E57000)
![Debian](https://img.shields.io/badge/Debian-13-A81C07)
![MikroTik](https://img.shields.io/badge/MikroTik-RouterOS-0D47A1)
![Bind9](https://img.shields.io/badge/Bind9-DNS-16A34A)
![Nginx](https://img.shields.io/badge/Nginx-HTTPS-009639)

![MariaDB](https://img.shields.io/badge/MariaDB-Database-003545)
![Postfix](https://img.shields.io/badge/Postfix-SMTP-F2B705)
![Dovecot](https://img.shields.io/badge/Dovecot-IMAP-7C3AED)
![Roundcube](https://img.shields.io/badge/Roundcube-Webmail-37C6D9)
![Cacti](https://img.shields.io/badge/Cacti-SNMP-8B5E34)

</div>

Dokumen ini berisi sintaks setup singkat untuk membangun lab infrastruktur server Debian di atas Proxmox VE, mulai dari MikroTik, DNS, Web, Database, Mail, Monitoring SNMP, sampai akses browser Windows.

## Daftar Isi

- [Inventaris Lab](#inventaris-lab)
- [Topologi Jaringan](#topologi-jaringan)
- [I. MikroTik RouterOS](#i-mikrotik-routeros)
- [II. Proxmox Host](#ii-proxmox-host)
- [III. CT 200 Linux-GW Forward DNS](#iii-ct-200-linux-gw-forward-dns)
- [IV. CT 201 Ansible SSH Key](#iv-ct-201-ansible-ssh-key)
- [V. CT 203 Web Nginx HTTPS](#v-ct-203-web-nginx-https)
- [VI. CT 204 Database MariaDB Apache](#vi-ct-204-database-mariadb-apache)
- [VII. CT 205 Mail Postfix Dovecot Roundcube](#vii-ct-205-mail-postfix-dovecot-roundcube)
- [VIII. CT 202 Monitoring Cacti SNMP](#viii-ct-202-monitoring-cacti-snmp)
- [IX. Akses Browser Windows via PVE](#ix-akses-browser-windows-via-pve)
- [Status Terakhir](#status-terakhir)

## Inventaris Lab

| ID | Host | IP | Peran | Status |
|---:|---|---|---|---|
| VM 100 | CHR-RouterBoard | upstream lab | RouterOS upstream/LAN | Berjalan |
| VM 110 | CHR-Cloud | `10.0.2.1/30` transit | RouterOS cloud | Berjalan |
| CT 200 | Linux-GW | `10.0.2.2/30`, `10.0.3.1/29`, `10.0.4.1/29` | Gateway + Bind9 DNS | Berjalan |
| CT 201 | Ansible | `10.0.3.2/29` | Controller SSH/Ansible | Berjalan |
| CT 202 | Monitoring | `10.0.3.3/29` | Cacti + SNMP client | Berjalan |
| CT 203 | Web | `10.0.4.2/29` | Nginx HTTPS `web.securoserv.id` | Berjalan |
| CT 204 | Database | `10.0.4.3/29` | MariaDB + Apache | Berjalan |
| CT 205 | Mail | `10.0.4.4/29` | Postfix + Dovecot + Roundcube | Berjalan |

Bridge PVE terverifikasi: `vmbr0` LAN rumah `192.168.1.15/24`, `vmbr4` ServerFarm `10.0.4.0/29`.

Password lab yang sudah terpakai: `Rc2026!`

## Topologi Jaringan

```mermaid
flowchart TD
    INET["Internet / Router Rumah<br/>192.168.1.1"]
    WIN["Windows Laptop<br/>192.168.1.5"]
    PVE["PVE Host<br/>192.168.1.15 via vmbr0<br/>IP bridge ServerFarm 10.0.4.6"]
    RB["VM100 CHR-RouterBoard<br/>RouterOS upstream / LAN"]
    CHR["VM110 CHR-Cloud<br/>ether1 upstream<br/>ether2 transit 10.0.2.1/30"]
    GW["CT200 Linux-GW<br/>eth0 10.0.2.2/30<br/>net1 10.0.3.1/29<br/>net2 10.0.4.1/29 via vmbr4"]
    ANS["CT201 Ansible<br/>10.0.3.2"]
    MON["CT202 Monitoring Cacti<br/>10.0.3.3"]
    WEB["CT203 Web<br/>10.0.4.2"]
    DB["CT204 Database<br/>10.0.4.3"]
    MAIL["CT205 Mail<br/>10.0.4.4"]

    INET --> WIN
    INET --> PVE
    PVE --> RB
    RB --> CHR
    CHR -->|"Transit 10.0.2.0/30"| GW
    GW -->|"NOC 10.0.3.0/29"| ANS
    GW --> MON
    GW -->|"ServerFarm 10.0.4.0/29 via vmbr4"| WEB
    GW --> DB
    GW --> MAIL
    WIN -.->|"route 10.0.4.0/29 via PVE"| PVE
    PVE -.->|"vmbr4 10.0.4.6"| WEB
```

Garis putus-putus adalah jalur akses browser Windows ke ServerFarm lewat PVE. Jalur utama antar segmen lab tetap lewat Gateway CT 200.

| Segmen | Network | Gateway Segmen | Anggota | Bridge PVE |
|---|---|---|---|---|
| LAN rumah | `192.168.1.0/24` | `192.168.1.1` | Windows `192.168.1.5`, PVE `192.168.1.15` | `vmbr0` |
| Transit CHR-GW | `10.0.2.0/30` | - | CHR `10.0.2.1`, Linux-GW `10.0.2.2` | Bridge transit |
| NOC / Monitoring | `10.0.3.0/29` | `10.0.3.1` Linux-GW | Ansible `10.0.3.2`, Monitoring `10.0.3.3` | Bridge NOC |
| ServerFarm | `10.0.4.0/29` | `10.0.4.1` Linux-GW | Web `10.0.4.2`, Database `10.0.4.3`, Mail `10.0.4.4`, PVE sementara `10.0.4.6` | `vmbr4` |

## I. MikroTik RouterOS

Segmen management mengikuti tabel PDF dan disesuaikan ke skema personal `10.0.0.0/29`: RouterBoard ether2 `10.0.0.1/29`, CHR ether1 `10.0.0.3/29`, gateway CHR `10.0.0.1`. Akses WinBox dan internet rumah diatur di subbagian WinBox dan Internet Rumah setelah blok RouterBoard.

### CHR-Cloud VM 110

```text
/interface ethernet set [find default-name=ether1] comment="Cloud ke RouterBoard"
/interface ethernet set [find default-name=ether2] comment="Transit ke LinuxGW"
/ip address add address=10.0.0.3/29 interface=ether1
/ip address add address=10.0.2.1/30 interface=ether2
/ip route add dst-address=0.0.0.0/0 gateway=10.0.0.1
/ip route add dst-address=10.0.3.0/29 gateway=10.0.2.2
/ip route add dst-address=10.0.4.0/29 gateway=10.0.2.2
/routing ospf instance add name=ospf-main version=2 router-id=10.0.2.1 redistribute=static disabled=no
/routing ospf area add name=backbone instance=ospf-main area-id=0.0.0.0 disabled=no
/routing ospf interface-template add interfaces=ether1 area=backbone
/routing ospf interface-template add interfaces=ether2 area=backbone passive=yes
```

### CHR-RouterBoard VM 100

```text
/interface ethernet set [find default-name=ether1] comment="WAN ke Router Rumah"
/interface ethernet set [find default-name=ether2] comment="Server-Management"
/ip address add address=10.0.0.1/29 interface=ether2
/ip address add address=192.168.15.1/24 interface=ether3
/ip pool add name=pool-lan ranges=192.168.15.10-192.168.15.200
/ip dhcp-server add name=dhcp-lan interface=ether3 address-pool=pool-lan lease-time=12h disabled=no
/ip dhcp-server network add address=192.168.15.0/24 gateway=192.168.15.1 dns-server=10.0.3.1 domain=securoserv.id
/routing ospf instance add name=ospf-main version=2 router-id=10.0.0.1 disabled=no
/routing ospf area add name=backbone instance=ospf-main area-id=0.0.0.0 disabled=no
/routing ospf area add name=area5 instance=ospf-main area-id=0.0.0.5 disabled=no
/routing ospf interface-template add interfaces=ether2 area=backbone
/routing ospf interface-template add interfaces=ether3 area=area5 passive=yes
```

### WinBox dan Internet Rumah

Internet rumah: perangkat jaringan VM100 ether1 tempel ke `vmbr0`. Ether1 RouterBoard memakai DHCP client dari router rumah `192.168.1.1`, mendapat IP rumah dan default route otomatis. NAT RouterBoard chain `srcnat` keluar `ether1` action `masquerade`.

WinBox dari Windows tidak dapat mengakses MikroTik VM selama perangkat jaringan management masih berada di bridge internal Proxmox. Laptop Windows berada di LAN rumah, bukan di broadcast domain bridge internal tersebut, dan Windows tidak memiliki route IP ke segmen management `10.0.0.0/29`. Neighbors membutuhkan satu broadcast domain, mode IP membutuhkan route. Keduanya terputus pada kondisi tersebut.

Pengaturan jembatan di PVE GUI:

| VM | Perangkat RouterOS | Bridge target | Fungsi |
|---|---|---|---|
| VM100 | ether1, biasanya net0 | `vmbr0` | WAN internet rumah, DHCP dari router rumah |
| VM100 | ether2, biasanya net1 | `vmbr0` | Server-Management `10.0.0.1/29`, akses WinBox |
| VM110 | ether1, biasanya net0 | `vmbr0` | Upstream management `10.0.0.3/29`, akses WinBox |
| VM100 | ether3 | bridge existing, jangan diubah | LAN `192.168.15.0/24` |
| VM110 | ether2 | bridge existing, jangan diubah | Transit ke CT200 `10.0.2.0/30` |

Urutan perubahan:

1. Shutdown VM110 dan VM100 dari PVE GUI.
2. VM100 > Hardware > perangkat jaringan ether1, Edit, Bridge `vmbr0`, OK. Ulangi untuk perangkat ether2 RouterBoard, Bridge `vmbr0`, OK.
3. VM110 > Hardware > perangkat jaringan ether1 CHR, Edit, Bridge `vmbr0`, OK.
4. Start VM100, tunggu RouterOS booting, lalu Start VM110.
5. IP RouterOS tidak diubah. RouterBoard ether2 tetap `10.0.0.1/29`, CHR ether1 tetap `10.0.0.3/29`. Link management RouterBoard ke CHR tetap jalan karena keduanya pindah bersama ke `vmbr0`.

Setelah bridge pindah, laptop Windows dan MikroTik VM berada pada broadcast domain `vmbr0` yang menempel ke LAN rumah fisik. WinBox Neighbors menemukan RouterOS dari MAC address melalui discovery broadcast LAN, bukan melalui routing IP.

1. Buka WinBox dari Windows, tab Neighbors, tunggu daftar muncul, klik RouterBoard, Connect, login password RouterOS VM100.
2. RouterBoard: IP > DHCP Client > Add, Interface `ether1`, OK. Status harus `bound`, IP address `192.168.1.x/24`, gateway `192.168.1.1`.
3. RouterBoard: IP > Firewall > NAT > Add, General Chain `srcnat`, Out. Interface `ether1`, tab Action `masquerade`, Apply, OK. Pastikan rule enabled dan posisinya di urutan atas.
4. Connect CHR dari tab Neighbors, periksa IP > Addresses ether1 `10.0.0.3/29`, IP > Routes default route gateway `10.0.0.1` status active.

Periksa bridge di PVE shell:

```bash
qm config 100 | grep net
qm config 110 | grep net
```

Hasil yang benar perangkat jaringan RouterBoard ether1 ether2 dan CHR ether1 bridge-nya `vmbr0`.

Verifikasi internet CT: dari CT mana saja jalankan `apt update`, harus sukses menarik indeks Debian lewat CT200, CHR, RouterBoard NAT, router rumah.

Jika Neighbors kosong: periksa VM100 VM110 running, periksa hasil `qm config` bridge-nya benar `vmbr0`, periksa perangkat yang diedit benar ether2 RouterBoard dan ether1 CHR, izinkan WinBox di Windows Firewall Private network, matikan WiFi client isolation di router rumah.

## II. Proxmox Host

```bash
pct list
pct config 203 | grep net0
```

Bridge terverifikasi: `vmbr0` untuk LAN rumah, `vmbr4` untuk ServerFarm.

## III. CT 200 Linux-GW Forward DNS

```bash
nano /etc/sysctl.d/99-gw.conf
```

```text
net.ipv4.ip_forward=1
```

```bash
sysctl -p /etc/sysctl.d/99-gw.conf
nano /etc/bind/db.securoserv.id
```

```text
$TTL 3600
@   IN SOA ns root ( 2026122001 7200 3600 1209600 3600 )
    IN NS ns
ns  IN A 10.0.2.2
web IN A 10.0.4.2
db  IN A 10.0.4.3
mail IN A 10.0.4.4
```

```bash
nano /etc/bind/named.conf.local
```

```text
zone "securoserv.id" { type master; file "/etc/bind/db.securoserv.id"; };
```

```bash
systemctl restart bind9
dig @localhost web.securoserv.id
```

## IV. CT 201 Ansible SSH Key

```bash
ssh-keygen -t ed25519
ssh-copy-id root@10.0.4.2
ssh-copy-id root@10.0.4.3
ssh-copy-id root@10.0.4.4
```

Kalau root login ditolak di CT tujuan, buat drop-in berikut lalu restart SSH:

```bash
nano /etc/ssh/sshd_config.d/99-root.conf
```

```text
PermitRootLogin yes
```

```bash
systemctl restart ssh
```

## V. CT 203 Web Nginx HTTPS

```bash
apt install -y curl
systemctl enable --now nginx
nano /etc/nginx/sites-available/web
```

```text
server { listen 80; server_name web.securoserv.id; return 301 https://$host$request_uri; }
server { listen 443 ssl; server_name web.securoserv.id; root /var/www/html; index index.html; ssl_certificate /etc/ssl/certs/web.crt; ssl_certificate_key /etc/ssl/private/web.key; }
```

```bash
openssl req -x509 -nodes -days 3650 -newkey rsa:2048 -keyout /etc/ssl/private/web.key -out /etc/ssl/certs/web.crt -subj "/CN=web.securoserv.id"
ln -s /etc/nginx/sites-available/web /etc/nginx/sites-enabled/
nginx -t
systemctl restart nginx
nano /var/www/html/index.html
curl -k -I https://web.securoserv.id
```

## VI. CT 204 Database MariaDB Apache

```bash
systemctl enable --now apache2 mariadb
nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

```text
bind-address = 0.0.0.0
```

```bash
systemctl restart mariadb
mysql -u root
```

```sql
CREATE DATABASE roundcubemail;
CREATE USER 'roundcube'@'10.0.4.4' IDENTIFIED BY 'Rc2026!';
GRANT ALL ON roundcubemail.* TO 'roundcube'@'10.0.4.4';
FLUSH PRIVILEGES;
```

## VII. CT 205 Mail Postfix Dovecot Roundcube

```bash
useradd -m user1
useradd -m user2
passwd user1
passwd user2
nano /etc/postfix/main.cf
```

Nilai final terverifikasi di `main.cf`:

```text
myhostname = mail.securoserv.id
mydomain = securoserv.id
mydestination = $myhostname, securoserv.id, localhost.$mydomain, localhost
mynetworks = 127.0.0.0/8 10.0.0.0/16
inet_interfaces = all
mailbox_size_limit = 0
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
smtpd_sasl_security_options = noanonymous
```

- `/etc/dovecot/conf.d/10-ssl.conf` → `ssl = no`
- `/etc/dovecot/conf.d/10-auth.conf` → uncomment `auth_allow_cleartext = yes`

```bash
systemctl enable --now postfix dovecot
systemctl restart dovecot
doveadm user user2
```

Dialog installer Roundcube: webserver `apache2` Enter, database dbconfig pilih `No` Enter.

```bash
apt install -y roundcube roundcube-mysql
mysql -h 10.0.4.3 -u roundcube -p roundcubemail < /usr/share/roundcube/SQL/mysql.initial.sql
nano /etc/roundcube/config.inc.php
```

Paling bawah file, tambahkan:

```text
$config['db_dsnw'] = 'mysql://roundcube:Rc2026!@10.0.4.3/roundcubemail';
$config['smtp_host'] = 'localhost:25';
```

```bash
nano /etc/apache2/conf-enabled/roundcube.conf
a2enconf roundcube
systemctl restart apache2
curl -I http://localhost/roundcube/
```

Hapus `#` di depan baris Alias berikut di file Apache di atas:

```text
Alias /roundcube /var/lib/roundcube/public_html
```

Tes kirim lokal:

```bash
printf 'Subject: Tes\n\nHalo user2\n' | sendmail user2@securoserv.id
doveadm mailbox list -u user2
```

## VIII. CT 202 Monitoring Cacti SNMP

```bash
systemctl enable --now apache2 mariadb snmpd
curl -I http://localhost/cacti/
```

Pola snmpd target ini sudah beres di Web CT 203. Ulangi persis untuk DB, Mail, Gateway:

1. `apt install -y snmpd`
2. `nano /etc/snmp/snmpd.conf` → dua baris paling atas:

```text
agentAddress udp:161
rocommunity public
```

3. Simpan `Ctrl+O` → Enter → `Ctrl+X`
4. `grep -n agentAddress /etc/snmp/snmpd.conf` → catat baris `127.0.0.1,[::1]` bawaan
5. Nano lagi: `Ctrl+_` ke nomor baris itu, `Ctrl+K` hapus barisnya, simpan lagi
6. `systemctl restart snmpd`

Tes dari CT 202 Monitoring. Pakai angka OID, jangan nama `system`:

```bash
snmpwalk -v 2c -c public 10.0.4.2 .1.3.6.1.2.1.1
snmpwalk -v 2c -c public 10.0.4.3 .1.3.6.1.2.1.1
snmpwalk -v 2c -c public 10.0.4.4 .1.3.6.1.2.1.1
snmpwalk -v 2c -c public 10.0.4.1 .1.3.6.1.2.1.1
```

Wizard Cacti:

1. Buka `http://10.0.3.3/cacti/` di browser, login `admin` / `admin`, ganti password.
2. Pilih **New Installation**, database host `localhost`. Nama database, user, dan password dari perintah berikut:

```bash
cat /etc/cacti/debian.cnf
```

3. **Console → Devices → Add**: `10.0.4.2` Web, `10.0.4.3` DB, `10.0.4.4` Mail, `10.0.4.1` Gateway. SNMP `2c`, community `public`, template **Generic SNMP Device** / **Linux Device**, lalu **Create Graphs**.
4. Tes poller paksa:

```bash
runuser -u www-data -- php /usr/share/cacti/poller.php --force
```

## IX. Akses Browser Windows via PVE

Bridge ServerFarm yang benar adalah `vmbr4`, bukan `vmbr2`. IP `10.0.4.6` di `vmbr2` bikin PVE jawab `Destination host unreachable`.

Di PVE host shell:

```bash
ip addr del 10.0.4.6/29 dev vmbr2
ip addr add 10.0.4.6/29 dev vmbr4
sysctl -w net.ipv4.ip_forward=1
ip route get 10.0.4.2
```

Di CT 200 Gateway:

```bash
ip route add 192.168.1.0/24 via 10.0.4.6
```

Di Windows CMD Administrator:

```text
route add -p 10.0.4.0 mask 255.255.255.248 192.168.1.15
ipconfig /flushdns
ping web.securoserv.id
```

Entry di `C:\Windows\System32\drivers\etc\hosts`:

```text
10.0.4.2 web.securoserv.id
10.0.4.4 mail.securoserv.id
```

IP bridge PVE dan rute Gateway di atas masih sementara dari perintah `ip`. Jadikan permanen setelah tes ping dari Windows berhasil.

## Status Terakhir

- [x] DNS Bind9 `securoserv.id`
- [x] Web Nginx HTTPS `web.securoserv.id`
- [x] Database MariaDB + database `roundcubemail`
- [x] Mail Postfix + Dovecot system user, `INBOX` keluar
- [x] Roundcube server-side `200 OK` dari localhost
- [x] Cacti web `200 OK` dari localhost CT 202
- [x] SNMP Web CT 203, `sysDescr` Linux keluar
- [ ] SNMP DB, Mail, Gateway: pola Web belum diulang
- [ ] Wizard Cacti dan tambah device
- [ ] Tes ping Windows setelah IP PVE dipindah ke `vmbr4`
- [ ] Persistensi IP bridge PVE dan rute Gateway
