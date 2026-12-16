# Photobooth Koran

Photobooth di browser: 4 jepretan dengan hitung mundur, filter warna, stiker yang menempel di wajah, lalu dua hasil cetak:

1. **Strip foto berwarna** untuk printer biasa.
2. **Koran mini hitam-putih** untuk printer thermal 58 mm atau 80 mm, lengkap dengan judul berita, artikel, kutipan, prakiraan cuaca, dan iklan baris yang diacak.

Semua diproses di komputer sendiri. Tidak ada akun, tidak ada foto yang dikirim ke internet. Library dan model deteksi wajah (MediaPipe) sudah disimpan di folder ini, jadi aplikasi jalan tanpa koneksi internet.

## Cara menjalankan

Butuh [Node.js](https://nodejs.org) (sudah terpasang di komputer ini).

- Cara cepat: klik dua kali `mulai.bat`. Browser terbuka di `http://localhost:5182`.
- Cara manual, dari folder ini:

```powershell
node server.js
```

Lalu buka `http://localhost:5182` di Chrome atau Edge dan izinkan akses kamera.

Halaman harus dibuka lewat `localhost`, bukan dengan klik dua kali `index.html`, karena browser hanya mengizinkan kamera di alamat itu. Untuk mengganti port: `$env:PORT=8080; node server.js`.

## Cara pakai

1. Pilih **filter** dan **stiker wajah** di panel kanan. Stiker mengikuti posisi dan kemiringan wajah, sampai 4 orang sekaligus.
2. Pilih lama hitung mundur, lalu tekan **Mulai foto**. Kamera mengambil 4 foto berurutan.
3. Di layar hasil ada dua tab:
   - **Strip foto berwarna**: pilih bingkai, ubah tulisan di bawah, lalu **Unduh PNG** atau **Cetak**.
   - **Koran mini**: pilih lebar kertas, ketik judul sendiri atau tekan **Acak kata-kata**, atur tata letak dan olah hitam-putih, lalu **Unduh PNG** atau **Cetak**.
4. **Foto ulang** untuk mengulang dari awal.

Tanpa kamera: tekan **Gambar uji** (wajah kartun buatan) atau **Unggah foto** (sampai 4 foto). Alamat `http://localhost:5182/?uji` langsung memakai gambar uji.

## Scan wajah 3D

Di layar foto, tekan **Scan wajah 3D**. Wajah di depan kamera dipindai (ada animasi garis scan), lalu muncul sebagai model 3D bertekstur foto yang berputar. Bisa beberapa wajah sekaligus.

- **Tampilan**: Foto (tekstur asli), Hologram (jaring kawat biru), Patung (bentuk polos dengan pencahayaan).
- **Putar otomatis**, atau seret gambar untuk memutar sendiri dan gulir roda mouse untuk memperbesar.
- **Ikuti kamera langsung**: model 3D ikut bergerak dan berekspresi mengikuti wajah di kamera.
- **Simpan PNG** menyimpan tampilan saat itu. **Scan ulang** mengambil wajah baru.

Model dibuat dari 478 titik wajah MediaPipe, jadi yang terbentuk adalah bagian depan wajah seperti topeng, bukan kepala utuh: satu kamera tidak melihat sisi samping dan belakang kepala. Filter dan stiker tidak ikut ke model 3D.

## Masuk dunia 3D

Tekan **Masuk dunia 3D** di layar foto (atau di layar scan wajah 3D). Wajah dipindai, lalu Anda masuk ke taman 3D sebagai karakter yang memakai wajah Anda sendiri.

- **Jalan**: W A S D atau tombol panah. **Lari**: Shift. **Lompat**: Spasi. Di layar sentuh ada tombol arah di pojok kiri bawah.
- **Kamera**: seret layar untuk memutar, gulir untuk mendekat atau menjauh. Tombol **Lihat wajahku** memindahkan kamera ke depan karakter.
- Wajah hasil scan juga dipakai oleh warga yang berkeliaran, patung kepala raksasa di alun-alun, dan bulan di langit. Kalau ada beberapa orang di depan kamera, orang pertama jadi pemain dan yang lain jadi warga.
- Ada 12 bintang tersebar di taman untuk dikumpulkan.

Fitur ini berdiri sendiri: alur foto, strip, dan koran tidak berubah.

## Mengirim ke WhatsApp

Di kedua tab hasil ada bagian **Kirim ke WhatsApp**.

- **Kirim ke WhatsApp**: gambar disalin ke papan klip, lalu obrolan WhatsApp dibuka di tab baru. Di obrolan itu tekan **Ctrl+V** lalu kirim. Isi nomor tujuan (contoh `0812…`, otomatis diubah ke `62812…`) supaya langsung masuk ke obrolan nomor itu, atau kosongkan untuk memilih kontak sendiri di WhatsApp Web.
- **Bagikan…**: membuka lembar bagikan bawaan perangkat. Praktis di HP atau tablet: pilih WhatsApp dari daftar.

WhatsApp tidak menerima gambar lewat tautan, jadi langkah tempel (Ctrl+V) memang harus dilakukan sendiri. Komputer photobooth perlu sudah masuk ke WhatsApp Web atau punya aplikasi WhatsApp Desktop. Gambar hanya dikirim oleh WhatsApp Anda sendiri; aplikasi ini tidak mengunggahnya ke mana pun.

## Mencetak strip di printer biasa

Pilih ukuran kertas di tab strip, lalu tekan **Cetak**:

| Pilihan | Hasil |
|---|---|
| Kertas foto 4R (10×15 cm) | 2 strip berdampingan, tinggal dipotong di tengah |
| Kertas strip 5×15 cm | 1 strip memenuhi kertas |
| A4 | 1 strip ukuran asli (5×15 cm) di pojok kiri atas |

Di dialog cetak browser: pilih ukuran kertas yang sama, **Margin: Tidak ada**, **Skala: 100%**, dan matikan "Header dan footer".

## Mengatur printer thermal

Cara utama memakai dialog cetak browser, jadi jalan di printer thermal apa pun yang sudah terpasang di Windows.

1. Pasang driver printer sampai printer muncul di **Settings > Bluetooth & devices > Printers & scanners**. Printer murah tanpa driver biasanya bisa memakai driver "Generic / Text Only" atau driver POS-58 / POS-80 dari penjualnya.
2. Di aplikasi, pilih lebar **58 mm** atau **80 mm** sesuai kertas, lalu tekan **Cetak**.
3. Di dialog cetak:
   - **Printer**: printer thermal Anda.
   - **Ukuran kertas**: 58 mm atau 80 mm. Kalau ada pilihan panjang, pilih yang paling panjang atau "roll". Panjang yang dibutuhkan tertulis di bawah pengatur kontras (contoh: 48 × 173 mm).
   - **Margin**: Tidak ada. **Skala**: 100% (jangan "Sesuaikan dengan halaman").
   - Matikan "Header dan footer".
4. Kalau hasil terpotong di kanan, driver memakai area cetak lebih sempit: turunkan skala ke 90–95%.
5. Kalau foto terlalu gelap atau terlalu pucat, geser **Kecerahan** dan **Kontras**, atau ganti metode dithering. Printer thermal cenderung mencetak lebih gelap dari layar, jadi nilai awal kecerahan sudah dinaikkan sedikit.

Ukuran gambar: 58 mm memakai 384 titik (area cetak 48 mm), 80 mm memakai 576 titik (area cetak 72 mm), keduanya 8 titik per mm (203 dpi). Gambar sudah hitam-putih murni, jadi driver tidak perlu mengolahnya lagi.

Alternatif: **Unduh PNG** lalu cetak dari aplikasi bawaan printer (banyak printer Bluetooth punya aplikasi HP sendiri).

### Cetak langsung ESC/POS (eksperimental)

Di bawah tombol cetak ada bagian **Cetak langsung ESC/POS**. Ini mengirim gambar langsung ke printer dengan perintah ESC/POS, tanpa dialog cetak. Hanya di Chrome/Edge, dan **belum pernah diuji di printer fisik**.

- **Lewat Serial/Bluetooth**: untuk printer yang muncul sebagai port COM (termasuk Bluetooth yang sudah dipasangkan). Pilih baud sesuai printer; yang umum 9600 atau 115200.
- **Lewat USB**: di Windows biasanya gagal selama printer masih memakai driver printer biasa, karena browser hanya bisa membuka perangkat USB yang memakai driver WinUSB.

Kalau printer diam atau mencetak karakter acak, pakai tombol **Cetak** biasa.

## Yang sudah diverifikasi

Diuji di browser dengan gambar uji (wajah kartun, gradasi abu-abu, batang warna):

- Halaman termuat tanpa galat; MediaPipe dan model wajah termuat dari file lokal.
- Alur 4 jepretan, hitung mundur, pratinjau kecil, layar hasil, dan foto ulang.
- Filter warna dan stiker. Stiker diuji lewat dua jalur: titik wajah buatan dari gambar uji, dan deteksi MediaPipe sungguhan yang ternyata mengenali wajah kartun, termasuk 2–3 wajah dalam satu gambar dan kepala miring.
- Strip 600×1800 piksel dengan semua bingkai, tulisan, dan tanggal.
- Koran 58 mm (384 titik) dan 80 mm (576 titik), dua tata letak, empat metode dithering. Diperiksa per piksel: seluruh gambar hitam atau putih murni, tanpa abu-abu.
- Aturan halaman cetak yang dihasilkan (contoh `@page { size: 58mm 179mm; margin: 0 }`, gambar selebar 48 mm).
- Data ESC/POS: panjang byte dan jumlah titik hitam cocok dengan gambar.

## Yang belum diverifikasi

- **Kamera sungguhan**: pengujian tidak punya akses kamera. Pratinjau langsung, efek cermin, dan kecepatan deteksi wajah pada video belum dicoba.
- **Stiker pada wajah manusia asli**: baru terbukti pada wajah kartun.
- **Printer fisik, baik biasa maupun thermal**: dialog cetak tidak dibuka saat pengujian. Apakah ukuran kertas khusus dihormati bergantung pada driver printer.
- **Cetak langsung ESC/POS**: hanya format datanya yang diperiksa, belum pernah dikirim ke printer.
- **Unggah foto** dan **Unduh PNG**: memakai jalur kode yang sama dengan yang diuji, tetapi tombolnya sendiri belum diklik saat pengujian.
- **Kirim ke WhatsApp** dan **Bagikan**: hanya perapian nomor dan pemuatan halaman yang diperiksa. Tombolnya belum diklik saat pengujian, jadi penyalinan gambar dan pembukaan obrolan belum dicoba.
- **Scan wajah 3D**: sudah diuji dengan gambar uji (1 dan 2 wajah kartun, tiga mode tampilan, putaran), tetapi belum dengan wajah manusia asli. Mode "Ikuti kamera langsung", seret untuk memutar, dan Simpan PNG belum dicoba.
- **Dunia 3D**: jalan, lompat, tabrakan dengan patung dan batas taman, pengumpulan 12 bintang, dan keluar dari dunia sudah diuji dengan gambar uji. Belum dicoba: wajah manusia asli (warna kulit kepala diambil dari foto, hasilnya bisa meleset), seret kamera dengan mouse, tombol arah di layar, dan kelancaran di komputer yang lambat.
- Browser selain Chromium (Firefox, Safari).

## Isi folder

| Berkas | Isi |
|---|---|
| `index.html`, `css/style.css` | Tampilan |
| `js/app.js` | Alur utama: kamera, sesi foto, hasil, cetak |
| `js/stickers.js` | Stiker wajah (digambar dengan canvas, tanpa file gambar) |
| `js/strip.js` | Strip foto berwarna dan bingkai |
| `js/newspaper.js` | Tata letak koran mini |
| `js/dither.js` | Pengubah foto ke hitam-putih 1-bit |
| `js/captions.js` | Bank judul, artikel, kutipan, cuaca, iklan. Tambah kalimat sendiri di sini |
| `js/escpos.js` | Cetak langsung ESC/POS (eksperimental) |
| `js/testimages.js` | Gambar uji |
| `js/wajah3d.js` | Scan wajah menjadi model 3D |
| `js/dunia3d.js` | Dunia 3D yang dijelajahi dengan karakter berwajah hasil scan |
| `vendor/three/` | Library three.js 0.170 (lisensi MIT) |
| `vendor/mediapipe/`, `models/` | Library MediaPipe Tasks Vision 0.10.14 dan model Face Landmarker (lisensi Apache 2.0) |
| `server.js`, `mulai.bat` | Server lokal |
