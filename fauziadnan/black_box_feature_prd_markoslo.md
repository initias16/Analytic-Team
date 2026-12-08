# PRODUCT REQUIREMENTS DOCUMENT (PRD)

**Modul: Competitor & Trend Intelligence (Analisis Kompetitor & Radar Tren Kampus)**

| Atribut Dokumen | Detail |
| :---- | :---- |
| **Produk Utama** | Markoslo (`https://markoslo.vercel.app`) |
| **Nama Modul** | Competitor & Trend Intelligence |
| **Jenis PRD** | Black-Box Feature PRD (Penambahan Modul pada Sistem Eksisting) |
| **Divisi Pengusul** | Marcom Analytic UBSI Kampus Surakarta |
| **Tanggal** | 25 November 2026 |
| **Status** | Menunggu Tinjauan Koordinator & Tim Developer |

\---

## 1\. Ringkasan Eksekutif & Pendekatan Black-Box

Dokumen ini mendefinisikan kebutuhan produk untuk penambahan modul **Competitor & Trend Intelligence** di dalam aplikasi web **Markoslo**.

Karena dokumen ini disusun menggunakan pendekatan **Black-Box**, seluruh spesifikasi berfokus pada **perilaku sistem yang dapat diamati** (*input*, aturan validasi, alur interaksi, dan *output* tampilan) tanpa bergantung pada arsitektur *source code*, *framework*, atau struktur *database* internal Markoslo saat ini. Pengelolaan dataset dirancang terpusat melalui **Panel Admin** menggunakan mekanisme *Bulk Import* (CSV/XLSX) dan formulir CRUD standar agar selaras dengan alur pengumpulan data berbasis AI (*Manus.im*).

\---

## 2\. Latar Belakang & Permasalahan

### 2.1. Konteks Saat Ini

Platform Markoslo telah berjalan efektif sebagai sistem pencatatan kontribusi dan poin mahasiswa BJU lintas divisi (mulai dari tim konten Reels, *Digital Journalist*, *School Relations*, hingga *CRM Data Engineer*). Namun, divisi Marcom belum memiliki repositori intelijen kompetitor yang terstruktur di dalam platform yang sama.

### 2.2. Permasalahan yang Ingin Diselesaikan

1. **Data Kompetitor Tersebar:** Informasi mengenai prodi pesaing (khususnya rumpun Sistem Informasi, Sistem Informasi Akuntansi, dan Informatika), peta sebaran kampus di Solo Raya, dan berita terkini masih tersebar di berbagai tautan dan file terpisah.  
2. **Keterlambatan Bahan Strategi Konten:** Tim kreatif (*Copywriter*, *Video Editor*, *SEO Writer*) dan tim lapangan (*EduFair / School Relations*) membutuhkan rujukan cepat mengenai keunggulan komparatif UBSI Surakarta dan tren aktivitas promosi kampus sekitar.  
3. **Risiko Inkonsistensi Data Mentah:** Hasil riset otomatis dari *tools* seperti Manus.im sering mengandung format tanggal tidak seragam, duplikasi entitas kampus, data biaya/koordinat yang belum lengkap, serta kategori berita yang terlalu variatif sehingga membutuhkan lapisan validasi sebelum dipublikasikan ke tim.

\---

## 3\. Tujuan & Target Keberhasilan (Goals & KPIs)

### 3.1. Tujuan Utama

* Menyediakan menu khusus di **Panel Admin Markoslo** untuk mengelola dan mengimpor dataset kampus pesaing, perbandingan prodi, dan berita terkini secara efisien.  
* Menyediakan halaman **Analisis Kompetitor & Tren** di sisi pengguna Markoslo agar seluruh kontributor dapat memfilter, membandingkan, dan memanfaatkan data sebagai dasar eksekusi pemasaran.

### 3.2. Indikator Keberhasilan (Versi 1.0)

* **Kelengkapan Data Awal:** Minimal 8–10 kampus pesaing utama di wilayah Solo Raya terdata lengkap beserta titik lokasi, minimal 20 prodi serumpun (SI, SIA, Informatika), dan minimal 25–30 berita terbaru dalam rentang 3–6 bulan terakhir.  
* **Efisiensi Input Admin:** Proses pembaruan dataset bulanan melalui *Bulk Import* CSV/XLSX membutuhkan waktu kurang dari 10 menit tanpa harus melakukan input manual satu per satu.  
* **Akurasi Tampilan:** 100% data yang tampil di sisi pengguna lolos validasi format dasar (tanggal terurut kronologis, kategori baku, tautan sumber dapat dibuka).

\---

## 4\. Target Pengguna & Hak Akses

Modul ini memanfaatkan sistem autentikasi dan peran yang sudah ada di Markoslo dengan pembagian hak akses sebagai berikut:

| Peran Pengguna | Relevansi Peran di Markoslo | Hak Akses Modul |
| :---- | :---- | :---- |
| **Admin / Tim Marcom Analytic** | *Marketing Data Analyst (Insight & Report)*, *Marketing Data Scientist & AI Specialist*, *CRM Data Engineer & Validator*, *Admin Utama* | **Full Access (CRUD & Bulk Import):** Mengunduh template CSV, mengunggah dataset, melakukan kurasi/validasi, mengedit, mengarsipkan (*Draft/Published*), dan menghapus data melalui Panel Admin. |
| **Kontributor / Anggota Marcom** | *Video Editor (Reels)*, *Digital Journalist (Solohitz)*, *Copywriter*, *School Relations*, *EduFair Consultant*, *Public Speaker* | **Read-Only Access:** Melihat ringkasan metrik, mengeksplorasi peta lokasi kampus pesaing, memfilter tabel perbandingan prodi, membaca ringkasan berita terkini, dan membuka tautan sumber asli. |

\---

## 5\. Ruang Lingkup (Scope)

### 5.1. In-Scope (Termasuk pada Versi 1.0)

* Menu pengelolaan data pada **Panel Admin** untuk 3 entitas: **Lokasi Kampus**, **Prodi Pesaing**, dan **Berita Terkini**.  
* Fitur **Bulk Import (CSV/XLSX)** dengan pratinjau (*preview*), validasi kolom wajib, serta pencegahan duplikasi berbasis `kode\_kampus` dan `url\_berita`.  
* Halaman tampilan **Competitor & Trend Intelligence** di sisi pengguna Markoslo yang terbagi menjadi 3 tab/bagian utama: Peta Sebaran Lokasi, Komparasi Prodi, dan Radar Berita.  
* Fitur pencarian teks (*search*), penyaringan (*filter*), pengurutan (*sorting*), dan ekspor hasil filter ke CSV untuk kebutuhan pelaporan rapat.

### 5.2. Out-of-Scope (Di Luar Versi 1.0)

* *Web scraping* otomatis atau integrasi API langsung ke Manus.im dari server Markoslo (pengumpulan data tetap dilakukan di luar sistem lalu diunggah via Panel Admin).  
* Integrasi otomatis penambahan poin kontribusi Markoslo setiap kali admin mengunggah data (klaim poin tetap mengikuti alur pelaporan tugas eksisting).  
* Notifikasi otomatis berbasis WhatsApp/Email saat berita kompetitor baru diterbitkan.  
* Analisis sentimen otomatis menggunakan LLM di dalam aplikasi.

\---

## 6\. Spesifikasi Kebutuhan Fungsional

### 6.1. Sisi Panel Admin (Manajemen Dataset)

#### `FR-ADM-01` — Unduh Template & Bulk Import Dataset (CSV/XLSX)

* Admin dapat mengunduh file template CSV standar untuk masing-masing entitas (`kampus\_pesaing`, `prodi\_pesaing`, `berita\_kampus`).  
* Admin dapat mengunggah file `.csv` atau `.xlsx` pada form impor.  
* Sistem menampilkan tabel pratinjau (*preview*) maksimal 20 baris pertama beserta ringkasan validasi: jumlah baris valid, jumlah baris bermasalah (*error*), dan jumlah baris terdeteksi duplikat.  
* Sistem mendukung mode impor: **Tambah Data Baru (*Append*)** atau **Perbarui Jika Sudah Ada (*Upsert*)** berdasarkan kunci unik entitas.

#### `FR-ADM-02` — CRUD Data Lokasi Kampus Pesaing

* Admin dapat menambah, melihat, mengubah, dan menghapus profil kampus pesaing.  
* Admin dapat melihat indikator kelengkapan koordinat (menandai kampus yang belum memiliki `latitude`/`longitude` agar mudah dilengkapi).

#### `FR-ADM-03` — CRUD Data Prodi Serumpun (SI, SIA, Informatika)

* Admin dapat mengelola daftar prodi yang tertaut ke `kode\_kampus` tertentu.  
* Setiap prodi wajib dipetakan ke salah satu `rumpun\_acuan` (`SI`, `SIA`, atau `Informatika`) agar perbandingan antar-kampus tetap akurat meskipun penamaan resmi prodi berbeda-beda (misal: *Ilmu Komputer*, *Teknik Informatika*, *RPL*).  
* Admin dapat menyembunyikan jenjang di luar fokus perbandingan (misal: `S2`/`S3`) menggunakan status visibilitas agar halaman pengguna tetap *apple-to-apple* dengan jenjang `D3`/`D4`/`S1`.

#### `FR-ADM-04` — CRUD & Kurasi Radar Berita Terkini

* Admin dapat menambah, menyunting ringkasan, mengubah kategori baku, mengganti status publikasi (`Published` / `Draft`), dan menghapus artikel berita.  
* Sistem menandai baris yang memiliki format tautan tidak valid atau tanggal tidak terbaca.

\---

### 6.2. Sisi Pengguna Markoslo (Dashboard Intelijen)

#### `FR-USR-01` — Kartu Ringkasan Metrik (KPI Cards)

Bagian teratas halaman menampilkan 4 ringkasan metrik dinamis:

1. Total Kampus Pesaing Terdata (beserta sebaran wilayah Kota/Kabupaten).  
2. Total Prodi Serumpun Dipantau (dengan rincian singkat jumlah SI, SIA, dan Informatika).  
3. Jumlah Berita Terkini (30 hari terakhir / total arsip aktif).  
4. Tanggal Pembaruan Dataset Terakhir (*Last Updated*).

#### `FR-USR-02` — Tab Peta Sebaran & Radius Lokasi Kampus

* Menampilkan peta interaktif dengan penanda (*pin*) khusus untuk **UBSI Kampus Surakarta** sebagai titik referensi pusat dan penanda berbeda untuk kampus pesaing.  
* Mengklik *pin* kampus menampilkan kartu ringkas (*pop-up*): nama kampus, alamat, estimasi jarak dari UBSI Surakarta (km), jumlah prodi serumpun terdata, dan tombol cepat menuju daftar prodi/berita kampus tersebut.  
* Di bawah atau samping peta tersedia tabel daftar kampus yang dapat diurutkan berdasarkan jarak terdekat (`jarak\_dari\_ubsi\_km`).  
* Kampus yang koordinatnya belum tersedia tetap tampil di tabel daftar dengan label `"Koordinat belum tersedia"` tanpa menyebabkan komponen peta *crash*.

#### `FR-USR-03` — Tab Tabel Komparasi Prodi

* Menampilkan tabel interaktif perbandingan prodi pesaing dengan kolom utama: Nama Kampus, Rumpun Acuan, Nama Prodi, Jenjang, Akreditasi (label singkat), Estimasi Biaya/Semester, Fokus Keunggulan, dan tautan sumber.

* Menyediakan kontrol pencarian (berdasarkan nama kampus, prodi, atau kata kunci keunggulan) serta filter multi-kriteria:

  * **Rumpun Acuan:** `Semua`, `SI`, `SIA`, `Informatika`.  
  * **Jenjang:** `Semua`, `D3`, `D4`, `S1`.  
  * **Akreditasi:** `Semua`, `Unggul`, `Baik Sekali`, `Baik`, `Lainnya / Belum Terdata`.  
* Jika kolom `keterangan\_akreditasi` (nomor SK/masa berlaku) tersedia, informasi tersebut ditampilkan lewat *tooltip* atau baris detail agar tabel tetap ringkas.

#### `FR-USR-04` — Tab Radar Berita Terkini Kampus Sekitar

* Menampilkan daftar berita terbaru dalam format *card list* yang secara default diurutkan dari `tanggal\_publikasi` terbaru ke terlama.  
* Setiap kartu menampilkan: lencana kategori topik (*badge*), nama kampus, tanggal publikasi, judul berita, ringkasan 2–3 kalimat, dan tombol **"Baca Sumber Asli"** (terbuka di tab baru).  
* Menyediakan filter berdasarkan **Nama Kampus**, **Kategori Topik** (`PMB`, `Prestasi`, `Event`, `Kerja Sama`, `Umum`), dan pencarian kata kunci judul/ringkasan.

\---

## 7\. Skema Data & Aturan Validasi Import

Skema berikut menjadi kontrak data (*data contract*) antara hasil olahan dataset dari **Manus.im** dengan fitur *Import CSV/XLSX* di Panel Admin Markoslo.

### 7.1. Entitas `kampus\_pesaing`

| Nama Kolom | Tipe Data | Wajib | Kunci Unik | Aturan Validasi & Normalisasi |
| :---- | :---- | :---: | :---: | :---- |
| `kode\_kampus` | String | Ya | **PK** | Huruf kapital tanpa spasi, maks. 15 karakter (contoh: `UMS`, `UNS`, `UDB`, `AMIKOM\_SLO`, `TSU`). Mencegah duplikasi entitas (misal: penggabungan kampus). |
| `nama\_kampus` | String | Ya | Tidak | Nama resmi perguruan tinggi. |
| `alamat\_lengkap` | Text | Ya | Tidak | Alamat jalan dan kecamatan kampus. |
| `kota\_kabupaten` | String | Ya | Tidak | Standar wilayah (contoh: `Kota Surakarta`, `Kab. Sukoharjo`, `Kab. Karanganyar`). |
| `latitude` | Decimal | Tidak | Tidak | Angka desimal rentang `-90` s.d. `90`. Nilai kosong atau `"Tidak tersedia"` dikonversi menjadi `NULL`. |
| `longitude` | Decimal | Tidak | Tidak | Angka desimal rentang `-180` s.d. `180`. Nilai kosong atau `"Tidak tersedia"` dikonversi menjadi `NULL`. |
| `jarak\_dari\_ubsi\_km` | Float | Tidak | Tidak | Angka numerik murni dalam km (contoh: `2.0`, `5.4`), tanpa satuan teks `"km"`. |
| `website\_resmi` | URL | Tidak | Tidak | Harus diawali `http://` atau `https://`. |

### 7.2. Entitas `prodi\_pesaing`

| Nama Kolom | Tipe Data | Wajib | Relasi | Aturan Validasi & Normalisasi |
| :---- | :---- | :---: | :---: | :---- |
| `kode\_kampus` | String | Ya | **FK** | Harus cocok dengan `kode\_kampus` yang sudah terdaftar di `kampus\_pesaing`. |
| `rumpun\_acuan` | Enum | Ya | — | Hanya menerima nilai baku: `SI`, `SIA`, `Informatika`. |
| `nama\_prodi` | String | Ya | — | Nama resmi prodi di kampus pesaing. |
| `jenjang` | Enum | Ya | — | Wajib diseragamkan menjadi: `D3`, `D4`, `S1` (opsional `S2`/`S3` jika disetujui admin). Format seperti `S-1` atau `D-3` ditolak/dinormalisasi saat validasi. |
| `akreditasi` | Enum | Ya | — | Label singkat baku: `Unggul`, `Baik Sekali`, `Baik`, `A`, `B`, `C`, atau `Belum Terdata`. |
| `keterangan\_akreditasi` | Text | Tidak | — | Detail nomor SK, lembaga akreditasi (LAM INFOKOM / BAN-PT), dan masa berlaku. |
| `estimasi\_biaya\_semester` | String | Tidak | — | Kisaran nominal atau teks `"Belum dipublikasikan"` jika kampus tidak merilis angka terbuka. |
| `fokus\_keunggulan` | Text | Ya | — | Ringkasan spesialisasi, kelas *hybrid*, fasilitas lab, atau sertifikasi prodi. |
| `link\_sumber` | URL | Ya | — | Tautan halaman resmi prodi/PDDIKTI berawalan `http://` atau `https://`. |
| `is\_visible` | Boolean | Tidak | — | Default `true`. Digunakan untuk menyembunyikan prodi di luar jenjang target tanpa menghapus arsip. |

### 7.3. Entitas `berita\_kampus`

| Nama Kolom | Tipe Data | Wajib | Relasi / Unik | Aturan Validasi & Normalisasi |
| :---- | :---- | :---: | :---: | :---- |
| `kode\_kampus` | String | Ya | **FK** | Harus cocok dengan `kode\_kampus` di `kampus\_pesaing`. |
| `judul\_berita` | String | Ya | — | Maks. 255 karakter. |
| `tanggal\_publikasi` | Date | Ya | — | Wajib berformat ISO `YYYY-MM-DD` (contoh: `2026-11-24`). Teks tanggal non-standar harus ditolak saat impor agar pengurutan akurat. |
| `kategori\_topik` | Enum | Ya | — | Hanya menerima 5 nilai baku: `PMB`, `Prestasi`, `Event`, `Kerja Sama`, `Umum`. |
| `ringkasan` | Text | Ya | — | Intisari berita 2–3 kalimat (disarankan maks. 500 karakter). |
| `url\_berita` | URL | Ya | **Unique** | Mencegah berita yang sama terimpor dua kali saat pembaruan bulanan. |
| `status` | Enum | Tidak | — | `Published` atau `Draft` (default `Published` untuk hasil impor yang sudah dikurasi). |

\---

## 8\. Alur Pengguna (User Flows) & Penanganan Kondisi Khusus

### 8.1. Alur Impor Dataset (Admin / Tim Analytic)

1. Tim Analytic menghasilkan dataset awal via Manus.im dan melakukan pembersihan (*cleaning*) sesuai template kolom Bagian 7\.  
2. Admin login ke Markoslo dan membuka **Panel Admin → Intelijen Kompetitor**.  
3. Admin memilih tab entitas yang ingin diimpor (urutan wajib: **Lokasi Kampus** terlebih dahulu, baru **Prodi Pesaing** dan **Berita Terkini**).  
4. Admin mengunggah file `.csv` / `.xlsx` dan sistem menjalankan validasi otomatis.  
5. Jika terdapat baris *error* (misal: `kode\_kampus` tidak ditemukan atau format tanggal salah), sistem menampilkan nomor baris dan alasan kesalahannya agar Admin dapat memperbaiki file atau memilih opsi *"Lewati baris error & impor baris valid"*.  
6. Admin menekan tombol **Konfirmasi Impor**, data tersimpan, dan timestamp *Last Updated* diperbarui.

### 8.2. Alur Eksplorasi Strategi (Tim Konten / Lapangan)

1. Kontributor (misal: *Copywriter* atau *School Relations*) login ke Markoslo dan membuka menu **Analisis Kompetitor**.  
2. Untuk persiapan kunjungan SMA/SMK, pengguna membuka tab **Komparasi Prodi**, memilih filter `Rumpun: Informatika` dan `Jenjang: S1`, lalu melihat peta akreditasi dan nilai jual kompetitor terdekat.  
3. Untuk mencari ide konten mingguan, pengguna membuka tab **Radar Berita**, memilih filter `Kategori: PMB` atau `Kerja Sama`, membaca ringkasan tren (seperti program internasionalisasi atau fasilitas lab AI pesaing), lalu menyusun *angle* konten tandingan bagi UBSI Surakarta.

### 8.3. Penanganan Kondisi Khusus (*Edge Cases*)

* **Data Kosong / Tidak Tersedia:** Jika `estimasi\_biaya\_semester` kosong, UI menampilkan teks abu-abu `"Belum dipublikasikan"` (bukan ruang kosong atau `null`).  
* **Koordinat Belum Lengkap:** Jika sebagian kampus memiliki `latitude`/`longitude` bernilai `NULL`, peta tetap merender *pin* untuk kampus yang memiliki koordinat valid disertai pemberitahuan kecil: *"Menampilkan X dari Y kampus di peta (Z kampus belum memiliki koordinat)."*  
* **Kampus Tanpa Berita:** Jika pengguna memilih filter kampus yang belum memiliki artikel berita (0 berita), sistem menampilkan *empty state* yang informatif: *"Belum ada berita terbaru yang tercatat untuk kampus ini."*  
* **Duplikasi Entitas Saat Impor:** Jika file CSV berita mengandung `url\_berita` yang sudah ada di sistem, sistem secara otomatis mengabaikan atau menimpanya (sesuai mode *Append/Upsert*) tanpa membuat kartu berita ganda.

\---

## 9\. Kebutuhan Non-Fungsional (NFR)

* **Responsivitas UI:** Seluruh tabel komparasi, kartu berita, dan peta lokasi harus dapat diakses dengan nyaman baik melalui desktop (untuk kerja analitik & admin) maupun perangkat *mobile* (untuk tim lapangan *EduFair / School Relations*).  
* **Performa Muat Halaman:** Pemfilteran dan pencarian pada data hingga 500 baris prodi/berita harus merespons secara instan (\< 1 detik).  
* **Keamanan Akses:** Endpoint atau halaman **Panel Admin** (CRUD dan *Bulk Import*) hanya boleh dapat diakses oleh akun dengan hak akses Admin/Analytic; kontributor biasa yang mencoba mengakses URL admin langsung harus dialihkan (*redirect*) atau mendapat pesan akses ditolak.  
* **Integritas Tautan Eksternal:** Seluruh tautan menuju website kampus dan artikel berita wajib dibuka di tab baru dengan atribut keamanan standar (`target="\_blank" rel="noopener noreferrer"`).

\---

## 10\. Kriteria Penerimaan (Black-Box Testing Checklist)

Fitur dinyatakan siap dirilis ke lingkungan produksi Markoslo apabila seluruh skenario pengujian berikut lulus (*Pass*):

| ID Uji | Skenario Pengujian | Hasil yang Diharapkan |
| :---- | :---- | :---- |
| **TC-01** | Admin mengunggah file `Lokasi\_Kampus.csv` valid berisi 10 kampus (termasuk beberapa baris dengan koordinat kosong). | Seluruh 10 baris berhasil tersimpan; kampus dengan koordinat valid tampil sebagai *pin* di peta; kampus tanpa koordinat tetap muncul di tabel daftar tanpa *error* halaman. |
| **TC-02** | Admin mengunggah file `Analisis\_Prodi.csv` yang mengandung 1 baris dengan `jenjang` tidak baku (`S-1`) atau `kode\_kampus` belum terdaftar. | Sistem mendeteksi dan melaporkan nomor baris bermasalah pada layar pratinjau sebelum data disimpan. |
| **TC-03** | Admin mengunggah file `Berita\_Terkini.csv` yang sama dua kali berturut-turut. | Tidak terjadi duplikasi kartu berita di halaman pengguna karena validasi keunikan `url\_berita`. |
| **TC-04** | Kontributor memfilter tabel Prodi dengan kombinasi `Rumpun: SI` \+ `Akreditasi: Unggul`. | Tabel hanya menampilkan baris prodi yang memenuhi kedua kriteria tersebut secara akurat. |
| **TC-05** | Kontributor membuka tab Radar Berita tanpa filter apa pun. | Daftar berita tampil terurut dari `tanggal\_publikasi` paling baru ke paling lama, dan tombol sumber membuka artikel asli di tab baru. |
| **TC-06** | Kontributor (non-admin) mencoba mengakses halaman Panel Admin Intelijen Kompetitor secara langsung lewat URL. | Sistem menolak akses dan tidak menampilkan tombol impor, edit, maupun hapus. |

\---

## 11\. Catatan Tindak Lanjut & Integrasi

Dokumen ini disusun sebagai acuan kontrak fitur sebelum tahap pengembangan kode. Untuk masuk ke tahap implementasi teknis bersama tim developer Markoslo, dibutuhkan 3 konfirmasi lanjutan:

1. Persetujuan koordinator divisi terhadap 3 entitas data dan 5 kategori baku berita.  
2. Pemberian akses *repository* Markoslo (atau penunjukan *developer* pendamping) untuk menyelaraskan komponen UI dengan *design system* Markoslo eksisting.  
3. Penyerahan versi bersih (*cleaned dataset*) dari hasil riset Manus.im sebagai data awal (*seeding*) saat pengujian di lingkungan *staging/production*.