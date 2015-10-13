**Web Server**

Install Xampp edisi terbaru.
https://www.apachefriends.org/index.html

**Composer**

Composer merupakan PHP package management, seperti apt-get di Linux. Menginstall Composer membutuhkan jaringan tanpa proxy. Download dan install Composer, sekarang.

**PHP Environtment for CMD**

Tambahkan path binary php.exe ke system environtment. Tahu kan maksudnya? Maksudnya adalah agar php.exe bisa diakses dari directory mana saat menggunakan Command Prompt (CMD). Path PHP-nya adalah PHP yang ada di C:\xampp\bin\php\php5.5.12. Untuk rincian langkah-langkahnya, silakan googling di yahoo bila perlu. Keywordnya adalah cara menambahkan path environtment windows.

**Git**

Install core VCS Git.

**TortoiseGit**

Install aplikasi GUI Git: TortoiseGit

**Clone Repository**

Copy link repository project (yang berupa: https://github.com/bilfash/monstaff.git). Klik kanan di dalam folder C:\xampp\htdocs > Pilih Git Clone > Ok > Ok. Masukkan username & password jika diminta oleh TortoiseGit saat proses cloning repository ini.

Config Laravel

Ada beberapa file yang harus di-config ulang agar sesuai dengan setting computer Anda. Berikut rincian file-file config-nya, path relatif ke root project (C:\xampp\htdocs\monstaff):

Installasi Vendor Laravel

Semua library yang digunakan Laravel terdapat di folder /vendor. Namun, folder ini tidak disertakan direpositori sehingga harus diunduh. Daftar apa saja yang harus diunduh ada di file /composer.json. Cara mengunduh library tersebut ada dua cara.

Dengan perintah composer install dari Command Prompt pada root directory project. Jadi, buka CMD di C:\xampp\htdocs\monstaff, kemudian jalankan composer install. Jika menggunakan proxy, jangan lupa setting proxy di Command Promp dengan cara:

set http_proxy = http://username:password@proxy:port
set https_proxy = http://username:password@proxy:port
Cara kedua ini lebih mudah, yaitu dengan copy paste folder /vendor tersebut dari developer lain yang sudah mengunduhnya. Setelah di-paste, jalankan perintah berikut dari Command Prompt pada root directory project:

php artisan dump-autoload
composer dump-autoload
Create Database Instance

Selesai

Silakan coba buka dari browser ke URL: http://localhost/monstaff/public.

Selamat Bekerja