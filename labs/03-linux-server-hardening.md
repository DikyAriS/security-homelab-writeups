# Lab 03: Baseline Hardening Server Debian (Blue Team Practice)

Catatan penerapan pengamanan dasar pada VM **Debian Linux CLI** (headless, tanpa GUI) di KVM/QEMU yang digunakan untuk menjalankan Nginx dan stack container Docker. Konfigurasi otomasi infrastrukturnya didokumentasikan terpisah di repo [`sre-lab`](https://github.com/DikyAriS/sre-lab).

---

## 1. Hardening Akses SSH
Untuk mengurangi risiko *brute-force* password pada port `22/tcp`:
* Membuat pasangan kunci SSH (`ssh-keygen`) dan menyalin *public key* ke server (`ssh-copy-id`).
* Menyesuaikan konfigurasi `/etc/ssh/sshd_config`:
  ```text
  PermitRootLogin no
  PasswordAuthentication no
  PubkeyAuthentication yes
  ```
* Merestart layanan (`systemctl restart ssh`) lalu memastikan login hanya bisa lewat *key*.

## 2. Firewall Host dengan UFW
Menerapkan prinsip *least privilege* agar hanya port yang memang dibutuhkan yang terbuka:
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw enable
sudo ufw status verbose
```
Pada repo `sre-lab`, aturan UFW ini ikut diotomasi lewat playbook Ansible supaya konsisten setiap kali ada perubahan server.

## 3. Audit Port & Log Sistem
* Mengecek daftar port dan proses yang sedang *listening* di server agar tidak ada layanan internal yang tidak sengaja terbuka ke luar:
  ```bash
  ss -tulpn
  ```
* Memeriksa log sistem dan autentikasi menggunakan `journalctl` untuk melihat percobaan login atau error layanan.

## 4. Isolasi Web Server & Container
* Memvalidasi konfigurasi virtual host Nginx (`nginx -t`) sebelum `systemctl reload nginx`.
* Memisahkan aplikasi web (WordPress) dan database (MariaDB) ke dalam container terpisah via Docker Compose sehingga port database tidak perlu terekspos langsung ke jaringan host.
