# Master IG Story daridekat

Template editable **1080 × 1920 px**, mengikuti [standar desain daridekat](../DESIGN-STANDARD.md).

## Cara pakai

1. Di halaman utama repositori, klik **Code → Download ZIP**.
2. Ekstrak ZIP. Buka folder `docs/daridekat/master/`.
3. Buka **daridekat-story-master.html** dengan Chrome atau Edge. Biarkan folder **assets/** di sebelah file HTML; jangan mengunduh HTML saja.
4. Ganti **judul**, **ringkasan**, lalu pilih **ilustrasi** PNG/JPG/WebP.
5. Isi **kredit visual** sesuai sumbernya.
6. Klik **Unduh PNG · 1080 × 1920**. Tambahkan stiker tautan ke artikel yang benar di Instagram.

Template bekerja offline, tanpa server, font web, atau akun tambahan. Aset logo resmi dibagi menjadi tiga berkas data JavaScript dalam folder assets agar unggahan melalui konektor tetap utuh. Tidak ada kode pelacakan atau unggahan gambar ke server.

## Posisi identitas dikunci

| Aset | X | Y | Lebar | Tinggi |
| --- | ---: | ---: | ---: | ---: |
| Wordmark daridekat | 90 | 172 | 360 | 120 |
| Ikon d arang | 846 | 160 | 144 | 144 |

Tidak ada kontrol seret, rotasi, ukuran, atau penggantian logo. Impor proyek hanya mengganti isi dan ilustrasi. Aset PNG asli tidak digambar ulang. Penguncian melindungi penggunaan sehari-hari; seseorang yang sengaja mengedit kode sumber tetap dapat mengubahnya.

## Proyek dan SVG

- **Simpan proyek**: menyimpan teks, URL sumber, kredit, dan ilustrasi dalam JSON.
- **Buka proyek**: melanjutkan isi dari JSON, tanpa mengubah posisi logo.
- **Unduh SVG**: mengekspor komposisi beserta kedua logo yang tertanam menjadi satu SVG. Bisa dipakai sebagai master kosong dengan placeholder ilustrasi. Layer logo dan latar ditandai terkunci untuk Inkscape; aplikasi lain mungkin mengabaikan penanda ini. Gunakan editor HTML untuk penguncian yang konsisten.
- **Unduh PNG**: aktif setelah ilustrasi dan kredit terisi, serta semua teks muat dalam zona standar.
- **Panduan area**: hanya terlihat di editor, tidak ikut diekspor.

Simpan proyek sebelum menutup tab. Tidak ada penyimpanan otomatis. JSON dapat memuat gambar yang dipilih; bagikan hanya bila memang boleh dibagikan.

## Tata letak

Font master menggunakan **Georgia & Arial**, fallback yang diizinkan standar. Judul maksimal 3 baris pada 80–88 px; ringkasan maksimal 3 baris. Teks terlalu panjang ditolak, bukan dipotong diam-diam. Pemenggalan dapat sedikit berbeda jika font tersebut tidak tersedia di perangkat.

Ilustrasi tampil utuh (`contain`) dalam zona **Y 950–1450**. Pilih gambar mendatar yang cocok untuk bidang **1080 × 500 px**, tanpa teks dan logo. Posisi ilustrasi tidak mengubah koordinat identitas.

Placeholder bertuliskan **GANTI ILUSTRASI** hanya menunjukkan slot, bukan ilustrasi AI atau peta data. Tulis **Ilustrasi AI · OpenAI** hanya jika ilustrasi memang dibuat dengan OpenAI. Untuk foto gunakan kredit pemilik/sumber yang benar.

## Sumber aset

- [Wordmark resmi versi 2](https://daridekat.wordpress.com/wp-content/uploads/2026/12/daridekat-wordmark-v2.png)
- [Ikon d arang resmi versi 2](https://daridekat.wordpress.com/wp-content/uploads/2026/12/daridekat-icon-d-dark-v2.png)

Kedua logo sebelumnya dibuat dengan OpenAI dan disetujui pemilik daridekat. Data PNG sumber disalin utuh ke paket; template tidak bergantung pada server WordPress.

## Validasi

Sintaks JavaScript, struktur SVG, kesamaan byte PNG logo, koordinat identitas saat teks diubah dan proyek diimpor, penolakan judul panjang, escaping teks, dan penghilangan panduan dari ekspor diperiksa melalui pengujian kode lokal. Pengujian pemenggalan memakai ukuran teks simulasi; hasil font nyata serta klik ekspor PNG belum dapat diuji di browser sesi pembuatan karena browser tidak dapat mengakses server lokal. Periksa satu hasil ekspor pada perangkat Anda sebelum publikasi.

Versi master: **1.0**. Tidak mengubah blog atau dokumen standar versi 1.0.
