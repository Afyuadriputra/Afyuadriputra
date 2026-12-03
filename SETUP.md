# Instalasi profil GitHub

1. Buka repository profil publik `Afyuadriputra/Afyuadriputra`.
2. Salin `README.md`, folder `assets/` dan folder tersembunyi `.github/` ke root repository. Commit dan push ke default branch. Dua GIF lokal akan tampil setelah commit.
3. Buka tab **Actions** → **Generate contribution snake** → **Run workflow**. Pastikan Actions diizinkan dan workflow memiliki izin tulis (permissions: contents: write; kebijakan repository/organisasi dapat membatasi izin).
4. Setelah sukses, pastikan branch `output` berisi dua SVG. Edit README: hapus pembuka komentar `<!-- After running ...` dan penutup `-->` tepat di sekitar blok `<picture>` snake; biarkan blok `<p>` dan `<picture>` tetap utuh. Commit perubahan. Snake akan diperbarui setiap hari.

Logo, typing SVG, capsule, statistik dan GIF bebek berasal dari layanan eksternal; ketersediaannya tergantung layanan tersebut. Kedua GIF lokal merupakan ilustrasi konsep, bukan rekaman sistem yang sebenarnya. Workflow belum dijalankan di repository Anda.
