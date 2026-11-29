# Admin Page SQLi Bypass

## Executive Summary
Ditemukan kerentanan SQL Injection pada halaman login admin yang memungkinkan bypass autentikasi tanpa kredensial valid, mengakibatkan paparan data pengguna. Tingkat keparahan: **Tinggi**.

## Incident Details

| Field | Isi |
|---|---|
| Title | Admin page access detected |
| Affected asset | `10.1.1.2` |
| Targeted URL | `http://10.1.1.2/login/login.php` |
| Severity | High |
| Status | Resolved (investigated) |

## Technical Findings

- **Endpoint**: `http://10.1.1.2/login/login.php`
- **Method**: POST (form login, field `username` dan `password`)
- **Teknik**: SQL Injection authentication bypass
- **Payload yang berhasil**: `admin' OR '1'='1` pada field username, password bebas
- **Hasil**: Berhasil masuk ke admin panel (`admin.html`) tanpa kredensial valid, menampilkan tabel User Data (ID, Name, Email)

## Root Cause Analysis

Input dari form login kemungkinan besar digabung langsung ke query SQL tanpa sanitasi atau parameterized query, dengan struktur kira-kira:

```sql
SELECT * FROM users WHERE username='$username' AND password='$password'
```

Payload membuat kondisi `WHERE` selalu bernilai TRUE, sehingga sistem meloloskan proses login tanpa memverifikasi kredensial yang sebenarnya.

## Impact Assessment

- **Confidentiality**: Data pengguna (ID, Name, Email) terekspos — kebocoran PII
- **Integrity**: Tidak diuji lebih lanjut (di luar scope task)
- **Availability**: Tidak terdampak
- Tambahan: koneksi masih HTTP (kredensial & data berisiko disadap), directory listing aktif di `/login/`

## MITRE ATT&CK Mapping

- **T1190** – Exploit Public-Facing Application
- **T1552** – Unsecured Credentials (karena transport HTTP)

## Indicators of Compromise (IOC)

- IP: `10.1.1.2`
- URL: `/login/login.php`
- Payload pattern: `' OR '1'='1`

## Recommendations

**Immediate**
- Nonaktifkan sementara endpoint admin yang rentan sampai diperbaiki

**Short-term**
- Terapkan parameterized queries / prepared statements
- Input validation & sanitization di sisi server
- Nonaktifkan directory listing (`Options -Indexes`)

**Long-term**
- Migrasi ke HTTPS
- Least privilege pada akun database aplikasi
- Logging & alerting untuk pola payload SQLi
- Pertimbangkan WAF

## Kesimpulan

Insiden ini terkonfirmasi sebagai eksploitasi **SQL Injection (OWASP A03:2021 – Injection)** yang berhasil melewati mekanisme autentikasi dan mengakibatkan paparan data pengguna.
