# Cadangan situs ti.unjaya.ac.id

Repositori **privat** ini adalah cadangan (mirror) berkas statis situs Program Studi
S-1 Teknologi Informasi Universitas Jenderal Achmad Yani Yogyakarta,
konsentrasi Keamanan Siber (Hack4Defense).

- Situs kanonik (yang sebenarnya dilayani): <https://ti.unjaya.ac.id>
- Isi di sini adalah salinan docroot apa adanya, untuk pemulihan bila server utama bermasalah.
- Snapshot terakhir: 2026-12-15 (WIB).

## Catatan penyajian lewat GitHub Pages

Berkas HTML memakai tautan root-relative (`href="/..."`). Bila disajikan sebagai
*project site* pada subpath (mis. `https://milisdad.github.io/tiunjaya/`), tautan
tersebut akan menunjuk ke akar domain dan putus (mis. `https://milisdad.github.io/ti-unjaya/`).
Untuk penyajian yang benar di
subpath diperlukan penulisan ulang tautan, atau penyajian pada akar
(user/org site atau custom domain). Sebagai cadangan untuk dipulihkan ke server,
berkas sengaja dibiarkan apa adanya (byte-identical) agar setia dengan docroot asli.

## Pemulihan ke server

Isi repo ini dapat disalin kembali ke docroot `/var/www/ti-maintenance` di server.
