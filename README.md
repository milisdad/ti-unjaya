# ti.unjaya.ac.id

Situs resmi Program Studi Sarjana (S-1) Teknologi Informasi, Universitas Jenderal
Achmad Yani Yogyakarta (Unjaya), konsentrasi Keamanan Siber dengan tagline
**Hack4Defense**.

- Situs: <https://ti.unjaya.ac.id>
- Akreditasi: Baik (BAN-PT), SK No. 1426/SK/BAN-PT/Ak/S/IV/2023, berlaku
  18 April 2023 sampai 18 April 2028
  ([sertifikat](https://ti.unjaya.ac.id/assets/akreditasi/sertifikat-akreditasi-ban-pt-ti-unjaya-2023.pdf)).

## Penyajian

Repo ini melayani langsung situs produksi melalui **GitHub Pages** dengan custom
domain `ti.unjaya.ac.id` (lihat berkas `CNAME`); record A domain mengarah ke IP
GitHub Pages dan HTTPS dipaksa. Isi repo adalah berkas statis docroot (HTML, CSS,
aset, dan dokumen). Setiap push ke `main` memicu pembangunan ulang Pages.

## Struktur

- `index.html`, `en/` — beranda (Indonesia) dan versi Inggris
- `keamanan-siber/`, `kurikulum/`, `tugas-akhir/`, `peneliti/`, `sertifikasi/` — halaman inti
- `forensik-digital/`, `ethical-hacking/` — halaman topik
- `berita/` — kabar kegiatan dan prestasi prodi
- `buku/`, `buku-panduan-dasar-forensik-digital/` — publikasi buku
- `assets/` — CSS, gambar, dan dokumen (termasuk sertifikat akreditasi)
- `sitemap.xml`, `robots.txt`, `llms.txt`, `llms-full.txt` — berkas untuk mesin pencari dan mesin AI
- `404.html`, `CNAME` — penanganan 404 dan custom domain

## Kontribusi

Ajukan perubahan lewat Pull Request ke `main`, bukan menyunting `main` secara
langsung. Administrator mengevaluasi lalu menggabungkan; setelah merge, GitHub
Pages membangun ulang situs otomatis. Data (nama, gelar, statistik, tanggal, dan
klaim lain) harus dapat diverifikasi dari sumber resmi.

## Hak cipta

Konten adalah milik Program Studi Teknologi Informasi Unjaya. Kutipan dari media
disertai atribusi sumber.
