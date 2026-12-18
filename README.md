# Presensi The Gladius 26

Aplikasi ini dibuat untuk mencatat kehadiran dalam rapat mingguan mahasiswa Fakultas Teknik angkatan 2026, Universitas Katolik De La Salle Manado.

## Saat rapat berlangsung

Admin membuka sesi presensi dan menampilkan kode QR di layar. Biarkan jendela QR terbuka karena kodenya berganti setiap 15 detik.

Peserta cukup memindai kode dengan kamera ponsel, memeriksa nama rapat, lalu mengisi nama dan program studi. Formulir berlaku selama 15 menit sejak pemindaian selama sesi masih terbuka. Peserta tidak perlu membuat akun.

**Tunggu konfirmasi dari server.** Waktu kehadiran mengikuti jam server dan ditampilkan dalam WITA. Sistem menolak entri kedua dengan kombinasi nama dan program studi yang sama dalam satu rapat. Perbedaan huruf kapital dan tanda baca diabaikan.

## Rekap kehadiran

Setelah rapat selesai, admin menutup sesi dan bisa mengunduh rekap dalam format CSV. Entri yang dihapus masuk ke arsip dan bisa dipulihkan.

Kode QR yang berganti membatasi waktu penggunaan tautan. Peserta masih bisa meneruskan tautan selama masa berlaku, jadi admin tetap perlu memeriksa kehadiran di ruangan. Gunakan **Ganti QR** jika tautan tersebar.

[Panduan pengelola](docs/DEPLOY.md) · Mikael Kalesaran
