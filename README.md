# OWASP-Juice-Shop-IDOR-Basket

Dokumentasi pengujian kerentanan akses objek tidak sah (*Insecure Direct Object Reference* — IDOR / *Broken Object Level Authorization* — BOLA) pada endpoint REST `/rest/basket/{id}` di **OWASP Juice Shop** (`http://192.168.1.20:3000`) menggunakan peramban **Firefox** dan **Burp Suite Professional**.

Kerentanan ini terjadi karena aplikasi menyediakan akses langsung ke objek keranjang belanja berdasarkan *identifier* yang dikendalikan pengguna pada jalur *endpoint* API tanpa memverifikasi secara memadai apakah akun yang terautentikasi merupakan pemilik sah dari objek tersebut. Akibatnya, pengguna terautentikasi dapat mengambil data keranjang belanja milik pengguna lain hanya dengan mengganti nilai ID pada *path* URL.

---

## Ringkasan Temuan

| Parameter | Detail Temuan |
| :--- | :--- |
| **Jenis Kerentanan** | *Broken Object Level Authorization* (BOLA) / *Insecure Direct Object Reference* (IDOR) |
| **Klasifikasi Standar** | [CWE-639](https://cwe.mitre.org/data/definitions/639.html) (*Authorization Bypass Through User-Controlled Key*) / [OWASP Top 10 A01:2021](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) |
| **Tingkat Keparahan** | **Medium** |
| **Aplikasi Target** | OWASP Juice Shop (`http://192.168.1.20:3000`) |
| **Endpoint & Parameter** | `GET /rest/basket/{id}` (parameter *path* `id`) |
| **Bukti Konsep (PoC)** | Mengirimkan permintaan `GET /rest/basket/5` menggunakan token JWT milik akun `UserId: 26` (`bid: 6`) dan menerima respons `HTTP 200 OK` berisi isi keranjang milik `UserId: 16`. |
| **Perilaku yang Diamati** | Server mengembalikan detail objek keranjang belanja untuk ID yang berbeda dari klaim `bid` pada token pengguna tanpa validasi kepemilikan (*ownership check*) di sisi server. |

---

## Penilaian Tingkat Keparahan (*Severity Rating*)

| Tingkat | Definisi Kriteria |
| :--- | :--- |
| **Critical** | Kerentanan yang memungkinkan pengambilalihan sistem secara penuh atau dampak luas tanpa interaksi kompleks, seperti *Remote Code Execution* (RCE) langsung pada server atau eksfiltrasi basis data berskala besar. |
| **High** | Kerentanan yang berdampak besar terhadap kerahasiaan, integritas, atau ketersediaan akun/data secara luas, seperti *authentication bypass* kritis atau pengambilalihan akun massal. |
| **Medium** *(Temuan Ini)* | Kerentanan dengan dampak moderat atau memerlukan prasyarat tertentu (seperti autentikasi awal dan enumerasi ID objek) dengan paparan data terbatas pada konteks fungsionalitas spesifik. |
| **Low** | Kerentanan dengan dampak minimal, bersifat informasional, atau kelemahan minor yang tidak dapat dimanfaatkan secara mandiri tanpa kerentanan pendukung lain. |

> **Kesimpulan Tingkat Keparahan:** Bug IDOR / BOLA pada endpoint `/rest/basket/{id}` diklasifikasikan sebagai **Medium** karena pengguna yang telah terautentikasi dapat membaca isi keranjang belanja milik pengguna lain melalui manipulasi parameter ID pada *path* URL, dengan risiko paparan informasi transaksi/produk yang tersimpan di dalam objek keranjang.

---

## Catatan Teknis & Langkah Reproduksi

1. **Validasi Kepemilikan Objek pada API:** Token *Bearer* JWT pada permintaan yang sah memuat klaim identitas pengguna (`id: 26`) dan keranjang (`bid: 6`). Namun, saat permintaan dimodifikasi menuju `/rest/basket/5`, server tetap merespons dengan status `HTTP 200 OK` dan menampilkan data keranjang milik `UserId: 16`.
2. **Analisis Lalu Lintas pada Burp Suite Professional:** Modul *Proxy*, *Logger*, dan *Repeater* merekam permintaan `GET /rest/basket/6` (mengembalikan produk `Apple Juice (1000ml)` milik `UserId: 26`) serta hasil modifikasi `GET /rest/basket/5` (mengembalikan produk `Eggfruit Juice (500ml)` dan `Raspberry Juice (1000ml)` milik `UserId: 16`).
3. **Verifikasi Tampilan Peramban:** Respons JSON mentah pada endpoint `/rest/basket/6` dan `/rest/basket/5` berhasil dirender secara langsung di peramban Firefox melalui fitur *Show response in browser* sesuai konteks sesi pengujian.

---

## Dampak (*Impact*)

* **Akses Data Keranjang Pengguna Lain:** Penyerang dengan akun terautentikasi dapat melakukan enumerasi *integer* secara berurutan pada parameter `{id}` untuk mengintip daftar produk, kuantitas, dan metadata keranjang belanja milik seluruh pengguna lain.
* **Pijakan Eksploitasi Lanjutan:** Pemaparan struktur data internal dan ID objek pengguna berpotensi dimanfaatkan untuk memetakan akun aktif atau menguji kelemahan kontrol otorisasi serupa pada *endpoint* transaksi, riwayat pesanan, maupun profil pengguna.

---

## Rekomendasi Mitigasi

* **Terapkan Validasi Kepemilikan di Sisi Server:** Sebelum mengembalikan data keranjang belanja, server wajib memverifikasi bahwa nilai `{id}` pada parameter URL cocok dengan klaim identitas keranjang (`bid`) atau `UserId` yang terikat pada sesi/token JWT pengguna yang sedang login.
* **Gunakan Identifier Acak (UUID/GUID):** Pertimbangkan penggunaan *Universally Unique Identifier* (UUID v4) yang sulit ditebak sebagai pengganti ID *integer* berurutan (*sequential ID*) untuk meminimalkan risiko enumerasi objek secara otomatis.

---

## Log Bukti Visual

*(Sesuaikan path folder jika tangkapan layar disimpan di dalam subdirektori seperti `screenshots/`)*

* [`Screenshot_2026-12-04_09_51_02.png`](Screenshot_2026-12-04_09_51_02.png) — Tampilan halaman keranjang (`/#/basket`) pada OWASP Juice Shop (`http://192.168.1.20:3000/#/basket`) di peramban Firefox.
* [`Screenshot_2026-12-04_09_51_06.png`](Screenshot_2026-12-04_09_51_06.png) — Tab *Proxy Intercept* pada Burp Suite Professional yang menangkap permintaan `GET /rest/basket/6` beserta header `Authorization: Bearer` dan cookie sesi.
* [`Screenshot_2026-12-04_09_52_48.png`](Screenshot_2026-12-04_09_52_48.png) — Tab *Logger* pada Burp Suite Professional yang mencatat riwayat permintaan `GET /rest/basket/6` dan *endpoint* terkait dengan status `HTTP 200`.
* [`Screenshot_2026-12-04_09_53_03.png`](Screenshot_2026-12-04_09_53_03.png) — Tab *Repeater* pada Burp Suite Professional untuk `GET /rest/basket/6` yang mengembalikan respons JSON `HTTP 200` (`UserId: 26`, `Apple Juice (1000ml)`).
* [`Screenshot_2026-12-04_09_53_23.png`](Screenshot_2026-12-04_09_53_23.png) — Dialog *Show response in browser* pada *Repeater* untuk respons `GET /rest/basket/6`.
* [`Screenshot_2026-12-04_09_53_34.png`](Screenshot_2026-12-04_09_53_34.png) — Tampilan respons mentah JSON `GET /rest/basket/6` pada peramban Firefox.
* [`Screenshot_2026-12-04_09_54_20.png`](Screenshot_2026-12-04_09_54_20.png) — Tab *Repeater* pada Burp Suite Professional setelah mengubah ID menjadi `GET /rest/basket/5` dan menerima respons JSON `HTTP 200` milik `UserId: 16` (`Eggfruit Juice (500ml)` dan `Raspberry Juice (1000ml)`).
* [`Screenshot_2026-12-04_09_54_26.png`](Screenshot_2026-12-04_09_54_26.png) — Dialog *Show response in browser* pada *Repeater* untuk respons `GET /rest/basket/5`.
* [`Screenshot_2026-12-04_09_54_39.png`](Screenshot_2026-12-04_09_54_39.png) — Tampilan respons mentah JSON `GET /rest/basket/5` pada peramban Firefox.

---

## Referensi

* **Status CVE:** Tidak Berlaku (*OWASP Juice Shop merupakan aplikasi simulasi pelatihan yang sengaja dibuat rentan, sehingga temuan dipetakan ke standar klasifikasi kelemahan perangkat lunak CWE/OWASP*).
* [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html)
* [OWASP Top 10:2021 — A01:2021 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
* [OWASP Web Security Testing Guide — Testing for Insecure Direct Object References (IDOR)](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References)
* [Dokumentasi Resmi OWASP Juice Shop](https://pwning.owasp-juice.shop/)
