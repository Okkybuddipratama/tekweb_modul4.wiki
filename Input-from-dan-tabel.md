Input Form

***

**Pengertian**

Input dalam pemrograman Web dapat dilakukan melalui form dalam halaman HTML.


Dalam membuat file PHP dapat digabung menggunakan tag html, Dan ketika tanpa menggunakan tag html apa pun disebut file PHP Murni. Server menginterpretasikan kode PHP dan mengeluarkan hasilnya sebagai kode HTML ke browser web. Agar server mengidentifikasi kode PHP dari kode HTML, kita harus selalu menyertakan kode PHP dalam tag PHP.

penulisan PHP yang benar diawali dengan “< ? php” dan diakhiri dengan “ ? >”

**Hasil Latihan1 dan Latihan2 Pada Modul4**

1.Membuat folder terlebih dahulu untuk menjalankannya di xampp pada htdocs 
<img width="723" alt="1" src="https://user-images.githubusercontent.com/62320636/84562393-7e9e2780-ad7e-11ea-94b8-67aa60ec7ae7.PNG">


2.Lalu Buka folder di editor teks yang digunakan
<img width="959" alt="2" src="https://user-images.githubusercontent.com/62320636/84562397-8958bc80-ad7e-11ea-96fd-11a90e008909.PNG">


3.Untuk Percobaan latihan1 tuliskan kode HTML untuk menampilkan form dibawah ini, dengan action merujuk
ke file biodata.php dengan method POST


<img width="494" alt="4" src="https://user-images.githubusercontent.com/62320636/84562411-9a093280-ad7e-11ea-9a3d-ff82b2b2da51.PNG">


4.Lalu Buatlah file dengan berekstensi .php dan html

- Script PHP
<img width="960" alt="9" src="https://user-images.githubusercontent.com/62320636/84562448-da68b080-ad7e-11ea-9952-3c5c8678b98b.PNG">

- Script HTML
<img width="960" alt="8" src="https://user-images.githubusercontent.com/62320636/84562450-ddfc3780-ad7e-11ea-81a9-373bcff0169e.PNG">

5.Tuliskan kode pemrograman pada file html disini pada form html kita menggunkan method $_post
<img width="413" alt="222222" src="https://user-images.githubusercontent.com/62320636/84562472-fc623300-ad7e-11ea-9e91-0d48967ca09b.PNG">

6.Untuk menangkap data yang dikirim dengan method POST, kita gunakan variabel $_POST. Sama seperti $_GET, variabel $_POST juga berbentuk array dengan index berupa nilai atribut name pada elemen input.
<img width="960" alt="9" src="https://user-images.githubusercontent.com/62320636/84562481-0b48e580-ad7f-11ea-97e7-9f699343f48e.PNG">

7.Untuk menjalankan hasilnya adalah dengan membuka XAMPP terlebih dahulu lalu jalankan APACHE 
<img width="506" alt="5" src="https://user-images.githubusercontent.com/62320636/84562488-13088a00-ad7f-11ea-98c1-ae4c75b7b679.PNG">


8.Hasil dari form html
<img width="960" alt="7" src="https://user-images.githubusercontent.com/62320636/84562495-1e5bb580-ad7f-11ea-9d19-42140c6728bf.PNG">


9.Hasil dari isi tabel pada php
<img width="960" alt="10" src="https://user-images.githubusercontent.com/62320636/84562519-2b78a480-ad7f-11ea-8e6b-d7d0b2bafd20.PNG">

***
Latihan2


1.Buatlah file dengan berekstensi .php dan html


<img width="575" alt="20" src="https://user-images.githubusercontent.com/62320636/84562653-45ff4d80-ad80-11ea-804d-c92ff7790eb7.PNG">


2.Buatlah form input dalam file HTML berikut ini :


<img width="492" alt="29" src="https://user-images.githubusercontent.com/62320636/84562658-51527900-ad80-11ea-8be5-aa16b95e8ee6.PNG">


3.Kemudian buatlah file php dengan nama mhs.php untuk menangani input tadi
sehingga menghasilkan tampilan seperti berikut (contoh)
<img width="521" alt="21" src="https://user-images.githubusercontent.com/62320636/84562665-67f8d000-ad80-11ea-9d65-0b868ad4cb55.PNG">


4.Untuk Percobaan latihan2 tuliskan kode HTML untuk menampilkan form sesuai yang diatas, dengan action merujuk ke file mhs.php dengan method POST

- Script PHP
<img width="960" alt="30" src="https://user-images.githubusercontent.com/62320636/84562690-a098a980-ad80-11ea-968f-27d6900e2134.PNG">

- Script HTML
<img width="492" alt="29" src="https://user-images.githubusercontent.com/62320636/84562704-bdcd7800-ad80-11ea-9599-b7f22bf84146.PNG">

5.Untuk menangkap data yang dikirim dengan method POST, kita gunakan variabel $_POST. Sama seperti $_GET, variabel $_POST juga berbentuk array dengan index berupa nilai atribut name pada elemen input.
<img width="960" alt="30" src="https://user-images.githubusercontent.com/62320636/84562712-d89fec80-ad80-11ea-9b58-da1385637efd.PNG">


6.Hasil dari form latihan2 pada HTML
<img width="822" alt="23" src="https://user-images.githubusercontent.com/62320636/84562716-e3f31800-ad80-11ea-852b-6a971ac8eb37.PNG">


7.Mari kita coba terlebih dahulu
<img width="827" alt="27" src="https://user-images.githubusercontent.com/62320636/84562719-e9506280-ad80-11ea-9b53-6eb0415d8d8d.PNG">


8.Hasilnya seperti ini ,tetapi ada kode pemrograman yang masih error 
<img width="833" alt="24" src="https://user-images.githubusercontent.com/62320636/84562723-ef464380-ad80-11ea-8666-4c1d1ef1f358.PNG">


9.Pada kode pemrograman "bahasa pemrograman yang disukai" itu disesuaikan dengan script kode pada file php sebagai berikut:
* Script HTML
<img width="531" alt="26" src="https://user-images.githubusercontent.com/62320636/84562729-f9684200-ad80-11ea-94bd-1322ba1d2fbc.PNG">

* Script PHP
<img width="479" alt="25" src="https://user-images.githubusercontent.com/62320636/84562731-fcfbc900-ad80-11ea-8db5-5539f081b15b.PNG">


10.Setelah itu mari kita coba lagi ,Maka hasilnya akan seperti ini:
* Script HTML
<img width="827" alt="27" src="https://user-images.githubusercontent.com/62320636/84562739-09802180-ad81-11ea-87cb-391cc221cd56.PNG">

* Script PHP
<img width="841" alt="28" src="https://user-images.githubusercontent.com/62320636/84562742-0f760280-ad81-11ea-812a-015d2418cd6f.PNG">
