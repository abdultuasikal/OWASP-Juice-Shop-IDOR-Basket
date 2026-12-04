# OWASP-Juice-Shop-IDOR-Basket

Deskripsi: Insecure Direct Object Reference (IDOR) atau Broken Object Level Authorization (BOLA) terjadi ketika aplikasi web menyediakan akses langsung ke objek berdasarkan identifier yang dikendalikan pengguna (seperti ID pada jalur endpoint API) tanpa memverifikasi secara memadai apakah pengguna yang terautentikasi berwenang mengakses objek tersebut. Pada OWASP Juice Shop, endpoint REST `/rest/basket/{id}` memungkinkan permintaan yang diautentikasi dengan token pengguna tertentu mengambil data keranjang belanja milik pengguna lain hanya dengan mengganti nilai ID keranjang pada path URL.

OWASP-Juice-Shop-BOLA-IDOR-Basket
Dokumentasi pengujian kerentanan akses objek tidak sah (IDOR / BOLA) pada endpoint `/rest/basket/{id}` di OWASP Juice Shop (http://192.168.1.20:3000) menggunakan peramban Firefox dan Burp Suite Professional.

Ringkasan Temuan

- Jenis Kerentanan: Broken Object Level Authorization (BOLA) / Insecure Direct Object Reference (IDOR) (CWE-639)
- Tingkat Keparahan Bug Ini: Medium
- Aplikasi Target: OWASP Juice Shop (http://192.168.1.20:3000)
- Endpoint dan Parameter Terdampak: GET /rest/basket/{id} (parameter path `id`)
- Bukti Konsep: Mengirimkan permintaan `GET /rest/basket/5` menggunakan token JWT milik akun `UserId: 26` (`bid: 6`) dan menerima respons HTTP 200 berisi isi keranjang milik `UserId: 16`.
- Perilaku yang Diamati: Server mengembalikan data detail keranjang belanja untuk ID objek yang berbeda dari `bid` pada token pengguna tanpa validasi kepemilikan objek yang memadai.

## Tingkat Keparahan (Critical, High, Medium, Low)

- Critical: Kerentanan yang memungkinkan kompromi sistem secara penuh atau dampak luas tanpa interaksi pengguna yang kompleks, seperti Remote Code Execution (RCE) langsung pada server atau akses data sensitif skala besar secara luas.
- High: Kerentanan yang memberikan dampak besar terhadap kerahasiaan, integritas, atau ketersediaan data dan akun pengguna, seperti eksfiltrasi data sensitif, bypass autentikasi kritis, atau akses tidak sah berskala luas.
- Medium: Kerentanan yang memberikan dampak moderat atau memerlukan kondisi tertentu seperti enumerasi ID objek pengguna lain dengan paparan data terbatas pada konteks aplikasi tertentu. Bug IDOR / BOLA pada temuan ini berada pada tingkat Medium.
- Low: Kerentanan dengan dampak kecil atau bersifat informasional maupun kelemahan minor yang sulit dimanfaatkan secara mandiri tanpa kerentanan pendukung lain.

Kesimpulan Tingkat Keparahan Temuan: Bug IDOR / BOLA pada endpoint `/rest/basket/{id}` diklasifikasikan sebagai Medium karena pengguna terautentikasi dapat membaca data keranjang milik pengguna lain melalui manipulasi ID pada path URL, dengan dampak yang bergantung pada sensitivitas informasi yang tersimpan pada objek keranjang.

## Catatan Teknis dan Rekognisi

- Validasi Kepemilikan Objek pada API: Token Bearer JWT pada permintaan memuat klaim `id` pengguna (`26`) dan `bid` (`6`), namun permintaan ke `/rest/basket/5` tetap mengembalikan status HTTP 200 dengan data milik `UserId: 16`.
- Pengamatan Burp Suite Pro: Proxy, Logger, dan Repeater merekam permintaan `GET /rest/basket/6` dan `GET /rest/basket/5` terhadap `192.168.1.20:3000` beserta respons JSON berstatus HTTP 200.
- Verifikasi Tampilan Peramban: Respons JSON mentah pada endpoint `/rest/basket/6` dan `/rest/basket/5` juga dapat diakses langsung di peramban Firefox sesuai konteks sesi pengujian.

## Dampak

- Akses Data Keranjang Pengguna Lain: Pengguna yang terautentikasi dapat melakukan enumerasi ID keranjang dan melihat isi keranjang belanja (produk, jumlah, dan informasi terkait objek) milik akun lain.
- Risiko Eskalasi atau Eksploitasi Lanjutan: Informasi ID objek atau struktur data internal yang terekspos dapat dimanfaatkan sebagai pijakan pengujian lanjutan terhadap endpoint terkait transaksi atau manajemen akun apabila kontrol otorisasi pada endpoint lain juga lemah.

## Log Bukti

- `Screenshot_2026-12-04_09_51_02.png`: Tampilan halaman keranjang (`/#/basket`) pada OWASP Juice Shop (`http://192.168.1.20:3000/#/basket`) di peramban Firefox.
- `Screenshot_2026-12-04_09_51_06.png`: Tab Proxy Intercept pada Burp Suite Professional yang menangkap permintaan `GET /rest/basket/6` beserta header `Authorization: Bearer` dan cookie sesi.
- `Screenshot_2026-12-04_09_52_48.png`: Tab Logger pada Burp Suite Professional yang mencatat riwayat permintaan `GET /rest/basket/6` dan endpoint terkait dengan status HTTP 200.
- `Screenshot_2026-12-04_09_53_03.png`: Tab Repeater pada Burp Suite Professional untuk `GET /rest/basket/6` yang mengembalikan respons JSON HTTP 200 (`UserId: 26`, `Apple Juice (1000ml)`).
- `Screenshot_2026-12-04_09_53_23.png`: Dialog `Show response in browser` pada Repeater untuk respons `GET /rest/basket/6`.
- `Screenshot_2026-12-04_09_53_34.png`: Tampilan respons mentah JSON `GET /rest/basket/6` pada peramban Firefox.
- `Screenshot_2026-12-04_09_54_20.png`: Tab Repeater pada Burp Suite Professional setelah mengubah ID menjadi `GET /rest/basket/5` dan menerima respons JSON HTTP 200 milik `UserId: 16` (`Eggfruit Juice (500ml)` dan `Raspberry Juice (1000ml)`).
- `Screenshot_2026-12-04_09_54_26.png`: Dialog `Show response in browser` pada Repeater untuk respons `GET /rest/basket/5`.
- `Screenshot_2026-12-04_09_54_39.png`: Tampilan respons mentah JSON `GET /rest/basket/5` pada peramban Firefox.

## Referensi

- Status CVE: Tidak Berlaku (Tidak ada ID CVE yang ditetapkan karena OWASP Juice Shop adalah aplikasi pelatihan yang sengaja dibuat rentan, sehingga temuan dipetakan ke klasifikasi kerentanan standar dibandingkan CVE perangkat lunak tertentu)
- CWE-639: Authorization Bypass Through User-Controlled Key (https://cwe.mitre.org/data/definitions/639.html)
- OWASP Top 10:2021 - A01:2021 Broken Access Control (https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- OWASP Testing Guide: Testing for Insecure Direct Object References (IDOR) (https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References)
- Dokumentasi OWASP Juice Shop (https://pwning.owasp-juice.shop/)
```[cite: 20, 21, 22, 23, 24, 25, 26, 27, 28]

Mau lanjutkan ke pengujian endpoint lain atau merapikan bagian tertentu dari laporan ini bro?
