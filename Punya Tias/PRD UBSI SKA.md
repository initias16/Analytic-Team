# Project Requirement Document (PRD)
## Portal Info Calon Mahasiswa UBSI Surakarta

| | |
|---|---|
| **Versi** | 1.0 (draft) |
| **Tanggal** | 29 November 2026 |
| **Penyusun** | Safitri Ning Tias (19250187) |
| **Teknologi utama** | Next.js |

---

## 1. Latar Belakang

Calon mahasiswa mencari informasi kampus lewat dua jalur utama: media sosial dan portal berita. Hasil pengamatan terhadap dua kanal informasi yang membahas Universitas Bina Sarana Informatika (UBSI) Kampus Surakarta menunjukkan bahwa keduanya belum menjawab kebutuhan calon mahasiswa secara terstruktur:

- **Instagram @bsi_surakarta** memiliki 3.095 postingan, 2.766 followers, dan 1.705 following (per 29 November 2026). Foto kegiatan, poster, dan reels tercampur dalam satu grid tanpa pengelompokan.
- **solohitz.com** adalah portal berita umum (WordPress) dengan topik yang sangat lebar. Kategori "Info Kampus"-nya didominasi berita kegiatan, bukan data yang membantu calon mahasiswa mengambil keputusan.
- Di wilayah Solo Raya terdapat sedikitnya **11 kampus pesaing** dengan **103 program studi** (hasil crawling data), sehingga calon mahasiswa membutuhkan cara untuk membandingkan pilihan.

Aplikasi ini dirancang sebagai **pusat informasi terstruktur** yang menjawab celah tersebut.

## 2. Tujuan

1. Menyediakan satu tempat yang rapi untuk informasi calon mahasiswa UBSI Surakarta (program studi, pendaftaran, biaya, beasiswa, kegiatan, prestasi, alumni).
2. Memisahkan konten berdasarkan **kategori** dan **format** (poster, video/reels, foto, artikel) agar mudah dicari.
3. Memungkinkan calon mahasiswa **membandingkan** UBSI Surakarta dengan kampus lain di Solo Raya.
4. Mengarahkan pengunjung ke tindakan pendaftaran dengan jelas.

### Indikator keberhasilan (usulan)

| Indikator | Target |
|---|---|
| Pengunjung menemukan info pendaftaran | maksimal 2 klik dari beranda |
| Skor Lighthouse (Performance, SEO) | minimal 90 |
| Klik tombol "Daftar" / WhatsApp | meningkat dibanding link di bio Instagram (diukur setelah peluncuran) |
| Halaman dapat dibuka dengan nyaman di ponsel | lolos uji tampilan mobile |

## 3. Ruang Lingkup

**Termasuk (in scope)**
- Website publik responsif berbasis Next.js
- Halaman program studi, perbandingan kampus, pusat konten, pusat info pendaftaran
- Panel admin sederhana untuk mengelola konten dan data

**Tidak termasuk (out of scope)**
- Sistem pendaftaran mahasiswa online penuh dan pembayaran
- Aplikasi mobile native
- Integrasi otomatis (auto-post) ke Instagram

## 4. Analisis Kompetitor

### 4.1 Kampus pesaing di Solo Raya

Sumber: crawling data (Manus AI) yang dibersihkan manual. Kolom jumlah program studi dihitung per kampus, bukan per baris data.

| Kampus | Jenis | Kota | Jumlah prodi (data) | Prodi bidang IT/komputer |
|---|---|---|---|---|
| Universitas Duta Bangsa Surakarta | Swasta | Surakarta | 30 | Sistem Informasi; Teknik Informatika; Teknik Komputer; Teknologi Informasi; Teknologi Rekayasa Perangkat Lunak |
| Universitas Sebelas Maret | Negeri | Surakarta | 16 | Informatika; Teknik Informatika; Teknologi Informasi dan Kecerdasan Artifisial |
| Universitas Muhammadiyah Surakarta | Swasta | Sukoharjo | 10 | Informatika; Kecerdasan Buatan; Pendidikan Teknik Informatika; Sistem Informasi; Teknik Informatika |
| Institut Teknologi Bisnis AAS Indonesia | Swasta | Sukoharjo | 9 | Informatika |
| Politeknik Indonusa Surakarta | Swasta | Surakarta | 9 | Teknologi Rekayasa Perangkat Lunak |
| Universitas Surakarta | Swasta | Karanganyar | 8 | Teknik Informatika |
| Universitas Slamet Riyadi | Swasta | Surakarta | 6 | Informatika; Pendidikan Teknologi Informasi |
| Universitas Widya Dharma Klaten | Swasta | Klaten | 6 | Manajemen Informatika; Teknik Informatika |
| STMIK AMIKOM Surakarta | Swasta | Sukoharjo | 3 | Informatika; Manajemen Informatika; Teknologi Informasi |
| Universitas Muhammadiyah Klaten | Swasta | Klaten | 3 | Teknologi Informasi |
| Universitas Tunas Pembangunan | Swasta | Surakarta | 3 | Sistem Informasi Kota Cerdas |
| **UBSI Surakarta (pembanding)** | Swasta | Surakarta | 2 | Sistem Informasi; Sistem Informasi Akuntansi |

### 4.2 Kelemahan solohitz.com

Pengamatan pada halaman beranda, 29 November 2026.

| No | Aspek | Temuan | Dampak |
|---|---|---|---|
| 1 | Fokus konten | Topik terlalu lebar (berita, religi, game, bugar, CPNS, AI) | Tidak ada identitas jelas bagi calon mahasiswa |
| 2 | Struktur kategori | Menu "Teknologi" mengarah ke `/category/teknologiinformasi/`, sedangkan artikel baru memakai `/category/teknologi/` | Konten terpecah, navigasi dan SEO membingungkan |
| 3 | Info kampus | Berisi berita kegiatan tanpa data terstruktur (prodi, biaya, jadwal daftar) | Calon mahasiswa tidak bisa membandingkan atau memutuskan |
| 4 | Konten populer | "Paling Banyak Dilihat" masih artikel 2023-2024 dengan views di kisaran ribuan | Engagement konten baru rendah |
| 5 | Visual | Banyak thumbnail berupa gambar hasil generator AI yang generik | Branding lemah |
| 6 | SEO | Meta description hanya "Info Solo Terkini" | Kurang optimal di mesin pencari |
| 7 | Fitur | Hanya pencarian dasar, tanpa filter atau perbandingan | Pengalaman pengguna statis |
| 8 | Kualitas teknis | Teks "Tidak ada laman yang di load" muncul pada pagination | Terkesan kurang terawat |

### 4.3 Kelemahan Instagram @bsi_surakarta

Pengamatan pada profil dan grid, 29 November 2026.

| No | Aspek | Temuan | Dampak |
|---|---|---|---|
| 1 | Struktur konten | Foto kegiatan, poster, dan reels tercampur dalam satu grid tanpa dipilah | Sulit menemukan jenis konten tertentu |
| 2 | Highlight | Hanya 3 highlight (Beaclass, FEB, FTI) | Tidak ada highlight pendaftaran, beasiswa, biaya, atau alumni |
| 3 | Konsistensi visual | Poster bernuansa biru relatif seragam, tetapi foto dokumentasi dan beberapa konten bergaya ilustrasi tampil berbeda | Identitas visual tidak seragam |
| 4 | Call-to-action | Bio memuat WhatsApp dan tautan pendaftaran, tetapi grid hampir tidak memuat konten khusus ajakan daftar | Tautan ada namun tidak dipromosikan lewat konten |
| 5 | Pertumbuhan akun | 3.095 postingan dibanding 2.766 followers; following 1.705 | Usaha konten belum sebanding dengan pertumbuhan audiens |
| 6 | Data belum diamati | Engagement dan frekuensi posting | [lengkapi dari 12 postingan terakhir] |

### 4.4 Ringkasan celah dan peluang

| Celah yang ditemukan | Peluang bagi aplikasi |
|---|---|
| Konten tercampur tanpa pengelompokan | Pusat konten dengan filter kategori dan format |
| Info pendaftaran tidak menonjol | Halaman khusus pendaftaran, beasiswa, dan biaya |
| Info kampus tidak terstruktur | Halaman program studi dengan data terstruktur |
| Tidak ada perbandingan antarkampus | Fitur bandingkan kampus dan prodi |
| SEO dan struktur URL lemah | URL rapi, satu kategori per topik, meta per halaman |

## 5. Pengguna Sasaran

| Persona | Kebutuhan utama |
|---|---|
| **Calon mahasiswa** (lulusan SMA/SMK) | Mencari prodi, membandingkan kampus, tahu cara dan jadwal daftar |
| **Orang tua** | Mengetahui akreditasi, biaya, beasiswa, dan prospek kerja |
| **Admin/Humas kampus** | Mengelola konten dan data dengan mudah tanpa coding |

## 6. User Stories

1. Sebagai calon mahasiswa, saya ingin melihat daftar program studi beserta akreditasi dan jenjangnya agar bisa memilih jurusan.
2. Sebagai calon mahasiswa, saya ingin membandingkan UBSI Surakarta dengan kampus lain agar yakin dengan pilihan saya.
3. Sebagai calon mahasiswa, saya ingin memfilter konten berdasarkan jenis (poster, video, foto) agar cepat menemukan yang saya cari.
4. Sebagai orang tua, saya ingin menemukan info biaya dan beasiswa dalam satu halaman.
5. Sebagai admin, saya ingin mengunggah dan mengkategorikan konten agar tampil rapi di website.

## 7. Kebutuhan Fungsional

Prioritas memakai metode MoSCoW: **M** (Must), **S** (Should), **C** (Could).

| ID | Kebutuhan | Prioritas |
|---|---|---|
| FR-01 | Beranda berisi ringkasan prodi, tombol daftar, dan konten terbaru | M |
| FR-02 | Halaman daftar dan detail program studi (jenjang, akreditasi, deskripsi) | M |
| FR-03 | Pusat konten dengan filter kategori (info daftar, kegiatan, prestasi, alumni) dan format (poster, video, foto, artikel) | M |
| FR-04 | Halaman pusat pendaftaran (alur, jadwal, biaya, beasiswa, kontak WhatsApp) | M |
| FR-05 | Fitur perbandingan kampus dan prodi memakai data kampus pesaing | M |
| FR-06 | Pencarian dengan filter | S |
| FR-07 | Panel admin: kelola konten, kategori, program studi, dan data kampus pembanding | M |
| FR-08 | Autentikasi admin (login) | M |
| FR-09 | Tombol bagikan dan tautan ke Instagram resmi | S |
| FR-10 | Formulir minat/tanya jawab calon mahasiswa | C |
| FR-11 | Statistik kunjungan sederhana | C |

## 8. Kebutuhan Non-Fungsional

| Kategori | Kebutuhan |
|---|---|
| Performa | Waktu muat halaman utama di bawah 3 detik pada koneksi 4G |
| SEO | Meta title dan description unik per halaman, sitemap, URL bersih |
| Responsif | Mobile-first, nyaman dari lebar 360 px |
| Keamanan | Autentikasi admin, validasi input, HTTPS |
| Aksesibilitas | Kontras warna memadai, teks alternatif pada gambar |
| Keterawatan | Kode berbahasa TypeScript, struktur folder konsisten |

## 9. Rancangan Teknologi (Tech Stack)

| Lapisan | Pilihan (usulan) | Alasan |
|---|---|---|
| Framework | **Next.js** (App Router) | Server-side rendering dan static generation baik untuk SEO |
| Bahasa | TypeScript | Mengurangi bug dan memudahkan perawatan |
| Styling | Tailwind CSS | Cepat dan konsisten untuk UI responsif |
| Database | PostgreSQL (mis. Supabase) | Data relasional: kampus, prodi, konten |
| ORM | Prisma | Query aman dan mudah dibaca |
| Autentikasi | Auth.js (NextAuth) | Login admin |
| Penyimpanan media | Supabase Storage atau Cloudinary | Unggah poster dan foto |
| Hosting | Vercel | Terintegrasi langsung dengan Next.js |
| Data awal | Seed dari `kampus_pesaing_bersih.csv` | Data kampus pesaing langsung terpakai |

## 10. Struktur Halaman dan Alur Pengguna

### Peta situs

```
/                       Beranda
/program-studi          Daftar prodi
/program-studi/[slug]   Detail prodi
/konten                 Pusat konten (filter kategori + format)
/konten/[slug]          Detail konten/artikel
/bandingkan             Perbandingan kampus & prodi
/pendaftaran            Pusat info pendaftaran, biaya, beasiswa
/admin                  Panel admin (login)
```

### Alur utama calon mahasiswa

```
Beranda -> Program Studi -> Detail Prodi -> Bandingkan Kampus -> Pendaftaran -> WhatsApp
```

## 11. Rancangan Data (Entitas Utama)

| Entitas | Atribut penting |
|---|---|
| Kampus | id, nama, jenis, alamat, kota, website, instagram |
| ProgramStudi | id, kampus_id, jurusan, nama_prodi, jenjang, akreditasi |
| Konten | id, judul, slug, kategori, format, isi/media, tanggal, status |
| Kategori | id, nama |
| Admin | id, nama, email, password (hash) |

Relasi: satu Kampus memiliki banyak ProgramStudi; satu Kategori memiliki banyak Konten.

## 12. Timeline (usulan 6 minggu)

| Minggu | Kegiatan |
|---|---|
| 1 | Finalisasi PRD, verifikasi data kampus (PDDikti), desain wireframe |
| 2 | Setup proyek Next.js, database, seed data CSV |
| 3 | Halaman prodi dan perbandingan kampus |
| 4 | Pusat konten dengan filter, halaman pendaftaran |
| 5 | Panel admin dan autentikasi |
| 6 | Pengujian, perbaikan SEO/performa, deploy, dokumentasi |

## 13. Risiko dan Mitigasi

| Risiko | Mitigasi |
|---|---|
| Data hasil crawling AI tidak akurat | Verifikasi ke PDDikti dan situs resmi kampus, kosongkan data yang belum pasti |
| Konten tidak diperbarui admin | Antarmuka admin dibuat sesederhana mungkin |
| Perbandingan dianggap tidak netral | Tampilkan data faktual beserta sumber dan tanggal pembaruan |
| Waktu pengerjaan terbatas | Kerjakan kebutuhan prioritas Must terlebih dahulu |

## 14. Lampiran

- **Sumber data kampus:** crawling Manus AI, dibersihkan menjadi `Kampus pesaing bersih.csv` (103 baris, 11 kampus).
- **Metode analisis kompetitor:** pengamatan langsung beranda solohitz.com dan profil Instagram @bsi_surakarta pada 29 November 2026.
- **Keterbatasan:** engagement dan frekuensi posting Instagram belum diukur; skor kecepatan solohitz.com belum diuji dengan PageSpeed Insights.
