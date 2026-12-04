# Security Home Lab & Catatan Uji Keamanan

Dokumentasi lab keamanan pribadi menggunakan **KVM/QEMU (`libvirt`)** di Debian Linux. Repo ini berisi catatan praktik *reconnaissance*, verifikasi celah keamanan (*vulnerability assessment*), audit keamanan web dasar, dan *hardening* server Linux.

> **Catatan:** Semua scanning dan pengujian hanya dilakukan di jaringan virtual lokal terisolasi (`virbr0` / `192.168.122.0/24`) terhadap VM lab sendiri.

## Lingkungan Lab

* **Host:** Debian Linux + KVM/QEMU (`virsh` / `virt-install`)
* **Network:** Virtual NAT bridge `virbr0` (`192.168.122.0/24`)
* **Target VM:**
  * `metasploitable2` (`192.168.122.40`) — target latihan enumerasi & audit web
  * `debian-server-lab` (`192.168.122.96`) — target praktik *hardening* & otomasi server

## Daftar Catatan Lab

| No | Topik Lab | Fokus Praktik | File |
| :--- | :--- | :--- | :--- |
| 01 | Metasploitable 2 Recon & PoC | `nmap`, identifikasi CVE, verifikasi root bindshell | [01-metasploitable2-vapt.md](./labs/01-metasploitable2-vapt.md) |
| 02 | Audit Keamanan Web Dasar | HTTP headers, enumerasi direktori, `phpinfo.php`, OWASP Top 10 | [02-web-security-assessment.md](./labs/02-web-security-assessment.md) |
| 03 | Baseline Hardening Server Debian | SSH key-only, firewall UFW, audit socket `ss`, isolasi Docker | [03-linux-server-hardening.md](./labs/03-linux-server-hardening.md) |
| 04 | Otomasi Infrastruktur & CI/CD | Ansible, Nginx, Docker Compose, GitHub Actions | [sre-lab](https://github.com/DikyAriS/sre-lab) |

## Raw Output
Output mentah dari proses scanning disimpan di folder [`scans/`](./scans/) sebagai bukti pengujian.