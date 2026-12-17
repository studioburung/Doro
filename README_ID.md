# MERPATI KOLONG PRO — Android Starter v0.2

## Fitur yang sudah ditambahkan pada sumber v0.2
- Data induk merpati dengan nomor ring sebagai identitas unik.
- Daftar merpati dan halaman profil dasar.
- Input catatan latihan per individu: jarak, lokasi, skor kecepatan, tenaga, stabilitas, mental, konsistensi, mencok, dan catatan.
- Riwayat latihan pada profil.
- Mesin hitung indeks performa berbobot (tersedia sebagai fungsi kode).
- Struktur database untuk foto, kesehatan, pakan, suplemen, pasangan, breeding, silsilah, dan kompetisi.

## Menjalankan
1. Ekstrak ZIP.
2. Buka folder proyek di Android Studio.
3. Gunakan JDK 17.
4. Lakukan Gradle Sync.
5. Jalankan pada emulator atau perangkat Android API 26+.

## Catatan penting
- Ini adalah kode sumber starter, bukan APK yang sudah diuji.
- Foto utama/album dan formulir kesehatan, pakan, suplemen, breeding, serta grafik belum diaktifkan pada antarmuka v0.2; tabel database dasarnya sudah disiapkan.
- Database memakai fallback destructive migration untuk memudahkan prototipe. Jangan gunakan untuk data produksi: perubahan skema dapat menghapus database lokal. Sebelum rilis, buat migrasi Room dan aktifkan ekspor skema.
- Validasi ring ayah/ibu dan pasangan, pencegahan silsilah siklik, backup/restore, serta pengarsipan harus diselesaikan sebelum penggunaan serius.
- Nilai 1–10 adalah penilaian internal untuk membandingkan catatan, bukan diagnosis atau prediksi ilmiah. Bandingkan burung pada kondisi latihan yang serupa dan jangan memberi skor jika data tidak cukup.
- Untuk foto lokal, implementasikan Photo Picker dan salin file ke direktori privat aplikasi agar tetap tersedia setelah aplikasi ditutup.
