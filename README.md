# SECOND BRAIN

Aplikasi Android offline-first untuk catatan, pengetahuan, file, foto, video, audio, tugas, dan peta pikiran.

## Cara membuat APK melalui GitHub

1. Buat repository GitHub baru, misalnya `second-brain`.
2. Ekstrak ZIP ini di komputer.
3. Upload seluruh isi folder `second-brain` ke root repository (termasuk folder `.github`).
4. Buka tab **Actions** di repository.
5. Pilih workflow **Build SECOND BRAIN APK** lalu klik **Run workflow**.
6. Tunggu sampai proses selesai berstatus hijau.
7. Buka hasil workflow, bagian **Artifacts**, lalu unduh `SECOND-BRAIN-debug-apk`.
8. Ekstrak artifact ZIP dan instal `app-debug.apk` di HP Android.

## Catatan versi awal

- Fitur inti bekerja secara lokal/offline setelah aplikasi terpasang.
- Catatan, pengetahuan, tugas, dan relasi Brain Map disimpan di IndexedDB.
- File dan media disimpan sebagai Blob di database lokal aplikasi.
- Backup manual menghasilkan file `.sbrain` yang dapat dipindahkan.
- PIN adalah pengunci aplikasi lokal. Ini bukan pengganti enkripsi menyeluruh perangkat.
- Reminder memakai notifikasi lokal Android bila izin diberikan; pada browser preview, dukungan notifikasi dapat berbeda.
- Fitur Brain Map pada versi ini berupa hubungan topik yang dapat dikelola sebagai daftar.
- Impor file besar bergantung pada ruang kosong perangkat dan batas memori Android.

## Privasi dan backup

Data disimpan di ruang aplikasi pada perangkat. Jika aplikasi dihapus atau data aplikasi Android dibersihkan, data lokal dapat hilang. Buat backup `.sbrain` secara berkala dan simpan di lokasi aman.
