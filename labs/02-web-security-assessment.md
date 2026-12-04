# Lab 02: Audit Keamanan Web Dasar (HTTP Headers, Enumerasi & OWASP)

Pengujian ini difokuskan pada layanan web di port `80/tcp` target `http://192.168.122.40` untuk mengecek kebocoran informasi server, direktori sensitif yang terbuka, dan pemetaannya ke **OWASP Top 10 (2021)**.

---

## 1. Cek HTTP Response Headers

```bash
curl -I [http://192.168.122.40](http://192.168.122.40)
```

Output (raw file: [`scans/curl-headers.txt`](../scans/curl-headers.txt)):
```text
HTTP/1.1 200 OK
Date: Fri, 04 Dec 2026 00:48:01 GMT
Server: Apache/2.2.8 (Ubuntu) DAV/2
X-Powered-By: PHP/5.2.4-2ubuntu5.10
Content-Type: text/html
```

**Catatan:** Header membocorkan versi pasti Apache dan PHP, serta tidak ada satu pun *security header* (`X-Frame-Options`, `X-Content-Type-Options`, `Content-Security-Policy`).

---

## 2. Enumerasi Direktori & Metode HTTP

```bash
nmap -p 80 --script http-enum,http-methods -oN scans/nmap-http-enum.txt 192.168.122.40
```

Hasil utama (raw file: [`scans/nmap-http-enum.txt`](../scans/nmap-http-enum.txt)):
* Metode HTTP aktif: `GET HEAD POST OPTIONS`
* Path sensitif yang ditemukan:
  * `/phpinfo.php` — file informasi konfigurasi PHP terbuka untuk publik
  * `/phpMyAdmin/` — panel administrasi database dapat diakses langsung
  * `/tikiwiki/` & `/test/` — aplikasi web lama dan halaman uji coba masih tersisa
  * `/doc/` & `/icons/` — *directory listing* aktif

---

## 3. Verifikasi Kebocoran Informasi (`phpinfo.php`)

```bash
curl -s [http://192.168.122.40/phpinfo.php](http://192.168.122.40/phpinfo.php) | grep -oE "PHP Version [0-9.]+|Apache/[0-9.]+" | head -n 4
```

Output:
```text
PHP Version 5.2.4
Apache/2.2.8
Apache/2.2.8
Apache/2.2.8
```

![Halaman phpinfo.php terbuka di browser pada IP 192.168.122.40](../assets/web-phpinfo.png)

---

## 4. Pemetaan Temuan ke OWASP Top 10 (2021)

| ID | Temuan | Kategori OWASP | Risiko | Dampak |
| :--- | :--- | :--- | :--- | :--- |
| W-01 | File `/phpinfo.php` & `/test/` terbuka publik | A05: Security Misconfiguration | **High** | Membocorkan versi PHP/Apache, modul aktif, path direktori, dan variabel lingkungan server. |
| W-02 | Panel `/phpMyAdmin/` terekspos langsung | A01: Broken Access Control / A05 | **High** | Membuka target *brute-force* login database atau eksploitasi CVE lama. |
| W-03 | Stack web *end-of-life* (`Apache 2.2.8`, `PHP 5.2.4`, `TikiWiki`) | A06: Vulnerable & Outdated Components | **High** | Rentan terhadap eksploit publik yang sudah diketahui luas. |
| W-04 | *Directory listing* aktif (`/doc/`, `/icons/`) | A05: Security Misconfiguration | **Medium** | Pengunjung bisa melihat daftar isi direktori server tanpa login. |
| W-05 | Banner versi bocor & *security headers* kosong | A05: Security Misconfiguration | **Medium** | Mempermudah *fingerprinting* dan meningkatkan risiko *clickjacking* / MIME sniffing. |

---

## 5. Rekomendasi Perbaikan

1. **Hapus file debug & batasi akses admin:**
   * Hapus `/phpinfo.php` dan `/test/` dari *web root*.
   * Batasi akses `/phpMyAdmin/` hanya untuk IP tertentu, VPN, atau akses lewat SSH tunnel.
2. **Sembunyikan versi software & matikan *directory listing*:**
   * Pada `php.ini`:
     ```ini
     expose_php = Off
     display_errors = Off
     ```
   * Pada konfigurasi Apache:
     ```apache
     ServerTokens Prod
     ServerSignature Off
     Options -Indexes
     ```
3. **Tambahkan *HTTP Security Headers* (contoh di Nginx reverse proxy):**
   ```nginx
   server_tokens off;
   add_header X-Frame-Options "SAMEORIGIN" always;
   add_header X-Content-Type-Options "nosniff" always;
   add_header Referrer-Policy "strict-origin-when-cross-origin" always;
   add_header Content-Security-Policy "default-src 'self';" always;
   ```
4. **Upgrade runtime:** Ganti Apache 2.2 dan PHP 5.2 ke versi LTS yang masih mendapat pembaruan keamanan serta aktifkan HTTPS.