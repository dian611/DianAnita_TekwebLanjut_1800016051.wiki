
Langkah-langkahnya sebagai berikut:

1. Komponen yang kita buat ini digunakan sebagai halaman utama aplikasi, untuk membuatnya masuk ke folder project

2. Membuat bagian Front End Angular, dengan mengetikkan di CMD.

3. Membuat database

4. Menambahkan material di CMD dengan mengetikkan code ng add @angular/material.module.t Mengetikkan code di Sublime / Notepad++

Jangan lupa untuk menambahkan form module ke dalam app.module.ts supaya bisa memproses inputan pada form. app.module.ts


5.Mengatur Routing

Untuk memudahkan navigasi antar halaman maka kita perlu untuk mengatur routingnya. Buka app-routing.module.ts kemudian import LoginComponent,lalu tambahkan objek route di dalam Routes sehingga menjadi seperti ini. 

![Screenshot_20200729-140030_WhatsApp](https://user-images.githubusercontent.com/62325222/88767693-3444fe80-d1a4-11ea-815a-f99452d83831.jpg)


6.Membuat desain UI halaman utama

Pertama buka app.component.html.

Kedua ke file login.component.html kita akan membuat tampilan form login sederhana,berikut kodingannya Login.component.html

![20200729_132911](https://user-images.githubusercontent.com/62325222/88765077-268d7a00-d1a0-11ea-8e32-0e9c10ead747.jpg)

Jangan lupa tambahkan css pada login.component.css dengan kode css berikut. Login.component.css 

Kemudian kita lanjut mengatur tampilan halaman Daftar mobil


 7. Jangan lupa tambahkan css pada home.component.css

![20200729_133817](https://user-images.githubusercontent.com/62325222/88766392-24c4b600-d1a2-11ea-98bb-8ba507e92845.jpg)

 8. Menghapus.component.html

Setelah terbentuk filenya, buka tambah-data.component.html dan tambahkan kode berikut untuk mengatur tampilannya

![88702630-cb26a200-d135-11ea-9487-
609ce183bf84](https://user-images.githubusercontent.com/62325222/88728560-3a16f180-d15c-11ea-987a-0f4740fa72d6.jpg)

MEMBUAT BACK END CODEIGNITER

1 Download CodeIgniter pindahke ke htdocs ubah menjadi rest-api 
2. Buat Database localhost/phpmyadmin Tampilan Database database
3. Buka File Database.php sesuaikan dengan nama database data
4. coding fungsi api agar koneksi ke database

BAGIAN INTEGRASI ANGULAR DAN CI

1.Koneksikan Ke Rest Api
2.Membuat service api ng g service api 
3.coding service api.ts agar connect

 
