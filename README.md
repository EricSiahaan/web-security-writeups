# web-security-writeups

Web Security Lab Writeups
Kumpulan writeup latihan keamanan aplikasi web yang saya kerjakan di PortSwigger Web Security Academy, sebagai bagian dari transisi karier Software Engineer → Application Security.

Setiap writeup mengikuti alur: kerentanan → langkah eksploitasi → akar masalah → perbaikan di kode (remediation). Karena latar belakang saya sebagai software engineer, saya menekankan bagian remediation — bukan hanya bagaimana menyerang, tapi bagaimana memperbaikinya di level kode.
Tentang saya
Latar belakang: Software Engineer
Fokus: Application Security (AppSec) / Web Security
Alat: Burp Suite, PortSwigger Web Security Academy, Git
Sedang mendalami: OWASP Top 10, secure code review, DevSecOps

Daftar Writeup
A01 — Broken Access Control
Unprotected admin functionality
Unprotected admin functionality with unpredictable URL
User role controlled by request parameter
Authentication bypass via information disclosure (TRACE + header spoofing)
A05 — Security Misconfiguration / Information Disclosure
Information disclosure in error messages
Information disclosure on debug page
Information disclosure in version control history
A03 — Injection
(menyusul)
Catatan pembelajaran
Pola berulang yang saya temukan lintas lab:

Jangan percaya data dari client (cookie, header, parameter) untuk keputusan otorisasi.
Jangan bocorkan detail internal (error verbose, halaman debug, komentar, riwayat Git).
Keamanan berbasis "menyembunyikan" (URL rahasia, robots.txt) bukan kontrol akses.
