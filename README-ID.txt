MYPROJECTOOK - PROJECT ANDROID JAVA

Isi:
- app/src/main: source code Java, XML layout, warna dan drawable.
- .github/workflows/build-apk.yml: otomatis membangun APK melalui GitHub Actions.

CARA BUILD TANPA KOMPUTER (HP ANDROID):
1. Ekstrak ZIP ini di HP.
2. Buat akun atau masuk ke GitHub melalui browser.
3. Buat repository baru bernama MyProjectOok.
4. Unggah isi folder project ini ke repository (bukan folder ZIP-nya).
5. Buka tab Actions pada repository.
6. Pilih "Build MyProjectOok APK", lalu tekan "Run workflow".
7. Tunggu sampai workflow selesai dengan tanda centang hijau.
8. Buka hasil run, cari bagian Artifacts, lalu unduh MyProjectOok-debug-apk.
9. Ekstrak hasil unduhan dan pasang app-debug.apk. Android mungkin meminta izin instalasi aplikasi dari sumber tersebut.

Catatan:
- Ini adalah project/source code, BUKAN file APK yang sudah jadi.
- Build membutuhkan koneksi internet dan akun GitHub.
- APK debug cocok untuk uji coba pribadi; belum ditandatangani sebagai rilis Play Store.
- Aplikasi saat ini berupa dashboard awal dengan tombol aksi contoh, belum terhubung ke server atau penyimpanan proyek.
