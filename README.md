<div align="center">

<pre>
╔══════════════════════════════════════════════════════════════════════╗
║                                                                      ║
║     T H E   F A R R E L   C H R O N I C L E                           ║
║     ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─   ║
║     Field notes from an Informatics student · Indonesia 🇮🇩           ║
║     Vol. I  ·  Est. 2025  ·  Printer-friendly, bug-tolerant           ║
║                                                                      ║
╚══════════════════════════════════════════════════════════════════════╝
</pre>

![Edition](https://img.shields.io/badge/Edition-Vol.%20I-F4ECD8?style=flat-square&labelColor=8B6F47)
![Status](https://img.shields.io/badge/Status-Open%20to%20collaborate-C9973F?style=flat-square&labelColor=2B2318)
![Base](https://img.shields.io/badge/Base-Indonesia-A64B2A?style=flat-square&labelColor=2B2318)

</div>

---

## I. Front Page — About Me

<div style="background-color:#F4ECD8; color:#2B2318; padding:18px 22px; border:2px solid #8B6F47;">

Halo, saya **Muhammad Farrel Najwan** — mahasiswa Informatika yang sedang belajar membangun aplikasi web yang *benar-benar jalan*, bukan cuma jalan di tutorial.

Saya paling nyaman di bagian **QA & dokumentasi**, logika database, dan "bikin aplikasi tetap waras saat di-deploy": menulis pengujian otomatis, merapikan ERD, menyiapkan Docker, dan memastikan tiap fitur punya catatan yang jelas. Sisanya? Saya belajar sambil nyicil, dan menuliskannya di sini.

> *"cuman bisa pake ai"* — dulu cuma joke di bio, sekarang jadi pengingat: AI boleh bantu mengetik, tapi yang bertanggung jawab tetap manusia yang menguji. 🖋️

</div>

<br/>

```js
// index-card.txt · farrel@notebook
const farrel = {
  name: "Muhammad Farrel Najwan",
  role: "Informatics Student · QA & Documentation · DB-minded Builder",
  base: "Indonesia",
  currently: "Laravel 13 · PHP · PostgreSQL · MySQL · Docker",
  method: "Build → test → document → repeat",
  motto: "Tulis yang jujur, uji yang dibuat, simpan catatannya."
};
```

---

## II. Field Notes — Now & Next

| Kolom | Catatan |
| :--- | :--- |
| 🔭 **Now** | Praktikum web & basis data; memperdalam Laravel, MySQL *stored routine*, dan pengujian otomatis |
| 🧪 **Comfort zone** | PHPUnit, ERD, dokumentasi teknis, Docker, dan debugging alur transaksi |
| 🌱 **Learning** | Strategi test yang lebih rapi, desain database yang lebih aman, dan deploy yang tidak bikin panik |
| 👯 **Open to** | Kolaborasi praktikum, proyek kampus, dan kontribusi ke dokumentasi / open-source ramah pemula |
| 💬 **Ask me about** | LocArena, RedStock, setup Docker Laravel, atau gimana cara nulis 65 *feature test* tanpa gila |

---

## III. Apparatus — Tools on the Bench

*Hanya yang benar-benar terpakai di dua repo di bawah ini — bukan daftar wishlist.*

| Alat | Dipakai untuk | Jejak |
| :--- | :--- | :--- |
| **PHP 8.3 / 8.4** | Backend Laravel | LocArena, RedStock |
| **Laravel 13** | Routing, autentikasi/RBAC, service layer, scheduler | LocArena, RedStock |
| **Blade · Tailwind CSS 4 · Vite 8** | Tampilan & build aset | LocArena, RedStock |
| **PostgreSQL 18** | Booking, slot jam, constraint unik anti *double booking* | LocArena |
| **MySQL 8** | *Stored procedure*, *function*, *trigger*, *view*, kartu stok | RedStock |
| **Docker & Docker Compose** | Multi-stage build & orkestrasi aplikasi + database | LocArena |
| **PHPUnit 12** | 65 *feature test* + 12 *unit test* | LocArena, RedStock |
| **Git · GitHub · Railway** | Version control & deployment | Keduanya |

---

## IV. Catalogue of Works

> Dua entri nyata dari rak praktikum. Tanpa placeholder, tanpa project bayangan.

### № 01 · LocArena

`pplw-praktikum` · Proyek UAS PPLW Praktikum

[![Stars](https://img.shields.io/github/stars/Muhammad-Farrel-Najwan/pplw-praktikum?style=flat-square&labelColor=2B2318&color=C9973F&logo=github&logoColor=F4ECD8)](https://github.com/Muhammad-Farrel-Najwan/pplw-praktikum) ![PHP](https://img.shields.io/badge/PHP-8.4-777BB4?style=flat-square&labelColor=2B2318) ![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?style=flat-square&labelColor=2B2318) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18-4169E1?style=flat-square&labelColor=2B2318) ![Docker](https://img.shields.io/badge/Docker-ready-2496ED?style=flat-square&labelColor=2B2318)

Platform booking lapangan olahraga (futsal, badminton, basket, tenis, voli) dengan tiga peran: penyewa, pemilik venue, dan admin. Pencarian wilayah bertingkat, cek ketersediaan slot per jam, pembayaran dengan batas **15 menit**, dan pencegahan *double booking* lewat constraint database.

**Bagian yang saya kerjakan:** QA & dokumentasi — 65 *feature test* + 12 *unit test*, ERD & README, `Dockerfile` multi-stage + `docker-compose.yml`, master data wilayah, serta halaman laporan & rekap agregat.

[📖 Buka repo](https://github.com/Muhammad-Farrel-Najwan/pplw-praktikum) · [🚀 Live demo](https://locarena.up.railway.app)

---

### № 02 · RedStock

`Pbd-Praktikum` · Praktikum Pemrograman Basis Data

[![Stars](https://img.shields.io/github/stars/Muhammad-Farrel-Najwan/Pbd-Praktikum?style=flat-square&labelColor=2B2318&color=C9973F&logo=github&logoColor=F4ECD8)](https://github.com/Muhammad-Farrel-Najwan/Pbd-Praktikum) ![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?style=flat-square&labelColor=2B2318) ![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?style=flat-square&labelColor=2B2318) ![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=flat-square&labelColor=2B2318) ![Blade](https://img.shields.io/badge/Blade-Tailwind-F24E1E?style=flat-square&labelColor=2B2318)

Aplikasi manajemen stok & transaksi penjualan toko merchandise: pengadaan → approval → penerimaan → penjualan kasir → retur, dengan **kartu stok yang tercatat otomatis dari trigger database** dan kontrol akses lima peran.

**Sorotan teknis:** `fn_hitung_ppn`, `fn_hitung_harga_jual`, lima *stored procedure* transaksi yang idempotent, dan skema SQL yang bisa diimpor langsung ke MySQL / Railway.

[📖 Buka repo](https://github.com/Muhammad-Farrel-Najwan/Pbd-Praktikum)

---

| № 03 · Next on the shelf |
| :--- |
| *Sedang ditulis.* Kalau ada project baru yang sudah benar-benar jadi, entri ini akan diganti — bukan diisi project bayangan. |

---

## V. Contribution Trail

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Muhammad-Farrel-Najwan/Muhammad-Farrel-Najwan/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Muhammad-Farrel-Najwan/Muhammad-Farrel-Najwan/output/github-contribution-grid-snake.svg" />
  <img alt="GitHub contribution snake in vintage sepia" src="https://raw.githubusercontent.com/Muhammad-Farrel-Najwan/Muhammad-Farrel-Najwan/output/github-contribution-grid-snake.svg" width="100%" />
</picture>

<div align="center">

![Followers](https://img.shields.io/github/followers/Muhammad-Farrel-Najwan?style=flat-square&label=Followers&labelColor=2B2318&color=C9973F&logo=github&logoColor=F4ECD8)
![Stars](https://img.shields.io/github/stars/Muhammad-Farrel-Najwan?style=flat-square&label=Stars&labelColor=2B2318&color=A64B2A&logo=github&logoColor=F4ECD8)
![Views](https://komarev.com/ghpvc/?username=Muhammad-Farrel-Najwan&label=Profile%20Views&color=8B6F47&style=flat-square)

</div>

---

## VI. Correspondence

<div align="center">

*Mau ngobrol soal praktikum, testing, database, atau sekadar saling menyemangati? Kirim surat.*

<br/>

[![Gmail](https://img.shields.io/badge/Gmail-farrelnajwan089%40gmail.com-D14836?style=flat-square&labelColor=2B2318&color=D14836&logo=gmail&logoColor=white)](mailto:farrelnajwan089@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-muhammad--farrel--najwan-0077B5?style=flat-square&labelColor=2B2318&color=0077B5&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhammad-farrel-najwan-339859377/)
[![Instagram](https://img.shields.io/badge/Instagram-%40m__farrel__n-E4405F?style=flat-square&labelColor=2B2318&color=E4405F&logo=instagram&logoColor=white)](https://instagram.com/m_farrel_n)
[![Discord](https://img.shields.io/badge/Discord-farreln23__37711-5865F2?style=flat-square&labelColor=2B2318&color=5865F2&logo=discord&logoColor=white)](https://discord.com/)

</div>

---

<div align="center">

<pre>
 ┌──────────────────────────────────────────────────────────┐
 │  ◈  THE FARREL CHRONICLE  ·  COLOPHON                    │
 │  Typeset in Markdown & coffee. Ink: sepia. Paper: aged.  │
 │  No neon was harmed in the making of this profile.       │
 └──────────────────────────────────────────────────────────┘
</pre>

</div>
