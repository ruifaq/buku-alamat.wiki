
***
Kali ini kita akan membuat sebuah project baru dengan menggunakan template angular dengan nama buku-alamat.Sebelum memulai project pastikan kebutuhan sudah terpenuhi, seperti NodeJS dan NPM sudah terinstall di komputer, dan pastinya Angular sudah ada di komputer kita. Berikut adalah langkah - langkah membuat project buku-alamat dengan Angular :

1. Pertama kita masuk ke dalam cmd, setelah itu kita buat projek baru dengan memasukkan perintah ng new buku-alamat. Pastikan perangkat kita terhubung internet saat membuat proyek Angular baru. Ada beberapa paket yang mengharuskan perangkat terhubung dengan internet. 
![1](https://user-images.githubusercontent.com/62318423/78619918-d022c580-78a8-11ea-83eb-150b9949a809.png)

2. Setelah pembuatan projek selesai, kita masuk ke dalam projek tersebut dengan menggunakan perintah cd buku-alamat. Lalu kita hubungkan projek tersebut dengan server masukkan perintah ng serve, tunggu sampai selesai dan buka browser, masukkan localhost:4200.
![2](https://user-images.githubusercontent.com/62318423/78619904-cac57b00-78a8-11ea-9f4d-972ecd25263e.png)

3. Kemudian kita buka projek buku-alamat dengan menggunakan reading code, disini saya menggunakan Visual Studio Code. Gambar kanan adalah projek yang kita buat dengan template bawaan Angular.
![3](https://user-images.githubusercontent.com/62318423/78619908-cdc06b80-78a8-11ea-86e3-030908706c04.png)

4. Langkah selanjutnya adalah memasang template, material template bisa kita dapatkan melalui http://material.angular.io. Masuk ke dalam cdm/buku-alamat, Pastikan terminal sudah mengarah pada folder project Angular yang sebelumnya sudah dibuat. Jika server sebelumnya masih berjalan, tekan Ctrl + C untuk menghentikan server Angular yang berjalan. Nantinya kita akan diberikan pilihan beberapa tema warna template, pilih salah satu dan tunggu prosesnya sampai selesai. 
 ![4](https://user-images.githubusercontent.com/62318423/78619629-06137a00-78a8-11ea-81ca-b3e72875625f.png)

5. Kemudian menerapkan template tersebut ke dalam projek yang kita buat, dengan mengimport komponen material ke dalam modul app.module.ts.
![5](https://user-images.githubusercontent.com/62318423/78619639-0d3a8800-78a8-11ea-8239-4b7c1744e3f6.png)

6. Kemudian kita jalankan web browser dan hasilnya adalah seperti gambar dibawah.
 ![6](https://user-images.githubusercontent.com/62318423/78619648-14619600-78a8-11ea-8202-52be8ea5f7b6.png)

7. Setelah itu kita akan membuat tampilan UI. Komponen yang digunakan adalah material desain. Pertama kita akan membuat toolbar, tambahkan css .spacer pada app.component.css.
![7](https://user-images.githubusercontent.com/62318423/78619654-175c8680-78a8-11ea-98cc-82a16f51cc1e.png)

8. Tambahkan button “Tambah Alamat” pada app.component.html didalam toolbar yang dibuat.
 ![8](https://user-images.githubusercontent.com/62318423/78619837-9d78cd00-78a8-11ea-97eb-0205dc4405fe.png)

9. Selanjutnya kita tambahkan komponen card, list, dan icon pada app.module.ts.
![9](https://user-images.githubusercontent.com/62318423/78619869-aec1d980-78a8-11ea-9e87-76a43f297e61.png)

10. Kemudian Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets, jika gambar tidak muncul tambahkan gambar terlebih dahulu  pada folder assets atau menambahkan “/” dibagian depan “…assets/avatar.png" alt="...">.
![10](https://user-images.githubusercontent.com/62318423/78619856-a5387180-78a8-11ea-856e-35812c5d1694.png)

11. Setelah itu tambahkan css baru pada app.component.css, css yang ditambahkan yaitu container yang nantinya akan digunakan untuk mengatur ukuran card.
 ![11](https://user-images.githubusercontent.com/62318423/78619858-a8cbf880-78a8-11ea-8f36-03ad3c6a8ae7.png)

12. Selanjutnya kita akan membuat list menu, list menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. List menu yang akan kita buat adalah DETAIL, EDIT, dan DELETE. Pertama kita import komponen yang diperlukan pada app.module.ts.
![12](https://user-images.githubusercontent.com/62318423/78619863-ab2e5280-78a8-11ea-91fd-fff38efa848c.png)

14. Kemudian kita buat button yang akan menampilkan list menu tersebut di dalam app.component.html.
 ![14](https://user-images.githubusercontent.com/62318423/78619879-b5e8e780-78a8-11ea-92b5-4e3a8fbeb1be.png)

15. Selanjutnya kita akan membuat dialog penambahan alamat, Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Hal pertama yang harus kita lakukan adalah menambahkan komponen MatDialog, MatFormField, dan MatInput pada app.module.ts.
![15](https://user-images.githubusercontent.com/62318423/78619880-b84b4180-78a8-11ea-92e2-0b03a5b2c13e.png)

16. Kemudian kita akan menambahkan komponen baru untuk membuat desain dialog, caranya adalah masuk ke dalam cmd dan masukkan perintah ng generate component tambah-alamat.
![16](https://user-images.githubusercontent.com/62318423/78619884-bb463200-78a8-11ea-8ccb-5b3a4c81ba35.png)

17. Selanjutnya menambahkan komponen baru pada atribut EntryComponents.
![16](https://user-images.githubusercontent.com/62318423/78666185-2cb1cf00-7901-11ea-80ba-807771d6928f.png)

18. Setelah itu kita masuk ke dalam tambah-alamat/tambah-alamat.component.html dan masukkan kode HTML yang ada, nantinya kode HTML itu akan keluar Ketika kita hendak menambahkan alamat baru.
![17](https://user-images.githubusercontent.com/62318423/78666199-31768300-7901-11ea-9cae-12b07c3cea20.png)

19. Kemudian menambahkan perintah untuk kenampilkan dialog tersebut dengan menambahkan beberapa kode ke dalam app.component.ts, perintah tersebut akan memanggil halaman TambahAlamatComponent.
![18](https://user-images.githubusercontent.com/62318423/78666210-33d8dd00-7901-11ea-91e9-47c380c00eec.png)

20. Setelah itu kita tambahkan trigger pada button “Tambah Alamat” yang nantinya akan memanggil fungsi buatAlamat() Ketika kita klik.
![19](https://user-images.githubusercontent.com/62318423/78666251-43582600-7901-11ea-9c5a-f2d29100d6a0.png)

21. Selanjutnya kita akan membuat komponen baru dengan nama detail-alamat, dengan memasukkan perintah ‘ng generate component detail-alamat’ pada cmd. Nantinya detail-alamat akan menampilkan detail dari data orang pada projek tersebut.
![20](https://user-images.githubusercontent.com/62318423/78666277-4fdc7e80-7901-11ea-9dd9-6cec1b6e8114.png)

22. Kemudian menambahkan kode HTML pada detail-alamat.component.ts, kode HTML inilah yang akan keluar nantinya Ketika kita klik detail.
![21](https://user-images.githubusercontent.com/62318423/78666286-54089c00-7901-11ea-8213-fc8ff86f0405.png)

23. Kita lanjutkan dengan menambahkan komponen DetaiAlamatComponent pada EntryComponents dalam file app.module.ts dan jangan lupa tamabahkan komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
![22](https://user-images.githubusercontent.com/62318423/78666293-566af600-7901-11ea-8222-75f631e382ea.png)

24. Kemudian masuk ke dalam file app.compnent.html dan tambahkan “detailAlamat()” pada menu Detail, tujuannya adalah Ketika kita klik Detail maka system akan memanggil data yang terdapat pada detail-alamat.component.html. Lalu kita lanjutkan dengan membuat dialog konfirmasi hapus data.
![23](https://user-images.githubusercontent.com/62318423/78666300-59fe7d00-7901-11ea-84b0-ecf22a113700.png)

25. Pertama membuat komponen dialog-konfirmasi menggunakan perintah  “ng g c dialog-konfirmasi”. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular. 
![24](https://user-images.githubusercontent.com/62318423/78666312-5ec33100-7901-11ea-98f8-9bf45a2fecc6.png)

26. Kemudian tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html. Nantinya kode tersebut akan muncul sebagai pop up Ketika kita hendak menghapus sebuah data.
![25](https://user-images.githubusercontent.com/62318423/78666257-45ba8000-7901-11ea-8bfb-390c2d457e62.png)

27. Selanjutnya tambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
![26](https://user-images.githubusercontent.com/62318423/78666334-68e52f80-7901-11ea-94cd-4f8210f642eb.png)

28. Langkah selanjutnya adalah kita akan membuat API menggunakan Codeigniter. Pertama, pastikan Apache aktif, selanjutnya menginstal Codeigniter dan gunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Sebelum itu kita download file dari repositori github https://github.com/faridsurya/restapi_codeigniter3, lalu pindahkan ke dalam folder htdocs pada XAMPP dan ubah Namanya menjadi rest-api. Jika semua bahan sudah siap kita lanjutkan pengerjaanya, Pertama mengatur koneksi HTTP Angular, kita perlu untuk memasang modul HTTP pada app.module.ts.
![27](https://user-images.githubusercontent.com/62318423/78666343-6c78b680-7901-11ea-8461-10133e1cd2a9.png)

29. Kemudian membuat api.service.ts dengan perintah “ng g service api” pada cmd/terminal, perintah tersebut akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts.
![28](https://user-images.githubusercontent.com/62318423/78666352-6f73a700-7901-11ea-91e9-fd4706454174.png)

30. Selanjutnya memasukkan kode “import { HttpClient } from '@angular/common/http';” pada api.sercvice.ts.
![29](https://user-images.githubusercontent.com/62318423/78666359-726e9780-7901-11ea-8227-a4b2851bbd69.png)

31. Setelah itu buatlah fungsi “export class ApiService” pada api.service.ts.
![30](https://user-images.githubusercontent.com/62318423/78666365-75698800-7901-11ea-91ba-635c52b39bb6.png)

32. Selanjutnya menambahkan kode pada app.component.ts yang nantinya akan digunakan untuk memanggil data pada server melalui komponen app.component.ts. Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts yaitu this.getData(), this.api, status(). 
![31](https://user-images.githubusercontent.com/62318423/78666375-78647880-7901-11ea-8ec1-375c35ce75ba.png)

33. Kemudian kita acoba jalankan aplikasi angular pada browser, lalu kita buka element aplikasi tersebut dengan cara Ctrl + shift +I atau dengan klik kanan pada jendela browser dan pilih Inspect element, lalu kita lihat pada bagian Network. Untuk hasil dibawah masih salah yang mana harusnya hasil previewnya adalah ”OK”, hal ini karena XAMPP saya bermasalah pada konfigurasi dan penjelasannya dilangkah berikutnya.
![32](https://user-images.githubusercontent.com/62318423/78666383-7b5f6900-7901-11ea-8771-1be5d8ff5009.png)

34. Selanjutnya kita akan menampilkan data  yang bersumber dari server dan menampilkannya pada aplikasi angular. Pertama membuat Mysql database yang akan dibuat di aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat. Masalah yang saya temukan disini adalah, pertama Phpmyadmin memerlukan login jika ingin mengakses aplikasinya padahal jika dalam keadaan default, tidak menggunakn login. Dikarenakan tidak mengetahui passwordnya saya tidak bisa masuk ke dalam aplikasi tersebut. Jadi solusinya adalah memperbaharui user dengan cara masuk ke dalam cmd  mysql -u root -p (login kedalam mysql)  MariaBD  mysql  dan masukkan perintah “ALTER USER 'root'@'localhost' IDENTIFIED BY '1234';”, mengapa menggunakan perintah Alter User tidak Update user, hal ini karena kita akan mengupdate atau merubah user root bukan user biasa. Setelah kita dapatkan username : root dan password : 1234, coba login dan berhasil masuk ke dalam aplikasi Phpmyadmin.
![33](https://user-images.githubusercontent.com/62318423/78792908-f1380300-79db-11ea-974c-4f7ae8bbb00a.png)

35. Kemudian dalam phpMyAdmin kita buat database dengan nama buku_alamat, setelah itu kita buat tabel dengan nama alamat dan buat kolom sebanyak 8 buah. Lalu masukkan nama kolom yang terdiri dari (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) dan simpan.
![34](https://user-images.githubusercontent.com/62318423/78792932-fac16b00-79db-11ea-9c4a-9cdaac6e883a.png)

36. Selanjutnya adalah mengisi kolom tersebut, caranya adalah masuk ke dalam menu SQL dan masukkan perintah  INSERT INTO `alamat` (`id`, `nama`, `hp`, `email`, `alamat`, `kota`, `propinsi`,`kodepos`) VALUES (NULL, 'Hasanuddin', '0868393826', 'hasanudin@gmail.com', 'Jl. Kenangan No. 66 Umbulharjo', 'Yogyakarta', 'DIY','23456'); , lalu klik go/kirim maka data otomatis akan masuk ke dalam tabel alamat tadi.
![35](https://user-images.githubusercontent.com/62318423/78792939-fd23c500-79db-11ea-8c05-c6751750ba02.png)

37. Kemudian  kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada “application/config/database.php” dan isikan “buku_alamat” pada atribut “database”.
![36](https://user-images.githubusercontent.com/62318423/78792970-044ad300-79dc-11ea-914f-631d9f858b35.png)

38. Setelah itu buka file “application/controllers/Api.php” yang ada pada aplikasi API Codeigniter. Disini saya menemukan masalah dimana Ketika mencoba menjalankan aplikasi, tidak berhasil padahal semua step sudah diikuti dengan benar. Teryata setelah di cek lagi ada satu penulisan yang salah pada file Api.php yaitu “publick” yang seharusnya adalah “public”.
![37](https://user-images.githubusercontent.com/62318423/78793054-188ed000-79dc-11ea-8890-6b80fbba46e4.png)

39. Tahap selanjutnya adalah kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Pertama, update file api.service.ts.
![38](https://user-images.githubusercontent.com/62318423/78793007-0f056800-79dc-11ea-9b8f-c49550e1f4db.png)

40.  Yang kedua adalah Update file app.component.ts
![39](https://user-images.githubusercontent.com/62318423/78793012-1167c200-79dc-11ea-8456-5aeb1331a788.png)

41. Dan kita jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser. Apabila data alamat tidak keluar bisa kita cek Kembali di Langkah sebelumnya atau bisa kita lihat bagian mana yang masih error di cmd. Disini saya mendapatkan masalah dimana  fungsi getData() tersebut tidak bisa dipanggil atau tidak muncul dan mengalami kendala seperti gambar di no 32. Disitu tertera bawasannya yang paling fatal adalah akses untuk database ditolak oleh XAMPP terutama dibagian mysql database. Dan cara untuk mengatasinya adalah dengan konfigurasi ulang mysql pada aplikasi XAMPP dan pilih file my.ini, tambahkan kode “skip-grant-tables”. Lalu jalankan ulang mysql dan coba buka Kembali aplikasi angular pada web browser.
![40](https://user-images.githubusercontent.com/62318423/78793021-12005880-79dc-11ea-9800-765a559c8332.png)

42. Selanjutnya kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah sebelumnya.
![41](https://user-images.githubusercontent.com/62318423/78793025-13318580-79dc-11ea-809f-c7232e1d33ac.png)

43. Dan ini adalah tampilan aplikasi yang kita buat beserta data yang telah kita buat dalam database dengan menggunakan phpMyAdmin.
![42](https://user-images.githubusercontent.com/62318423/78793031-1462b280-79dc-11ea-89de-e165c6c1ba32.png)

44. Kemudian kita akan memanfaatkan desain UI dialog tambah data baru untuk menyimpan data ke database. Pertama, buka kembali file api.service.ts dan tambahkan kode yang ada.
![43](https://user-images.githubusercontent.com/62318423/78793039-162c7600-79dc-11ea-9fab-de4936d8d72d.png)

45. Kedua, buka file tambah-alamat.component.ts dam tambahkan kodenya.
![44](https://user-images.githubusercontent.com/62318423/78793047-175da300-79dc-11ea-882a-6be5b6c75a78.png)

46. Ketiga, buka file tambah-alamat.component.html dan sesuaikan kodenya, karena nantinya penambahan alamat beru tersebut akan langsung terhubung ke dalam database.
![45](https://user-images.githubusercontent.com/62318423/78793088-20e70b00-79dc-11ea-8979-6d46788efa91.png)

47. Keempat, tambahkan modul Form pada app.module.ts.
![46](https://user-images.githubusercontent.com/62318423/78793097-22b0ce80-79dc-11ea-89c5-aa74e4bb4d97.png)

48. Selanjutnya kita akan membuat list daftar alamat otomatis diperbarui, Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan masukkan kodenya.
![47](https://user-images.githubusercontent.com/62318423/78793175-3a885280-79dc-11ea-95a0-f500d34014c9.png)

49. Tahap selanjutnya kita akan menampilkan detail data yang tersimpan, dengan memodifikasi alamat mat-menu pada app.component.html. Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html. Perintah (click)="detailAlamat(item)". Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).
![48](https://user-images.githubusercontent.com/62318423/78793177-3bb97f80-79dc-11ea-914b-4bcf380a3131.png)

50. Kedua, buka file app.component.ts dan sesuaikan kodenya. Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.
![49](https://user-images.githubusercontent.com/62318423/78793152-33f9db00-79dc-11ea-9a40-ab6aa71ce921.png)

51. Ketiga, buka file detail-alamat.component.ts dan sesuaikan kodenya. Object data : any merupakan variabel yang dapat dibaca pada komponen HTML.
![50](https://user-images.githubusercontent.com/62318423/78793159-35c39e80-79dc-11ea-95ae-4eaf9fb8d23c.png)

52. Keempat, buka file detail-alamat.component.html dan sesuaikan kodenya, nantinya detail alamat akan menampilkan data user, yang mana user tersebut datanya sudah tersimpan didalam database.
![51](https://user-images.githubusercontent.com/62318423/78793162-36f4cb80-79dc-11ea-9e01-e4a537cf6330.png)

53. Selanjutnya kita akan membuat sebuah system dimana data Ketika diedit maka akan berubah, caranya adalah kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data. Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
![52](https://user-images.githubusercontent.com/62318423/78793165-378d6200-79dc-11ea-949e-02f475de5308.png)

54. Kedua, sesuaikan kode pada app.component.ts untuk fungsi menampilkan dialog formulir, Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir. Proses ini mirip dengan prosedur untuk menampilkan detail alamat.
![53](https://user-images.githubusercontent.com/62318423/78793168-38be8f00-79dc-11ea-85fb-0c0198472dde.png)

55. Ketiga, sesuaikan file tambah-alamat.component.ts. Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Selanjutnya esuaikan kode pada app.component.ts. Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsi tambah baru atau pembaruan data.
![54](https://user-images.githubusercontent.com/62318423/78793171-39efbc00-79dc-11ea-9dbf-de11d4b5824f.png)

56. Memasuki Langkah berikutnya adalah menambahkan fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts dan sesuaikan kodenya
![55](https://user-images.githubusercontent.com/62318423/78793220-4aa03200-79dc-11ea-85a7-f614fd4c04e0.png) 

57. Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
![56](https://user-images.githubusercontent.com/62318423/78793250-525fd680-79dc-11ea-8fcd-5f4635c8a955.png)

58. Selanjutnya karena semua fungsi CRUD pada aplikasi Angular sudah tersedia. Langkah terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser, caranya adalah memasukkan perintah “ng build --base-href ./” pada cmd. Perintah tersebut nantinya akan menciptakan folder dist pada proyek Angular. Ini dari folder tersebut adalah file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. 
![57](https://user-images.githubusercontent.com/62318423/78793234-4ecc4f80-79dc-11ea-9995-5b2779e99ba0.png)

59. Kemudian pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat.
![58](https://user-images.githubusercontent.com/62318423/78793242-50961300-79dc-11ea-82cf-e206eff289d2.png)

60. Dan inilah tampilan aplikasi Angular pertama yang kita buat dan berhasil didistribusikan dalam web.
![59](https://user-images.githubusercontent.com/62318423/78793246-51c74000-79dc-11ea-84f6-4320dc3e67db.png)
