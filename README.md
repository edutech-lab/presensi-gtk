# Presensi Guru & Tenaga Kependidikan

Aplikasi presensi wajah + lokasi untuk SMP Negeri 1 Bandar Lampung. Backend: Supabase (PostgreSQL, Auth, Storage). Hosting: Cloudflare Workers & Pages (situs statis, tanpa proses build).

## Struktur

```text
presensi-gtk/
├── index.html                  # seluruh aplikasi (HTML, CSS, JavaScript)
├── manifest.webmanifest        # PWA: nama, warna, ikon aplikasi
├── sw.js                       # service worker (hanya menyimpan kerangka aplikasi)
├── icons/                      # ikon aplikasi presensi (192, 512, maskable, iOS)
├── assets/                     # gambar kop surat untuk cetak rekap
│   └── suara/                  # rekaman suara presensi: datang-pagi.mp3, terlambat.mp3, presensi-pulang.mp3
├── vercel.json                 # header cache dan keamanan untuk Vercel
├── _headers                    # header keamanan dasar + PWA untuk Cloudflare
├── .gitignore
├── README.md
└── supabase/
    ├── Supabase_Setup.sql      # skema database, fungsi, RLS, bucket storage, data libur nasional (instalasi baru)
    └── Update_v28.sql          # pembaruan untuk database yang sudah terpasang (pengaturan Baca ID wajah)
```

## Pembaruan versi ini: selfie dengan hitung mundur dan konfirmasi

Berlaku saat admin menonaktifkan **Baca ID wajah** (mode selfie). Mode Aktif tidak berubah. Tidak ada perubahan database.

- **Sebelumnya:** foto diambil otomatis sekitar 2 detik setelah kamera hidup tanpa memeriksa ada wajah atau tidak, lalu presensi tersimpan otomatis 3 detik kemudian kecuali pegawai sempat menekan Ulangi foto. Pegawai yang belum menghadap kamera bisa tersimpan dengan foto langit-langit atau lantai.
- **Sekarang:** kamera tetap tampil dengan hitung mundur 3 detik (3, 2, 1) supaya pegawai sempat menghadap kamera, lalu foto diambil dan ditampilkan. Presensi **hanya tersimpan setelah pegawai menekan Simpan presensi**. Tombol **Ulangi foto** mengulang hitung mundur. Foto dibiarkan tanpa ditekan tidak akan tersimpan.
- Lokasi (radius), jam presensi, hari kerja, dan izin tetap diperiksa server. Foto selfie wajib berhasil tersimpan; bila gagal diunggah, presensi ditolak dan pegawai bisa mengulang.
- Teks petunjuk di halaman Presensi, kartu Ketentuan Presensi, dan penjelasan Nonaktif di Pengaturan sudah disesuaikan.
- `sw.js` naik ke `gtk-shell-v18`.

**Yang perlu dilakukan:** unggah ulang `index.html`, `sw.js`, dan `README.md`. Bila alur lama masih muncul di HP, tutup dan buka ulang aplikasi sekali.

## Pembaruan sebelumnya: tampilan Pengaturan modern

Hanya tampilan halaman **Pengaturan** (`index.html`) yang berubah. Tidak ada perubahan database, jadi tidak ada SQL baru yang perlu dijalankan.

- **Verifikasi Wajah:** checkbox lama diganti saklar (toggle) on/off. Penjelasan **Aktif** dan **Nonaktif** kini dipisah menjadi dua kotak berbeda baris; kotak yang sedang dipakai diberi garis biru dan label "Dipakai sekarang", dan berubah langsung saat saklar digeser. Perubahan tetap baru berlaku setelah tombol Simpan Verifikasi ditekan.
- **Tata letak:** setiap bagian menjadi kartu dengan judul, keterangan singkat, dan tombol Simpan di bagian bawah kartu. Di laptop: Profil Sekolah dan Verifikasi Wajah berdampingan; Jam Kerja dibagi dua kolom (tabel jam dan toleransi di kiri, hari kerja dan libur otomatis di kanan); Lokasi Presensi menampilkan peta di kiri dan isian koordinat/radius di kanan. Di HP semua kartu tersusun satu kolom dan tabel jam kerja muat tanpa digeser.
- **Hari kerja** kini berupa tombol pil yang bisa diketuk, dan **Ikuti libur nasional / cuti bersama** memakai saklar. Fungsi dan nilai yang disimpan tidak berubah.
- `sw.js` naik ke `gtk-shell-v17` supaya perangkat pengguna mengambil tampilan baru.

**Yang perlu dilakukan:** unggah ulang `index.html` dan `sw.js` (atau seluruh isi proyek). Bila tampilan lama masih muncul, tutup dan buka ulang aplikasi sekali.

## Pembaruan sebelumnya: suara rekaman dan pengaturan Baca ID wajah (alur selfie di bagian ini sudah digantikan pembaruan di atas)

**Suara presensi.** Setelah presensi berhasil, aplikasi memutar rekaman di `assets/suara/`:

| Kejadian | Berkas |
|---|---|
| Presensi masuk tepat waktu (termasuk status Toleransi) | `datang-pagi.mp3` |
| Presensi masuk terlambat | `terlambat.mp3` |
| Presensi pulang (tepat waktu maupun lebih awal) | `presensi-pulang.mp3` |

Presensi yang gagal tetap memakai nada dan suara bawaan perangkat, karena tidak ada rekaman untuk itu. Bila berkas rekaman gagal dimuat, aplikasi juga kembali ke nada dan suara bawaan. Untuk mengganti suara, timpa berkas dengan nama yang sama (atau ubah daftar `SUARA` di `index.html`). Rekaman ikut disimpan di cache perangkat sehingga bisa diputar tanpa internet.

**Pengaturan Baca ID wajah** (admin: Pengaturan > Verifikasi Wajah Saat Presensi).

- **Aktif (bawaan, sama seperti sebelumnya):** presensi mencocokkan wajah dengan data wajah yang sudah didaftarkan pegawai.
- **Nonaktif:** pegawai tidak perlu mendaftarkan wajah. Kamera menghitung mundur 3 detik lalu mengambil selfie; presensi tersimpan setelah pegawai menekan Simpan presensi (ada tombol Ulangi foto). Model pengenalan wajah tidak diunduh, jadi lebih ringan di HP berkamera kurang jelas.
- Di kedua mode, lokasi (radius), jam presensi, hari kerja, dan izin tetap diperiksa server. Di mode nonaktif, foto selfie wajib berhasil tersimpan; bila gagal diunggah, presensi ditolak.
- Mode nonaktif tidak bisa membedakan orang yang berfoto. Foto selfie tersimpan di Supabase Storage (bucket `gtk-foto`) sebagai bukti bila perlu diperiksa.
- Perubahan pengaturan berlaku pada pegawai saat halaman Presensi dibuka berikutnya.

**Yang perlu dilakukan:**

1. Database yang sudah terpasang: jalankan seluruh isi `supabase/Update_v28.sql` di Supabase > SQL Editor > Run (aman diulang; data tidak berubah). Instalasi baru cukup menjalankan `Supabase_Setup.sql`.
2. Unggah ulang seluruh isi proyek, termasuk folder `assets/suara/`.
3. Perubahan lain: `sw.js` naik ke `gtk-shell-v16` (kini v17); foto presensi kini mempertahankan rasio kamera (sebelumnya selalu dipaksa 4:3).

## Pembaruan sebelumnya: penyesuaian tampilan HP

Berlaku hanya di layar HP (lebar 640 px ke bawah); tampilan laptop dan tablet tidak berubah.

- **Beranda:** tiga baris Disiplin, Integritas, Tanggung Jawab di banner disembunyikan agar banner tidak terlalu tinggi. Kartu Terlambat disembunyikan sehingga kartu Izin/Sakit/DL naik ke samping kartu Hadir. Kartu grafik kehadiran 7 hari dan kartu Aktivitas Terbaru juga disembunyikan.
- **Izin / Sakit / DL:** kolom Dicatat oleh disembunyikan.
- **Beranda (pegawai):** kartu Profil Singkat dipindah ke atas kartu Rekap Bulan Ini.
- **Izin / Sakit / DL:** tabel dipadatkan (font dan jarak lebih kecil, tanggal boleh turun baris) sehingga pas di layar HP tanpa digeser. Di tampilan admin, nama pegawai pindah ke bawah/atas Keterangan karena kolom Nama disembunyikan.
- **Bar atas (semua halaman):** nama sekolah dan tahun ajaran dipisah menjadi dua baris rapi (nama sekolah di atas, tahun ajaran di bawahnya).
- **Beranda (pegawai):** label kartu "Hadir Bulan Ini" dipersingkat menjadi "Hadir" agar tidak turun baris.
- Perbaikan: kelas CSS legenda kalender yang bentrok dengan keterangan diagram lingkaran di Beranda sudah dipisah.
- `sw.js` naik ke `gtk-shell-v14`. Tidak ada perubahan database.

## Pembaruan sebelumnya: lebih ringan saat dibuka

- Pustaka berat tidak lagi dimuat saat aplikasi dibuka. **Chart.js** dimuat saat Beranda tampil, **xlsx** (Excel) saat halaman Data Pegawai atau Rekap dibuka, dan **Leaflet** (peta) saat Presensi atau Pengaturan dibuka. Halaman login tidak lagi menunggu keempat pustaka diunduh; hanya supabase-js yang dimuat di latar belakang.
- CSS Leaflet tidak lagi menahan tampilan awal. Ditambah `preconnect` ke CDN agar sambungan lebih cepat.
- Gambar kop surat (dua PNG yang sebelumnya tertanam di HTML, sekitar 50 KB) dipindah ke folder `assets/`. Ukuran `index.html` turun dari 205 KB menjadi 160 KB.
- Model pengenalan wajah sudah diunduh di latar belakang setelah pegawai login (tidak diubah). Unduhan pertama di perangkat baru tetap besar; berikutnya diambil dari cache.
- `vercel.json` baru: header cache untuk `sw.js` dan `index.html` agar pembaruan cepat sampai ke HP, serta header keamanan dasar. File `_headers` hanya dipakai Cloudflare dan tidak berpengaruh di Vercel (dibiarkan).
- Di Vercel: Framework Preset **Other**, Build Command kosong, Output Directory kosong (root).
- `sw.js` naik ke `gtk-shell-v11`. Tidak ada perubahan database; tidak perlu menjalankan ulang SQL untuk pembaruan ini.

## Pembaruan sebelumnya: libur nasional otomatis

- Kalender Libur kini terisi otomatis dengan **libur nasional dan cuti bersama resmi tahun 2026 dan 2027** (sumber: SKB 3 Menteri No. 1497/2025, 2/2025, 5/2025 untuk 2026 dan No. 1205/2026, 3/2026, 2/2026 untuk 2027). Admin tidak perlu lagi menginput libur nasional.
- Hari libur nasional dan cuti bersama otomatis menjadi **bukan hari kerja**: presensi ditutup, rekap tidak menghitung Alpa, dan izin/sakit/dinas luar tidak mencatat hari itu. Beranda dan halaman Presensi menampilkan nama hari liburnya.
- Warna kalender: merah = libur nasional, kuning = cuti bersama, biru = libur sekolah (input admin), merah muda = bukan hari kerja. Libur nasional/cuti bersama bersifat hanya baca; admin tetap bisa menambah dan menghapus **libur sekolah** (libur semester, dan sebagainya). Bila tanggalnya sama, libur sekolah didahulukan.
- Pengaturan > Jam Kerja & Hari Kerja: dua kotak centang **Ikuti libur nasional** dan **Ikuti cuti bersama** (bawaan: keduanya dicentang). Hapus centang cuti bersama bila sekolah tetap masuk pada hari cuti bersama.
- **Catatan:** pengaturan ini juga berlaku untuk tanggal yang sudah lewat. Hari libur nasional 2026 yang sebelumnya terhitung Alpa karena belum diinput kini tidak dihitung lagi. Data presensi dan izin yang sudah tersimpan tidak diubah.
- **Wajib:** jalankan ulang seluruh `supabase/Supabase_Setup.sql` di Supabase SQL Editor (aman diulang, data tidak hilang). Tanpa itu, tabel `libur_nasional` belum ada dan kalender tidak akan terisi.
- `sw.js` naik ke `gtk-shell-v10`.

### Libur nasional otomatis: yang tetap perlu dilakukan

Data libur disimpan di tabel `libur_nasional` pada Supabase, bukan diambil dari internet, sehingga selalu sesuai SKB resmi. Dua hal yang tetap perlu diperhatikan:

1. **Tahun berikutnya (2028 dan seterusnya):** setelah SKB 3 Menteri tahun tersebut terbit (biasanya September tahun sebelumnya), tambahkan datanya sekali setahun lewat SQL Editor dengan pola berikut, lalu kalender dan rekap langsung mengikuti. Sebelum datanya ada, kalender tahun itu menampilkan catatan bahwa data libur nasional belum tersedia.

   ```sql
   set search_path to gtk, public;
   insert into libur_nasional(tanggal,keterangan,jenis,sumber) values
     ('2028-01-01','Tahun Baru 2028 Masehi','Libur Nasional','SKB 3 Menteri ...'),
     ('2028-01-14','Contoh Cuti Bersama','Cuti Bersama','SKB 3 Menteri ...')
   on conflict (tanggal) do update set keterangan=excluded.keterangan, jenis=excluded.jenis, sumber=excluded.sumber;
   ```

2. **Perubahan tanggal hari raya:** SKB menyebut tanggal Idul Fitri dan Idul Adha ditetapkan dengan Keputusan Menteri Agama, sehingga bisa bergeser. Bila berubah, hapus tanggal lama dengan `delete from libur_nasional where tanggal = '2027-03-10';` lalu masukkan tanggal baru dengan pola di atas.

## Pembaruan sebelumnya: toleransi terlambat

- Toleransi terlambat: presensi masuk setelah jam masuk sampai batas toleransi berstatus **Toleransi** (bukan Tepat Waktu) dan tidak dihitung terlambat (bawaan 10 menit; contoh jam masuk 07.00: 07.05 dan 07.10 = Toleransi, 07.11 = Terlambat). Diatur admin di Pengaturan > Jam Kerja & Hari Kerja > Toleransi terlambat (menit), rentang 0 - 60, isi 0 untuk tanpa toleransi. Berlaku juga pada koreksi presensi oleh admin. Menit terlambat 0 untuk status Toleransi; untuk Terlambat dihitung dari jam masuk. Pada dashboard dan rekap, status Toleransi masuk hitungan Tepat Waktu (tidak terlambat). Dashboard tidak menampilkan info toleransi. Data presensi yang sudah tersimpan tidak diubah.
- **Wajib:** jalankan ulang seluruh `supabase/Supabase_Setup.sql` di Supabase SQL Editor (aman diulang, data tidak hilang). Tanpa itu, server belum menerapkan toleransi.
- `sw.js` naik ke `gtk-shell-v8`.

## Konfigurasi

Buka `index.html`, cari blok `KONFIGURASI APLIKASI`:

| Konstanta | Isi |
|---|---|
| `IS_PREVIEW` | `false` untuk produksi |
| `SUPABASE_URL` | Project Settings > API > Project URL |
| `SUPABASE_ANON_KEY` | Publishable / anon key (aman di browser; jangan pernah pakai `service_role`) |
| `ADMIN_EMAIL` | Email akun admin di Supabase Authentication |

Karena situs ini statis tanpa build, nilai tersebut diisi langsung di `index.html`, bukan lewat Environment Variables Vercel.

## Pemasangan Supabase (sekali saja)

1. Buat proyek di Supabase.
2. SQL Editor: jalankan seluruh isi `supabase/Supabase_Setup.sql`.
3. Authentication > Users: buat akun admin dengan email yang sama seperti `ADMIN_EMAIL`.
4. Isi `SUPABASE_URL` dan `SUPABASE_ANON_KEY` di `index.html`.

## Deploy ke Cloudflare (Workers & Pages)

1. Unggah ke GitHub (`git add . && git commit -m "Tombol Kembali & layar penuh" && git push`).
2. Cloudflare Pages: Framework preset **None**, Build command kosong, Build output directory `/` (root).
   Cloudflare Workers (static assets): arahkan direktori aset ke root proyek ini.
3. Pembaruan berikutnya: `git push`, Cloudflare otomatis deploy ulang.
4. Setelah deploy, buka aplikasi di HP, hapus aplikasi terpasang lama bila tampilan belum berubah, lalu pasang ulang.

Kamera dan GPS hanya berfungsi lewat HTTPS (domain Cloudflare sudah HTTPS).

## Pengujian setelah deploy

- Buka menu Presensi di HP: kamera menyala sendiri, izinkan akses kamera dan lokasi.
- Pindah menu, lalu kembali: kamera mati di menu lain dan menyala lagi di Presensi.
- Pasang ke layar utama, buka dari ikon (layar penuh), pindah beberapa menu, lalu tekan Kembali HP: kembali ke menu sebelumnya, bukan keluar aplikasi. Di Beranda, tekan Kembali dua kali untuk keluar.
- Di iPhone (layar penuh), pastikan header dan navigasi bawah tidak tertutup notch atau bilah bawah.
- Daftarkan wajah (pegawai baru), lalu lakukan presensi masuk dan pulang.

## Catatan PWA

- Presensi tetap membutuhkan internet. Service worker hanya menyimpan halaman, manifest, dan ikon; data presensi, wajah, login, dan permintaan ke Supabase tidak disimpan.
- Setelah memperbarui `index.html`, ubah `VER` di `sw.js` (mis. `gtk-shell-v2`) agar cache perangkat lama diganti. Halaman tetap diambil dari jaringan lebih dulu.
- Ajakan instal hanya muncul lewat HTTPS dan di browser yang mendukung (Chrome/Edge Android). Jika sudah terpasang, banner tidak tampil.

## Catatan

- Ambang kecocokan wajah di database tetap 0,55 (jarak Euclidean). Pegawai yang wajahnya sudah terdaftar tidak perlu mendaftar ulang.
- Halaman diberi `noindex` agar tidak muncul di mesin pencari.

## Catatan pembaruan: jenis Cuti
- Jenis izin bertambah: **Cuti Tahunan, Cuti Melahirkan, Cuti Ibadah Haji** (dihitung sebagai Izin di rekap dan dashboard, bukan Alpa).
- **Wajib** jalankan ulang seluruh `supabase/Supabase_Setup.sql` di Supabase SQL Editor (aman diulang, data tidak hilang) agar database menerima jenis baru.
- Jumlah data per halaman tabel: default **100** (pilihan 50/100/150/200/Semua).
