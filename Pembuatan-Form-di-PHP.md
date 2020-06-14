## ****Langkah-Langkah Membuat Input Form dengan Metode Post****

Method POST adalah metode yang akan mengirimkan data atau nilai langsung ke action untuk ditampung, tanpa menampilkan pada URL.

****A. Latihan 1****
   1. Pertama pastikan kita telah menginstal aplikasi Notepad++ atau text editor lainnya untuk menulis script HTML dan 
      PHP yang nantinya akan kita buat. Jika belum menginstal Notepad++ maka dapat diinstal melalui https://notepad-plus.id.softonic.com/.

      ![1 wiki](https://user-images.githubusercontent.com/62320918/84570663-e75ec180-adc9-11ea-8ad3-8cd132b9c148.jpg)

   2. Setelah itu pastikan telah menginstal aplikasi XAMPP https://www.apachefriends.org/download.html. Kemudian aktifkan 
      apache agar nantinya program PHP dapat berjalan di web XAMPP.  
   
      ![2 wiki](https://user-images.githubusercontent.com/62320918/84570666-e9288500-adc9-11ea-934b-d79f303588b4.jpg)

   3. Jika sudah, buka aplikasi Notepad++ untuk membuat form seperti gambar dibawah. Dalam membuat form, dapat dilakukan 
      melalui halaman HTML.

      ![3 wiki](https://user-images.githubusercontent.com/62320918/84570667-e9c11b80-adc9-11ea-9d22-168493818e2a.jpg)
 
   4. Masukkan kode program seperti berikut dengan action merujuk ke file PHP dengan method POST. Kemudian simpan file 
      HTML dengan nama biodata.html. Program HTML maupun PHP diletakkan di c:\xampp\htdocs yang merupakan lokasi default 
      untuk meletakkan halaman web dan aplikasi web di XAMPP. Kemudian buatlah folder baru, disini saya memberi nama 
      tekweblanjut, kemudian buat folder baru lagi dengan nama latihan1, agar memudahkan saat push file ke github 
      nantinya.
  
      ![4 wiki](https://user-images.githubusercontent.com/62320918/84570669-ea59b200-adc9-11ea-93d8-d996afc5fe00.jpg)

   5. Setelah itu buat file baru dengan format PHP untuk menangani input dari form sebelumnya sehingga dapat menampilkan 
      output seperti gambar dibawah.  

      ![5 wiki](https://user-images.githubusercontent.com/62320918/84570673-ea59b200-adc9-11ea-8a01-356203ef22bf.jpg)

   6. Masukkan kode program seperti berikut. Kemudian simpan file PHP dengan nama mhs.php di folder yang sama dengan file 
      HTML yang sebelumnya telah dibuat.  

      ![new banget](https://user-images.githubusercontent.com/62320918/84570848-e24e4200-adca-11ea-9452-5e099bd15969.JPG)

   7. Setelah itu, untuk membuka web masukkan alamat http://localhost/tekweblanjut/latihan1/biodata.html. Maka output 
      formnya seperti berikut, dan jika data telah diinputkan kemudian kita klik kirim maka akan merujuk ke aplikasi web 
      XAMPP. 

      ![7 wiki](https://user-images.githubusercontent.com/62320918/84570675-eb8adf00-adc9-11ea-8684-19bf9cbd0bf2.jpg)

   8. Setelah klik Kirim maka output pada aplikasi web di XAMPP seperti berikut.

      ![8 wiki](https://user-images.githubusercontent.com/62320918/84570677-ec237580-adc9-11ea-8fd7-6cb8a5242f23.jpg)

****B. Latihan 2****

   1. Buatlah form input dalam file HTML dengan kode program seperti berikut. Kemudian simpan file dengan nama 
      formmhs.html pada folder baru latihan2.

      ![lat 2 gbr 1](https://user-images.githubusercontent.com/62320918/84592471-e177e780-ae80-11ea-873e-ac5fac52a1e7.JPG)
      
   2. Kemudian buatlah file PHP dengan nama mhs.php untuk menangani input tadi.

      ![2](https://user-images.githubusercontent.com/62320918/84572451-07e04900-add5-11ea-9d53-5d12002f5aed.JPG)
      ![3](https://user-images.githubusercontent.com/62320918/84572452-0878df80-add5-11ea-9be1-41230420efda.JPG)

   3. Jika sudah buka alamat http://localhost/tekweblanjut/latihan2/formmhs.html. Outputnya seperti berikut. Jika data 
      telah diinputkan kemudian kita klik kirim maka akan merujuk ke aplikasi web XAMPP. 

      ![baru 1](https://user-images.githubusercontent.com/62320918/84592470-e046ba80-ae80-11ea-9f38-fa49ec71d149.JPG)

   4. Setelah diklik Kirim maka output pada aplikasi web di XAMPP seperti berikut.

      ![jl smmki](https://user-images.githubusercontent.com/62320918/84592531-4d5a5000-ae81-11ea-8c28-6e919e86bc5e.JPG)

   5. Setelah itu push file-file ke github, pastikan kita telah menginstal git. Jika belum maka dpat diinstal melalui https://git-scm.com/download/win

      ![1](https://user-images.githubusercontent.com/62320918/84593203-f7d47200-ae85-11ea-9bdc-ec6270ff493f.JPG)

   6. Jika sudah klik kanan kemudian gitbash here di lokasi tempat folder penyimpanan file yang HTML dan PHP yang 
      sebelumnya telah dibuat.

      ![ss an](https://user-images.githubusercontent.com/62320918/84593632-19cef400-ae88-11ea-9a38-ba4ffdd61a5d.jpg)

   7. Masukkan perintah git init untuk menginisialisasi.

      ![3](https://user-images.githubusercontent.com/62320918/84593209-fb67f900-ae85-11ea-91c5-56ab57ea7e97.JPG)

   8. Kemudian git status untuk melihat statusnya.

      ![4](https://user-images.githubusercontent.com/62320918/84593210-fc008f80-ae85-11ea-9ffe-b4fe87f57ac4.JPG)

   9. Masukkan perintah git add . setelah itu perintah git status lagi untuk memastikan bahwa file telah ditambahkan.

      ![git add](https://user-images.githubusercontent.com/62320918/84593682-54d12780-ae88-11ea-9aae-0a2d16ace0b4.JPG)

  10. Kemudian git commit -m "tekweblanjutPHP" atau sesuai nama yang diinginkan.

      ![7](https://user-images.githubusercontent.com/62320918/84593630-16d40380-ae88-11ea-992c-87401dd41060.JPG)

  11. Lalu masukkan perintah git remote add origin https://github.com/nurulhfuru/tekweblanjutPHP_1800016114.git.

      ![8](https://user-images.githubusercontent.com/62320918/84593215-fefb8000-ae85-11ea-9fd8-10f83be5b0dc.JPG)

  12. Terakhir masukkan git push -u origin master.

      ![9](https://user-images.githubusercontent.com/62320918/84593216-ff941680-ae85-11ea-8ef5-fdf17fb2a132.JPG)