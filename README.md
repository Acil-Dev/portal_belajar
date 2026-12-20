🌐 1. Akses Online (Production / Live)
Siswa maupun penguji dapat langsung mengakses aplikasi yang sudah ter-deploy secara online tanpa perlu mengunduh atau menginstal file apa pun di perangkat.
URL Portal Belajar: https://portalbelajarsma.vercel.app
Dukungan PWA (Progressive Web App): Karena dijalankan lewat protokol https://, fitur PWA seperti Service Worker (sw.js). Offline Mode, dan opsi Install App ke layar utama ponsel/laptop dapat berfungsi 100% secara optimal.

💻 2. Akses Lokal (Development / Offline)
Jika Anda ingin mengembangkan, mengedit kode, atau menguji perubahan secara langsung di komputer lokal, proyek ini bisa dijalankan secara lokal dengan langkah-langkah berikut:

⚠️ Catatan Penting
Jangan membuka file index.html dengan cara klik ganda (double-click) langsung dari File Explorer (protokol file:///), karena browser akan memblokir pendaftaran Service Worker (sw.js). Gunakan Local Web Server agar protokol bertukar menjadi http://localhost.

Cara Jalankan di Lokal:
Menggunakan Extension Live Server (VS Code - Direkomendasikan):
1.Buka folder portal-belajar/ di Visual Studio Code
2.Pastikan ekstensi Live Server sudah terpasang
3.Klik kanan pada file index.html, lalu pilih "Open with Live Server"
4.Web akan otomatis terbuka di browser pada alamat [http://127.0.0.1:5500](http://127.0.0.1:5500)

Menggunakan Node.js / Python Server (Opsional):
1.Jika menggunakan Python: Jalankan perintah python -m http.server 8000 di terminal folder proyek, lalu buka http://localhost:8000 pada browser.

👨‍💻 Pengembang
Developer: acil_dev
Role: Full-stack Frontend Developer & UI/UX Designer
Dibuat dengan semangat untuk membantu kemajuan pendidikan siswa SMA di Indonesia! 🇮🇩
