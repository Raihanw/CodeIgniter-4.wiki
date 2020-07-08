Welcome to the CodeIgniter-4 wiki!

## Form Login
Sebelum membuat form login dengan CodeIgniter 4, langkah pertama yang harus dikerjakan adalah mempersiapkan CodeIgniter itu sendiri dengan langkah-langkah sebagai berikut.

### Persiapan
1. Install CodeIgniter pada perangkat yang digunakan, Codeigniter yang akan digunakan pada proses ini adalah CodeIgniter yang diisntall melalui composer. Pastikan bahwa composer sudah terinstal pada perangkat dengan memasukan perintah `composer` pada **command promt**, apabila belum terinstall kita dapat menginstallnya melalui web berikut https://getcomposer.org/download/ <br>
![1](https://user-images.githubusercontent.com/62321779/86917453-4ad0da80-c14f-11ea-9d19-f30f424af8a0.PNG)

2. Apabila composer telah terinstall langkah berikutnya adalah menginstall CodeIgniter pada folder **htdocs** pada _xampp/htdocs/_ dengan menggunakan git bash pada folder **htdocs** kemudian masukan perintah berikut `composer create-project codeigniter4/appstarter CI4 --no-dev`, perintah tersebut akan menginstall CodeIgniter dengan nama folder CI4 pada folder htdocs. <br>
![2 fixx](https://user-images.githubusercontent.com/62321779/86917971-304b3100-c150-11ea-817d-92ac7d596490.PNG) <br>
Apabila dalam proses instalasi CodeIgniter terdapat error seperti gambar berikut <br>
![2 error](https://user-images.githubusercontent.com/62321779/86918168-7a341700-c150-11ea-915a-58417c1011fe.PNG) <br>
Buka file **php.ini** pada folder _xampp/php_ dengan text editor kesayangan kemudian cari kode berikut `;extension=int1` kemudian hapus (;) pada baris tersebut kemudian simpan file tersebut. <br>
![2 fix](https://user-images.githubusercontent.com/62321779/86918518-09412f00-c151-11ea-9c2b-23d76890a5f6.PNG)

3. Setelah proses instalasi berhasil jalankan CodeIgniter dengan parintah `php spark serve` pada **Command Prompt** atau **git bash** <br>
![3](https://user-images.githubusercontent.com/62321779/86918877-781e8800-c151-11ea-844c-1c75b1b118ed.PNG) <br>
setelah perintah tersebut dijalankan buka browser kesayangan dan masukan alamat berikut http://localhost:8080 <br>
![3 run](https://user-images.githubusercontent.com/62321779/86918886-7bb20f00-c151-11ea-9953-2908f1f627b6.PNG)

4. Buat basis data dan tambahkan folder user pada basis data yang telah dibuat seperti gambar berikut <br>
![15](https://user-images.githubusercontent.com/62321779/86920238-ad2bda00-c153-11ea-865c-54916be50bdf.PNG) <br>
Kemudian masukan data pada tabel user seperti gambar berikut <br>
![18](https://user-images.githubusercontent.com/62321779/86920268-b9179c00-c153-11ea-9be9-1d0f4e703389.PNG)

5. Rename file **env** menjadi **.env**, kemudian hapus (#) pada kode `# CI_ENVIRONMENT = production` dan ganti kode `production` menjadi `development`. Kode tersebut akan merubah environment CodeIgniter menjadi development untuk menampilkan log pada tampilan web yang menunjukan error jika terdapat kesalahan dalam koding <br>
![10 err](https://user-images.githubusercontent.com/62321779/86920016-460e2580-c153-11ea-9d25-b21ac6a4178e.PNG) <br>
Setelah environment diubah hubungkan CodeIgniter dengan basis data yang telah dibuat sebelumnya seperti gambar berikut <br>
![10](https://user-images.githubusercontent.com/62321779/86920056-51f9e780-c153-11ea-9ec7-1b1951829cc1.PNG)

### Membuat Model
6. Buat file **UserModel.php** pada _app/Models_ dalam folder CI4 seperti gambar dibawah ini <br>
![19](https://user-images.githubusercontent.com/62321779/86920958-a487d380-c154-11ea-881d-664868c18b6d.PNG) <br>
Model tersebut akan mengambil data dari basisdata dan menympanya sebagai array yang nantinya akan diakses oleh controller.

### Membuat Controller
7. Buat file **Login.php** pada _app/Controllers_ dalam folder CI4 kemudian masukan kode seperti gambar dibawah <br>
![21](https://user-images.githubusercontent.com/62321779/86920970-a6ea2d80-c154-11ea-8171-7e09504083e1.PNG) <br>
* Fungsi index akan mengarahkan program untuk mengakses _login_view.php_ yang akan menampilkan halaman login pada browser.<br>
* Fungsi act akan menerima input dari _login_view_ dan memeriksa apakah input yang diberikan sama dengan array yang telah diperoleh dari basisdata atau tidak, jika input sama dengan yang ada di basisdata maka program akan menyimpan session id dan nama sebagai penanda bahwa user telah login dan mengarahkan pada halaman main. Jika input tidak sama dengan database program akan menahan pengguna pada tampilan login. <br>
* Fungsi logout akan mengghapus session login user.

### Membuat View
8. View akan ditampilkan pada browser sebagai antar muka, untuk membuat view buat file **login_view.php** pada _app/Views_ kemudian masukan kode program berikut <br>
![20](https://user-images.githubusercontent.com/62321779/86920962-a5b90080-c154-11ea-98a8-49b4f1acb3bc.PNG) <br>
pada kolom form data akan diambil dengan metode POST kemudian akan diarahkan pada fungsi act pada controller login dengan perintah `method="POST" action="<?= base_url('login/act'); ?>`

### Membuat View dan Controller Main
9. Buat file **main_view** kemudian masukan kode program berikut <br>
![22](https://user-images.githubusercontent.com/62321779/86920977-a94c8780-c154-11ea-88e5-0da94aafc99f.PNG) <br>
Setelah file view dibuat kemudian buat file control yang akan mengarahkan pada file main view seperti gambar berikut <br>
![23](https://user-images.githubusercontent.com/62321779/86920987-ab164b00-c154-11ea-844d-b7335f7faa63.PNG)

10. Program form login dapat diakses melalui http://localhost:8080/login ,maka antarmuka pengguna akan seperti gambar berikut <br>
![24](https://user-images.githubusercontent.com/62321779/86921005-aea9d200-c154-11ea-846e-85f615f4795a.PNG) <br>
Jika email dan password yang diinputkan pada form tersebut benar maka controller akan memuat antar muka main seerti gambar berikut <br>
![25](https://user-images.githubusercontent.com/62321779/86921011-b0739580-c154-11ea-8a4f-609a6aea9b72.PNG) <br>
jika input tidak sesuai dengan data pada basis data maka controller akan mengarahkan kembali pada antar muka login seperti gambar berikut <br>
![26](https://user-images.githubusercontent.com/62321779/86921018-b1a4c280-c154-11ea-8b90-e95534b1f2f5.PNG)