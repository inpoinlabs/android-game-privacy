# Generator Kebijakan Privasi Game Android

Generator Inpoin Labs membuat draf kebijakan per game dalam bahasa Indonesia, Inggris, atau dwibahasa. Buka [index.html](index.html) di browser untuk memakai form. Generator berjalan di browser tanpa server, akun, atau pelacak.

## Membuat kebijakan

1. Isi nama game, nama developer, email privasi, dan tanggal berlaku. Nama paket bersifat opsional.
2. Isi praktik data sesuai perilaku game dan seluruh SDK-nya, termasuk data yang hanya diproses di perangkat. Jelaskan pengamanan, masa simpan, dan penghapusan. Jika game memungkinkan pembuatan akun, isi langkah penghapusan di dalam game dan URL tempat pemain dapat mengajukan permintaan dari luar game.
3. Tinjau hasilnya dan klik **Unduh HTML**. Cocokkan isi kebijakan dengan deklarasi **Data safety** dan perilaku build yang akan dirilis.

## Menerbitkan halaman

1. Publikasikan repo ini menggunakan **Settings › Pages › Deploy from a branch** dengan cabang **main** dan folder **/(root)**. GitHub Free mendukung Pages dari repo publik.
2. Tambahkan file hasil unduhan ke folder **policies/**. Contohnya `policies/traffic-jam-puzzle.html`. Simpan nama file yang sama saat mengubah kebijakan agar tautan tetap berlaku.
3. Buka `https://USERNAME.github.io/NAMA-REPO/policies/traffic-jam-puzzle.html` tanpa login. Setelah halaman tersedia, masukkan URL itu di Play Console dan tampilkan tautan kebijakan, atau teksnya, dari dalam game.

Jika akun dapat dibuat dari game, masukkan juga URL publik untuk permintaan penghapusan akun pada kolom tersendiri di Play Console.

- [Persyaratan kebijakan privasi Google Play](https://support.google.com/googleplay/android-developer/answer/10144311)
- [Persyaratan penghapusan akun Google Play](https://support.google.com/googleplay/android-developer/answer/13327111)
- [Pengaturan sumber publikasi GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
