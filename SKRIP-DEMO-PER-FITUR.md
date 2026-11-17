# Skrip demo BinBank per fitur

Demo dipecah per fitur MVP (F1 sampai F14), bukan satu alur cerita. Tiap fitur berdiri sendiri: punya peran, data yang perlu ada, langkah, narasi, dan hal yang dibuktikan. Urutan bisa diubah, dan tiap fitur bisa direkam terpisah.

## Ringkasan

| No | Fitur | Peran | Durasi |
| --- | --- | --- | --- |
| F1 | Login dan otorisasi berbasis peran | Semua | 0:40 |
| F2 | Manajemen akun pengguna | Admin, Petugas | 1:00 |
| F3 | Jenis sampah dan harga | Admin, Nasabah | 0:50 |
| F4 | Pencatatan setoran | Petugas | 1:00 |
| F5 | Saldo otomatis (buku besar) | Petugas | 0:30 |
| F6 | Cek saldo dan riwayat | Nasabah, Petugas | 0:40 |
| F7 | Pengajuan penarikan | Nasabah | 0:50 |
| F8 | Persetujuan dan penolakan penarikan | Petugas | 0:50 |
| F9 | Laporan setoran | Admin | 0:40 |
| F10 | Pembatalan setoran | Admin | 0:50 |
| F11 | Penonaktifan jenis sampah dan akun | Admin | 0:40 |
| F12 | Rekap penarikan dan saldo seluruh nasabah | Admin | 0:30 |
| F13 | Filter riwayat setoran | Petugas | 0:30 |
| F14 | Konfirmasi dana diserahkan | Petugas | 0:30 |
| | **Total** | | **±10:00** |

Bila harus di bawah 10 menit bersama bagian lain, pilih fitur inti dulu: F1, F3, F4, F5, F6, F7, F8, F10, F9.

## Data yang disiapkan sebelum merekam

Karena tiap fitur direkam terpisah, siapkan data sekaligus di awal (database demo yang bersih, tanpa data uji Postman):

| Data | Isi | Dipakai di |
| --- | --- | --- |
| Admin RW | Sudah ganti password | F2, F3, F9–F12 |
| Petugas Dani | Sudah ganti password | F2, F4, F5, F8, F13, F14 |
| Petugas Rina | Sudah ganti password | F2 (reset password), F11 |
| Nasabah Sari Wulandari | Saldo ±Rp 40.000, beberapa setoran dan satu penarikan selesai | F6, F7 |
| Nasabah Budi Santoso | Saldo cukup, punya 2 pengajuan MENUNGGU | F8 |
| Nasabah Joko | Punya 1 pengajuan DISETUJUI | F14 |
| Jenis sampah | Kardus Rp 2.000, Botol Plastik Rp 3.000, Kaleng Rp 5.000, Koran Rp 1.500 (dengan kategori dan gambar) | F3, F4, F11 |
| Setoran salah input | Setoran Kardus 10 kg milik Sari (sengaja salah) | F10 |
| Setoran bulan ini | Beberapa setoran berbagai jenis dan tanggal, termasuk dari 2–3 nasabah berbeda | F9, F13 |

Teknis: satu jendela samaran per peran, tampilan ponsel (390 px) untuk fitur nasabah, zoom 110–125%, gladi sekali untuk mencocokkan label tombol.

## F1. Login dan otorisasi berbasis peran

**Peran:** semua. **Data:** akun Admin RW dan Dani.

Langkah:
1. Halaman login → isi email benar, password salah → Masuk → pesan galat.
2. Isi email yang tidak terdaftar → Masuk → pesan galat yang sama.
3. Login sebagai Dani → masuk ke Beranda Petugas.
4. Ketik manual alamat `/admin/laporan` di peramban → halaman "Tidak ada akses".

> "Setiap pengguna masuk dengan akunnya sendiri. Kalau email atau password salah, pesannya sama, jadi orang lain tidak bisa menebak email mana yang terdaftar. Setelah masuk, tiap peran langsung diarahkan ke berandanya. Petugas yang mencoba membuka halaman laporan admin akan ditolak."

Dibuktikan: pesan gagal login seragam, beranda sesuai peran, akses dibatasi per peran.

## F2. Manajemen akun pengguna

**Peran:** admin, lalu petugas. **Data:** Rina.

Langkah:
1. Admin → Kelola → Pengguna → ketik nama di kotak cari, pilih saringan peran Petugas.
2. Buat akun baru → pilih peran Petugas → isi nama, email, password awal (tekan Buat otomatis) → Buat akun → password tampil sekali.
3. Kembali ke Pengguna → baris Rina → Reset password → Buat otomatis → Atur password sementara → password tampil sekali.
4. *Opsional:* petugas Dani → Daftarkan nasabah baru → isi data → simpan.
5. *Opsional:* login dengan akun baru → diarahkan ke halaman ganti password wajib.

> "Admin mengelola semua akun: mencari, menyaring menurut peran dan status, membuat akun petugas atau admin, dan mereset password yang lupa. Password awal dan password sementara hanya tampil sekali, dan pemiliknya wajib menggantinya saat pertama masuk. Petugas juga bisa mendaftarkan nasabah baru langsung di lokasi."

Dibuktikan: pembuatan akun per peran, reset password, wajib ganti password awal.

## F3. Manajemen jenis sampah dan harga

**Peran:** admin, lalu nasabah. **Data:** jenis sampah awal.

Langkah:
1. Admin → Kelola → Jenis sampah → tunjukkan daftar (gambar, kategori, harga, status).
2. Tambah jenis sampah → isi "Kardus" (nama yang sudah ada) → galat nama sudah dipakai.
3. Ganti nama menjadi "Besi Tua", pilih kategori, harga Rp 4.000 → Simpan → baris baru tersorot.
4. Ubah pada Kardus → harga Rp 2.000 menjadi Rp 2.500 → Simpan.
5. Nasabah (ponsel) → menu Harga → harga Kardus sudah Rp 2.500.

> "Admin menambah dan mengubah jenis sampah beserta harga per kilogram. Nama tidak boleh kembar, dan harga harus lebih dari nol. Perubahan harga hanya berlaku untuk setoran berikutnya; setoran lama tetap memakai harga saat dicatat. Nasabah dan petugas melihat daftar harga yang sama."

Dibuktikan: tambah dan ubah harga, validasi nama kembar, harga terlihat oleh nasabah.

## F4. Pencatatan setoran

**Peran:** petugas Dani. **Data:** nasabah Sari, jenis sampah.

Langkah:
1. Catat Setoran → pilih nasabah Sari.
2. Baris 1: Kardus, 4 kg → subtotal muncul.
3. Tambah jenis lain → baris 2: Botol Plastik, 2,5 kg → total terhitung.
4. *Opsional:* isi berat 0 pada satu baris → galat.
5. Periksa setoran → layar konfirmasi hanya-baca.
6. Simpan setoran → layar setoran tersimpan.

> "Petugas memilih nasabah, lalu mengisi jenis dan berat sampah. Satu setoran bisa berisi beberapa jenis. Nilai dihitung otomatis dari harga terbaru, jadi petugas tidak menghitung dengan tangan. Sebelum disimpan ada layar pemeriksaan, karena setoran yang tersimpan tidak bisa diubah petugas. Tanggal setoran diisi otomatis oleh server."

Dibuktikan: setoran beberapa jenis, perhitungan otomatis, validasi berat, konfirmasi sebelum simpan.

## F5. Akumulasi saldo otomatis (buku besar)

**Peran:** petugas Dani. **Data:** lanjutan dari F4, atau nasabah yang baru saja menyetor.

Langkah:
1. Di layar setoran tersimpan, tunjukkan baris "Saldo baru".
2. Buka profil nasabah → riwayat mutasi → entri terbaru bertipe masuk dengan saldo setelahnya.

> "Begitu setoran disimpan, saldo nasabah bertambah otomatis. Setiap perubahan saldo tercatat sebagai satu entri di buku besar, lengkap dengan saldo setelahnya. Buku besar ini hanya bisa ditambah, tidak bisa diubah atau dihapus, sehingga saldo selalu bisa ditelusuri asal-usulnya."

Dibuktikan: saldo bertambah otomatis, setiap mutasi tercatat.

## F6. Cek saldo dan riwayat transaksi

**Peran:** nasabah Sari (ponsel), lalu petugas. **Data:** Sari dengan beberapa setoran dan penarikan.

Langkah:
1. Login Sari → Beranda: saldo dan mutasi terbaru.
2. Riwayat → daftar setoran dan penarikan → buka satu setoran → rincian per jenis, berat, harga.
3. *Opsional:* petugas → Nasabah → cari "Sari" → profil → saldo dan riwayat yang sama.

> "Nasabah bisa melihat saldo dan riwayatnya sendiri kapan saja, tanpa buku tabungan. Setiap setoran bisa dibuka untuk memeriksa hitungannya. Nasabah hanya bisa melihat datanya sendiri. Petugas dan admin juga bisa melihat saldo dan riwayat nasabah tertentu saat melayani di lokasi."

Dibuktikan: saldo dan riwayat untuk nasabah, rincian setoran, akses petugas ke data nasabah.

## F7. Pengajuan penarikan saldo

**Peran:** nasabah Sari (ponsel). **Data:** Sari dengan saldo ±Rp 40.000.

Langkah:
1. Tarik Saldo → tunjukkan saldo tersedia.
2. Isi nominal lebih besar dari saldo tersedia → galat.
3. Pilih E-wallet, isi Rp 15.000, kosongkan nomor e-wallet → galat.
4. Isi nama dan nomor e-wallet → kirim.
5. Pengajuan saya → pengajuan berstatus MENUNGGU; saldo tersedia berkurang, saldo belum.

> "Nasabah mengajukan penarikan tunai atau ke e-wallet. Untuk e-wallet, nama dan nomornya wajib diisi. Pengajuan tidak boleh melebihi saldo tersedia, yaitu saldo dikurangi pengajuan yang masih menunggu. Saldo belum berkurang sampai pengajuan disetujui, dan statusnya bisa dipantau di halaman Pengajuan saya."

Dibuktikan: pengajuan tunai atau e-wallet, validasi saldo tersedia dan data e-wallet, pemantauan status.

## F8. Persetujuan dan penolakan penarikan

**Peran:** petugas Dani. **Data:** Budi dengan 2 pengajuan MENUNGGU.

Langkah:
1. Penarikan → tab MENUNGGU (jumlah di tiap tab terlihat).
2. Pengajuan Budi pertama → Setujui → dialog menampilkan saldo sekarang dan sesudah → konfirmasi → pindah ke tab DISETUJUI.
3. Pengajuan Budi kedua → Tolak → kosongkan alasan → tombol tidak bisa dipakai → isi alasan → konfirmasi → pindah ke tab DITOLAK dengan alasannya.

> "Petugas atau admin memproses antrean pengajuan. Saat menyetujui, terlihat dampaknya ke saldo nasabah, dan saldo didebit bersamaan dengan pencatatan di buku besar. Penolakan wajib disertai alasan, yang nanti terbaca oleh nasabah."

Dibuktikan: setujui dengan debit saldo, tolak dengan alasan wajib, antrean per status.

## F9. Laporan dan rekap setoran

**Peran:** admin. **Data:** setoran bulan ini dari beberapa jenis.

Langkah:
1. Laporan → tab Setoran → periode bawaan bulan berjalan.
2. Tunjukkan tabel per jenis sampah: berat (kg), nilai (Rp), total bergaris ganda.
3. Ubah periode ke rentang lain → Tampilkan laporan.
4. *Opsional:* isi tanggal mulai setelah tanggal akhir → galat.

> "Admin melihat rekap setoran per jenis sampah untuk periode tertentu, dalam kilogram dan rupiah. Setoran yang dibatalkan tidak dihitung, dan nilainya memakai harga saat setoran dicatat. Periode dihitung per hari penuh waktu WIB."

Dibuktikan: rekap per jenis dan periode, validasi rentang tanggal.

## F10. Pembatalan setoran

**Peran:** admin. **Data:** setoran Kardus 10 kg milik Sari (salah input).

Langkah:
1. Setoran → buka setoran Kardus 10 kg milik Sari.
2. Batalkan setoran → dialog menampilkan nasabah, total, saldo sekarang dan sesudah.
3. Kosongkan alasan → galat.
4. Isi alasan "Salah input berat, seharusnya 1 kg" → konfirmasi.
5. Rincian setoran kini DIBATALKAN dengan alasan, pelaku, dan waktu.
6. *Opsional:* profil Sari → riwayat → entri pembalik (keluar) dari pembatalan.

> "Setoran yang salah input hanya bisa dibatalkan admin, dengan alasan wajib. Dialog menunjukkan dampaknya ke saldo nasabah. Setoran tidak dihapus: statusnya menjadi dibatalkan, dan buku besar mencatat entri pembalik. Kalau saldo nasabah sudah telanjur ditarik sehingga tidak cukup, pembatalan ditolak supaya saldo tidak pernah negatif."

Dibuktikan: pembatalan dengan alasan, entri pembalik di buku besar, perlindungan saldo negatif.

## F11. Penonaktifan jenis sampah dan akun

**Peran:** admin. **Data:** jenis Koran, akun Rina.

Langkah:
1. Kelola → Jenis sampah → menu aksi pada Koran → Nonaktifkan → status NONAKTIF, baris pindah ke bawah.
2. *Opsional:* petugas → Catat Setoran → Koran tidak muncul di pilihan jenis.
3. Kelola → Pengguna → menu aksi pada Rina → Nonaktifkan → dialog menjelaskan akibatnya → konfirmasi.
4. *Opsional:* login sebagai Rina → ditolak.
5. Aktifkan kembali keduanya lewat menu aksi yang sama.

> "Jenis sampah dan akun yang tidak dipakai lagi dinonaktifkan, bukan dihapus, sehingga data transaksi lamanya tetap utuh. Jenis nonaktif tidak bisa dipilih untuk setoran baru, dan akun nonaktif tidak bisa masuk. Keduanya bisa diaktifkan kembali kapan saja."

Dibuktikan: nonaktifkan dan aktifkan kembali jenis sampah dan akun, data lama tetap ada.

## F12. Rekap penarikan dan saldo seluruh nasabah

**Peran:** admin. **Data:** pengajuan dengan berbagai status.

Langkah:
1. Laporan → tab Penarikan dan saldo → tabel per status (jumlah dan total nominal).
2. Tunjukkan baris Total saldo seluruh nasabah.
3. Beranda admin → tekan baris Total saldo seluruh nasabah → membuka tab yang sama.

> "Admin melihat rekap penarikan per status untuk satu periode, dan total saldo seluruh nasabah, yaitu jumlah yang menjadi kewajiban bank sampah kepada warga. Ringkasan yang sama juga tampil di beranda admin."

Dibuktikan: rekap penarikan per status, total saldo seluruh nasabah.

## F13. Filter riwayat setoran

**Peran:** petugas atau admin. **Data:** setoran dari beberapa nasabah dan tanggal.

Langkah:
1. Setoran → daftar semua setoran (setoran dibatalkan tampil dicoret).
2. Isi rentang tanggal dan nama nasabah → Terapkan filter → daftar menyempit.
3. Hapus filter → daftar kembali lengkap.

> "Petugas dan admin bisa menyaring daftar setoran menurut rentang tanggal dan nasabah, untuk menemukan setoran tertentu dengan cepat. Setoran yang dibatalkan tetap tampil dengan tanda coret supaya riwayatnya utuh."

Dibuktikan: filter tanggal dan nasabah, setoran dibatalkan tetap terlihat.

## F14. Konfirmasi dana diserahkan

**Peran:** petugas, lalu nasabah. **Data:** pengajuan Joko berstatus DISETUJUI.

Langkah:
1. Penarikan → tab DISETUJUI → pengajuan Joko → Tandai selesai → konfirmasi → pindah ke tab SELESAI dengan pelaku dan waktu.
2. *Opsional:* nasabah Joko → Pengajuan saya → status SELESAI.

> "Persetujuan dan penyerahan dana dipisah menjadi dua langkah. Setelah uang benar-benar diserahkan atau ditransfer, petugas menandai pengajuan selesai, sehingga jelas mana yang sudah dicairkan dan siapa yang menyerahkannya."

Dibuktikan: alur dua langkah setujui lalu selesai, pencatatan pelaku dan waktu.
