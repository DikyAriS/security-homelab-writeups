# Lab 01: Enumerasi Jaringan & Verifikasi Celah (Metasploitable 2)

## Setup Target di KVM/QEMU
Target dijalankan dari image Metasploitable 2 (`.vmdk`) yang dikonversi ke `.qcow2` menggunakan `qemu-img`, lalu di-import via `virt-install` dengan opsi `--machine pc`, `bus=ide`, dan NIC `e1000` supaya kernel lama Ubuntu 8.04 bisa boot normal di KVM. Target mendapat IP DHCP `192.168.122.40`.

---

## 1. Port & Service Scanning

Perintah yang dijalankan dari host Debian:
```bash
nmap -sV -sC -oN scans/nmap-metasploitable.txt 192.168.122.40
```

Hasil lengkap tersimpan di [`scans/nmap-metasploitable.txt`](../scans/nmap-metasploitable.txt). Ringkasan port terbuka (22 port TCP):
* **21/tcp** — `vsftpd 2.3.4` (Anonymous FTP aktif, code 230)
* **22/tcp** — `OpenSSH 4.7p1`
* **23/tcp, 512–514/tcp** — `telnetd`, `rlogin`, `rexec` (protokol *plaintext*)
* **25/tcp** — `Postfix smtpd` (masih mendukung `SSLv2` dan cipher lemah `RC4`/`DES`/`MD5`)
* **80/tcp, 8009/tcp, 8180/tcp** — `Apache 2.2.8`, `AJP13`, `Apache Tomcat 5.5`
* **139/tcp, 445/tcp** — `Samba 3.0.20-Debian` (`message_signing: disabled`)
* **1524/tcp** — `bindshell` (Metasploitable root shell)
* **3306/tcp, 5432/tcp** — `MySQL 5.0.51a` & `PostgreSQL 8.3` (terbuka langsung ke jaringan)
* **6667/tcp** — `UnrealIRCd 3.2.8.1`

---

## 2. Verifikasi PoC (Port 1524 Root Bindshell)

Untuk memastikan temuan tidak sekadar *false positive* dari banner Nmap, saya uji koneksi langsung ke port `1524`:

```bash
(echo "id; hostname"; sleep 1) | nc -w 3 192.168.122.40 1524
```

Output yang keluar:
```text
root@metasploitable:/# uid=0(root) gid=0(root) groups=0(root)
metasploitable
```

![Bukti VM berjalan dan PoC akses root port 1524](../assets/poc-root-1524.png)

Akses shell langsung diberikan sebagai `uid=0(root)` tanpa autentikasi sama sekali.

---

## 3. Analisis Temuan Utama

| Port / Service | Temuan | Referensi | Risiko | Dampak |
| :--- | :--- | :--- | :--- | :--- |
| `1524/tcp` | Root bindshell tanpa autentikasi | Backdoor / Misconfig | **Critical** | Ambil alih penuh sistem sebagai `root` secara langsung. |
| `21/tcp` (`vsftpd 2.3.4`) | Backdoor command execution & Anonymous FTP | CVE-2011-2523 | **Critical** | Eksekusi perintah jarak jauh dan akses file tanpa akun. |
| `445/tcp` (`Samba 3.0.20`) | Username map script RCE & SMB signing mati | CVE-2007-2447 | **Critical** | Remote code execution sebagai `root` dan rentan SMB relay. |
| `6667/tcp` (`UnrealIRCd 3.2.8.1`) | Backdoor pada distribusi source | CVE-2010-2075 | **Critical** | Eksekusi perintah sembarang lewat jaringan. |
| `23/tcp`, `512-514/tcp` | Akses remote *plaintext* (`telnet`, `rsh`/`rlogin`) | Cleartext Protocol | **High** | Kredensial bisa disadap langsung lewat *packet sniffing*. |
| `3306/tcp`, `5432/tcp` | Port database MySQL & PostgreSQL terekspos | Network Exposure | **High** | Memungkinkan *brute-force* atau eksploitasi langsung ke database. |
| `25/tcp` (`Postfix`) | Dukungan `SSLv2` & cipher lemah | Weak Crypto | **Medium** | Rentan serangan *downgrade* dan dekripsi trafik. |

---

## 4. Langkah Mitigasi yang Seharusnya Diterapkan

1. **Matikan service backdoor & tidak terpakai:** Hapus listener port `1524` dari konfigurasi `inetd`/`xinetd`, matikan `telnetd`/`rlogin`/`rsh`, dan nonaktifkan anonymous FTP (`anonymous_enable=NO`) atau ganti ke **SFTP**.
2. **Update paket rentan:** Upgrade `vsftpd`, `Samba`, `UnrealIRCd`, dan layanan web ke versi yang masih mendapat patch keamanan.
3. **Terapkan firewall *default deny*:** Tutup semua port masuk secara default memakai `UFW`/`iptables`, hanya buka port yang benar-benar dibutuhkan. Bind MySQL (`3306`) dan PostgreSQL (`5432`) ke `127.0.0.1` atau jaringan internal container.
4. **Perbaiki kriptografi & konfigurasi protokol:** Matikan `SSLv2`/`SSLv3` di Postfix (gunakan TLS 1.2+), aktifkan `server signing = mandatory` di Samba, dan gunakan SSH berbasis *public key*.