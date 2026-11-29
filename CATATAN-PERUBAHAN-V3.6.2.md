# YMOR V3.6.2 – Perbaikan kembali dari semua filter Beranda

## Masalah yang diperbaiki
Tombol untuk kembali ke seluruh Beranda sebelumnya ditempatkan setelah rak Speed Dial. Pada respons hasil filter tertentu, rak Speed Dial tidak ada sehingga tombol tersebut ikut hilang. Akibatnya pengguna tampak terkunci di hasil filter seperti Senang, Bersantai, Sedih, Energi, dan pilihan lainnya.

## Perubahan
- Tombol **Semua** sekarang ditampilkan di header Beranda yang selalu ada ketika `selectedChip` aktif.
- Baris header menampilkan nama chip yang sedang dipilih, tanpa mengunci perbaikan ke nama chip tertentu.
- Saat chip dipilih atau dibatalkan, daftar otomatis digulir ke posisi paling atas.
- Tombol Back Android tetap membatalkan filter dengan `toggleChip(null)`.
- Shelf chip suasana di bawah Speed Dial hanya ditampilkan pada feed utama supaya tidak membuat tombol reset ganda pada feed filter.
- Sumber musik, API/resolver, antrean, dan pemrosesan audio tidak diubah.

## File yang diubah
`Ymor/androidApp/src/main/kotlin/com/metrolist/android/ui/screens/HomeScreen.kt`

## Upload GitHub
Ganti file `Ymor-Android-Project.zip` di root repository dengan ZIP source dari paket ini. Pertahankan workflow `.github/workflows/build-apk.yml` lama yang sudah benar, atau gunakan `build-apk.yml` dari paket ini bila perlu. Setelah commit, jalankan GitHub Actions.

## Verifikasi
Paket ZIP diuji dengan pemeriksaan CRC dan pengecekan keberadaan perubahan pada source. Kompilasi Gradle belum dijalankan di lingkungan ini; keberhasilan APK harus dikonfirmasi lewat GitHub Actions.
