# daridekat — Standar desain Instagram Story

Versi: 1.0  
Status: standar produksi berdasarkan konsep Story yang disetujui pemilik daridekat.  
Ruang lingkup: Instagram Story statis; bukan perubahan pada layout blog.  
Situs: [daridekat.wordpress.com](https://daridekat.wordpress.com/).

## 1. Arah visual

Jurnal personal yang mengajak orang mengamati kota, peta, dan perjalanan dari dekat. Nuansanya hangat, tenang, dan editorial: kertas krem, tipografi serif, ilustrasi monokrom, serta aksen emas yang sedikit.

Acuan visual adalah Story pengenalan versi kedua, `daridekat-story-intro-v2-with-icon.png`: wordmark di kiri atas, ikon d di kanan atas, judul besar, ilustrasi jalan yang menyatu dengan peta, lalu ajakan membaca dan alamat blog.

Koordinat di bawah adalah master produksi yang menormalkan konsep tersebut agar konsisten pada materi berikutnya; bukan klaim pengukuran piksel persis dari PNG generatif sebelumnya.

## 2. Kanvas dan area kerja

- Kanvas master: **1080 × 1920 px**, rasio **9:16**.
- Ekspor: PNG, profil warna sRGB.
- Titik asal koordinat: pojok kiri atas. X ke kanan, Y ke bawah.
- Margin isi kiri dan kanan: **90 px**; lebar kolom isi **900 px**.
- Area isi penting: **Y 150–1700 px**. Ilustrasi dan tekstur boleh melewati area ini.
- Area aman ini adalah patokan internal. Periksa pratinjau Instagram sebelum unggah karena antarmuka dan stiker dapat menutupi gambar.
- Jika dibuat pada resolusi lain dengan rasio yang sama, skalakan semua ukuran secara proporsional. Jangan menggeser logo untuk menyesuaikan isi.

## 3. Baris identitas — DIKUNCI

**Wordmark selalu di kiri, ikon d selalu di kanan. Keduanya harus hadir pada setiap Story daridekat, termasuk slide lanjutan.**

| Elemen | X | Y | Lebar | Tinggi | Aturan |
| --- | ---: | ---: | ---: | ---: | --- |
| Wordmark daridekat | 90 | 172 | 360 | 120 | Gunakan PNG transparan resmi; fit contain |
| Ikon d | 846 | 160 | 144 | 144 | Gunakan PNG arang resmi; persegi, tanpa potong |
| Ruang baris identitas | 90 | 150 | 900 | 170 | Hanya untuk kedua logo; tanpa judul atau ilustrasi ramai |

Kedua kotak aset memiliki pusat vertikal yang sama, **Y 232 px**. Tepi kanan ikon berada pada **X 990 px**, tepat pada margin kanan.

- Kunci layer identitas pada master sebelum memasukkan materi.
- Pertahankan ukuran, urutan, dan koordinat yang sama pada seluruh seri.
- Jangan mengganti ikon d dengan huruf hasil ketikan.
- Jangan mengetik ulang atau menggambar ulang wordmark.
- Jangan meminta generator gambar membuat ulang kedua logo pada setiap desain. Buat ilustrasi terpisah, kemudian pasang aset logo resmi sebagai layer tetap.
- Jangan menambahkan bayangan, efek timbul, bingkai dekoratif, atau motif jendela.
- Jangan memanjangkan garis emas di bawah wordmark; gunakan garis yang sudah menjadi bagian aset.
- Warna emas pada titik i, titik ikon d, dan goresan bawah tetap dipertahankan.
- Jangan memakai ikon d sebagai watermark besar di tengah gambar.

### Aset logo resmi

Gunakan salinan PNG yang sama dalam semua perangkat desain. Tautan sumber saat standar dibuat:

- [Wordmark transparan versi 2](https://daridekat.wordpress.com/wp-content/uploads/2026/12/daridekat-wordmark-v2.png)
- [Ikon d arang versi 2](https://daridekat.wordpress.com/wp-content/uploads/2026/12/daridekat-icon-d-dark-v2.png)

Wordmark sumber berukuran 2172 × 724 px; ikon sumber 1254 × 1254 px. Simpan salinan lokal aset ini bersama berkas kerja agar tidak bergantung pada URL WordPress.

## 4. Palet

| Peran | Warna | Pemakaian |
| --- | --- | --- |
| Krem kertas | `#F7F5EE` | Latar utama |
| Hitam arang | `#242622` | Judul, teks, garis ilustrasi |
| Emas kusam | `#B28A42` | Titik, goresan, penanda atau rute |
| Abu hangat | `#706D65` | Kredit dan informasi pendukung |

Aset logo mempunyai warna bawaan; jangan mewarnai ulang PNG agar sesuai dengan nilai tabel. Tekstur kertas boleh halus, tetapi tidak boleh mengurangi keterbacaan. Hindari latar hitam penuh, gradasi mencolok, dan penambahan warna terang pada template ini.

## 5. Tipografi

Logo selalu berupa aset resmi, bukan teks font.

Pilihan font produksi untuk mendekati karakter konsep: **Source Serif 4** untuk judul dan ajakan, serta **Inter** untuk teks pendukung. Ini rekomendasi font kerja, bukan identifikasi font yang dipakai generator pada PNG acuan. Fallback jika font tidak tersedia: Georgia dan Arial; setelah dipilih untuk satu seri, gunakan konsisten.

| Elemen | Ukuran master | Gaya |
| --- | --- | --- |
| Label rubrik | 24 px; line-height 34 px | Sans medium, kapital, letter-spacing 4 px |
| Judul utama | 88 px; line-height 98 px | Serif semibold; maksimum 3 baris |
| Ringkasan | 38 px; line-height 52 px | Sans regular; maksimum 3 baris |
| Ajakan membaca | 56 px; line-height 66 px | Serif semibold; 1–2 baris |
| Alamat blog | 34 px; line-height 46 px | Sans regular |
| Kredit ilustrasi/foto | 24 px; line-height 34 px | Sans regular atau italic |

Teks rata kiri. Jangan justify. Jangan mengecilkan seluruh desain saat judul panjang: ringkas judul atau atur pemenggalan baris, lalu cek maknanya tetap sesuai sumber. Penyesuaian judul dalam rentang **80–88 px** boleh dilakukan tanpa memindahkan baris identitas.

## 6. Susunan isi

| Zona | Area vertikal master | Isi |
| --- | --- | --- |
| Identitas tetap | Y 150–320 | Wordmark + ikon d |
| Label rubrik | Y 350–390 | Contoh: SAMBIL BERJALAN |
| Judul | Y 420–730 | Satu gagasan utama |
| Ringkasan | Y 760–930 | Pengantar pendek, maksimal sekitar 25 kata |
| Ilustrasi | Y 950–1450 | Satu adegan utama; boleh menyatu ke tepi kanvas |
| Ajakan + alamat | Y 1470–1635 | Ajakan membaca dan URL |
| Kredit | Y 1660–1700 | Sumber visual, singkat dan terbaca |

Area adalah batas kerja, bukan kewajiban mengisi semuanya. Ilustrasi dapat mulai lebih tinggi melalui ruang kosong, selama tidak mengganggu teks. Untuk judul pendek, pertahankan posisi awal judul dan baris identitas; jangan merapatkan seluruh isi ke atas.

Jika memakai stiker tautan, sediakan ruang kosong pada bagian bawah area ilustrasi, sekitar **Y 1350–1450**. Sesuaikan ilustrasi atau pendekkan ringkasan untuk memberi ruang; jangan menutup teks dan kredit. Stiker adalah elemen interaktif yang ditambahkan di Instagram, bukan tombol palsu di PNG.

## 7. Bahasa dan isi

- Satu Story menyampaikan satu gagasan. Gunakan seri beberapa Story jika diperlukan.
- Bahasa Indonesia personal, sederhana, reflektif, dan santai.
- Pakai pengamatan konkret dari tulisan: tempat, kegiatan, pertanyaan, atau temuan yang memang disebutkan sumber.
- Ringkasan boleh diparafrasekan, tetapi jangan menciptakan temuan, angka, kutipan, atau pengalaman pribadi.
- Kutipan langsung harus akurat dan sumbernya jelas. Jangan memberi tanda kutip pada parafrasa.
- Untuk materi dari situs lain milik penulis, sebutkan nama situs dan arahkan ke sumber yang benar. Jangan mengganti alamat sumber dengan daridekat jika artikelnya belum dimuat di daridekat.
- Untuk liputan eksternal, bedakan peran penulis, narasumber, dan pihak yang meliput.
- URL pada PNG adalah petunjuk visual. Tambahkan stiker tautan ke halaman artikel yang sesuai saat unggah.

### Teks pengenalan yang disetujui

- Label: **SAMBIL BERJALAN**
- Judul: **Belajar dari kota, peta, dan perjalanan.**
- Ringkasan: **Cerita, pengamatan, dan hal-hal yang masih saya pelajari.**
- Ajakan: **Mari melihat lebih dekat.**
- Alamat: **daridekat.wordpress.com**
- Kredit pada desain berilustrasi AI: **Ilustrasi AI · OpenAI**

## 8. Ilustrasi, foto, dan motif

Ilustrasi utama: sketsa tinta atau pensil monokrom yang terasa seperti catatan perjalanan. Contoh konsep yang disetujui: jalan kampung dengan rumah beratap genteng, pohon, dan orang berjalan; bagian jalan beralih halus menjadi garis peta.

- Gunakan satu adegan utama, bukan kolase banyak objek.
- Motif peta harus mendukung konteks; garis emas dapat menjadi rute pengamatan dengan satu atau dua titik.
- Motif peta dekoratif tidak boleh disajikan sebagai peta riset atau data nyata.
- Jaga ruang tenang di belakang judul, kedua logo, dan ajakan.
- Jangan memakai ikon gedung, pin lokasi, atau motif jendela secara acak.
- Foto asli boleh digunakan jika relevan, hak pemakaian jelas, dan sumbernya dicantumkan. Monokrom menjaga konsistensi seri.
- Jangan mengklaim ilustrasi AI sebagai dokumentasi lokasi atau orang yang sebenarnya.
- Cantumkan **Ilustrasi AI · OpenAI** hanya untuk visual yang dibuat dengan OpenAI. Jika alat atau sumber berbeda, tulis kredit yang benar.
- Untuk foto: gunakan format **Foto: [nama pemilik/sumber]** dan simpan tautan sumber dalam catatan produksi.
- Untuk visual campuran: jelaskan bagian AI dan bagian foto secara jujur, tanpa memberi kesan seluruh visual merupakan foto asli.

## 9. Cara produksi yang menjaga konsistensi

1. Duplikasi master Story 1080 × 1920 px.
2. Pastikan layer wordmark dan ikon d sudah terkunci pada koordinat bagian 3.
3. Masukkan sumber tulisan dan catat URL lengkapnya.
4. Tulis label, judul, ringkasan, dan ajakan; pastikan sesuai isi sumber.
5. Buat atau pilih ilustrasi tanpa logo dan tanpa teks.
6. Pasang ilustrasi di bawah layer teks dan identitas.
7. Tambahkan kredit sumber visual.
8. Periksa seluruh seri berdampingan pada skala 100%: kedua logo harus tetap pada posisi yang sama.
9. Ekspor PNG, cek pada layar HP dan pratinjau Instagram.
10. Tambahkan stiker tautan ke URL sumber yang benar ketika unggah.

### Prompt dasar untuk ilustrasi saja

> Ilustrasi editorial tinta dan pensil monokrom untuk jurnal personal daridekat. Subjek: [adegan yang relevan dengan tulisan]. Latar krem hangat #F7F5EE, garis hitam arang, satu goresan rute emas kusam #B28A42 yang halus. Satu adegan tenang dengan ruang kosong untuk teks pada bagian atas. Motif peta dapat menyatu halus dengan adegan jika sesuai konteks. Bukan dokumentasi kejadian nyata dan bukan peta data. Tanpa tulisan, tanpa logo, tanpa watermark, tanpa bingkai perangkat.

Prompt ini tidak menggantikan master layout. **Logo dan teks dipasang setelah ilustrasi selesai**, agar posisi serta ejaan stabil.

## 10. Pemeriksaan sebelum unggah

- [ ] Wordmark daridekat dan ikon d sama-sama ada.
- [ ] Posisi dan ukuran keduanya sesuai tabel; tidak berubah antar-slide.
- [ ] Kedua logo memakai aset resmi, tidak digenerasi ulang atau diketik ulang.
- [ ] Judul dan ringkasan terbaca pada HP tanpa memperbesar gambar.
- [ ] Satu gagasan utama dan satu ajakan jelas.
- [ ] Tidak ada teks atau kredit tertutup antarmuka/stiker.
- [ ] Ilustrasi, foto, dan klaim isi sesuai sumber.
- [ ] Kredit visual benar; tidak menyebut AI bila visualnya foto asli.
- [ ] URL dan stiker tautan menuju sumber yang benar.
- [ ] PNG 9:16, tidak terpotong dan tidak meregang.

## 11. Nama berkas dan perubahan standar

Format ekspor: `daridekat-story-[topik]-[01]-v1.png`.  
Contoh: `daridekat-story-pengenalan-01-v1.png`.

Simpan bersama berkas kerja: URL sumber, ringkasan final, kredit visual, dan prompt ilustrasi jika memakai AI. Hindari mencantumkan data pribadi atau path komputer lokal di dokumen publik.

Perubahan isi tidak mengubah standar. Perubahan posisi logo, palet, atau font utama harus diputuskan sebagai revisi standar dan ditulis pada riwayat di bawah.

| Versi | Perubahan |
| --- | --- |
| 1.0 | Menetapkan konsep editorial krem–arang–emas dan posisi tetap wordmark kiri / ikon d kanan berdasarkan Story yang disetujui. |
