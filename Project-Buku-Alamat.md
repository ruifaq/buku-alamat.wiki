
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

17.
![16](https://user-images.githubusercontent.com/62318423/78666185-2cb1cf00-7901-11ea-80ba-807771d6928f.png)

18.
![17](https://user-images.githubusercontent.com/62318423/78666199-31768300-7901-11ea-9cae-12b07c3cea20.png)

19.
![18](https://user-images.githubusercontent.com/62318423/78666210-33d8dd00-7901-11ea-91e9-47c380c00eec.png)

20.
![19](https://user-images.githubusercontent.com/62318423/78666251-43582600-7901-11ea-9c5a-f2d29100d6a0.png)

21.
![20](https://user-images.githubusercontent.com/62318423/78666277-4fdc7e80-7901-11ea-9dd9-6cec1b6e8114.png)

22.
![21](https://user-images.githubusercontent.com/62318423/78666286-54089c00-7901-11ea-8213-fc8ff86f0405.png)

23.
![22](https://user-images.githubusercontent.com/62318423/78666293-566af600-7901-11ea-8222-75f631e382ea.png)

24.
![23](https://user-images.githubusercontent.com/62318423/78666300-59fe7d00-7901-11ea-84b0-ecf22a113700.png)

25.
![24](https://user-images.githubusercontent.com/62318423/78666312-5ec33100-7901-11ea-98f8-9bf45a2fecc6.png)

26.
![25](https://user-images.githubusercontent.com/62318423/78666257-45ba8000-7901-11ea-8bfb-390c2d457e62.png)

27.
![26](https://user-images.githubusercontent.com/62318423/78666334-68e52f80-7901-11ea-94cd-4f8210f642eb.png)

28.
![27](https://user-images.githubusercontent.com/62318423/78666343-6c78b680-7901-11ea-8461-10133e1cd2a9.png)

29.
![28](https://user-images.githubusercontent.com/62318423/78666352-6f73a700-7901-11ea-91e9-fd4706454174.png)

30.
![29](https://user-images.githubusercontent.com/62318423/78666359-726e9780-7901-11ea-8227-a4b2851bbd69.png)

31.
![30](https://user-images.githubusercontent.com/62318423/78666365-75698800-7901-11ea-91ba-635c52b39bb6.png)

32.
![31](https://user-images.githubusercontent.com/62318423/78666375-78647880-7901-11ea-8ec1-375c35ce75ba.png)

33.
![32](https://user-images.githubusercontent.com/62318423/78666383-7b5f6900-7901-11ea-8771-1be5d8ff5009.png)

34.
![33](https://user-images.githubusercontent.com/62318423/78792908-f1380300-79db-11ea-974c-4f7ae8bbb00a.png)

35.
![34](https://user-images.githubusercontent.com/62318423/78792932-fac16b00-79db-11ea-9c4a-9cdaac6e883a.png)

36.
![35](https://user-images.githubusercontent.com/62318423/78792939-fd23c500-79db-11ea-8c05-c6751750ba02.png)

37.
![36](https://user-images.githubusercontent.com/62318423/78792970-044ad300-79dc-11ea-914f-631d9f858b35.png)

38.
![37](https://user-images.githubusercontent.com/62318423/78793054-188ed000-79dc-11ea-8890-6b80fbba46e4.png)

39.
![38](https://user-images.githubusercontent.com/62318423/78793007-0f056800-79dc-11ea-9b8f-c49550e1f4db.png)

40.
![39](https://user-images.githubusercontent.com/62318423/78793012-1167c200-79dc-11ea-8456-5aeb1331a788.png)

41.
![40](https://user-images.githubusercontent.com/62318423/78793021-12005880-79dc-11ea-9800-765a559c8332.png)

42.
![41](https://user-images.githubusercontent.com/62318423/78793025-13318580-79dc-11ea-809f-c7232e1d33ac.png)

43.
![42](https://user-images.githubusercontent.com/62318423/78793031-1462b280-79dc-11ea-89de-e165c6c1ba32.png)

44.
![43](https://user-images.githubusercontent.com/62318423/78793039-162c7600-79dc-11ea-9fab-de4936d8d72d.png)

45.
![44](https://user-images.githubusercontent.com/62318423/78793047-175da300-79dc-11ea-882a-6be5b6c75a78.png)

46.
![45](https://user-images.githubusercontent.com/62318423/78793088-20e70b00-79dc-11ea-8979-6d46788efa91.png)

47.
![46](https://user-images.githubusercontent.com/62318423/78793097-22b0ce80-79dc-11ea-89c5-aa74e4bb4d97.png)

48.
![47](https://user-images.githubusercontent.com/62318423/78793175-3a885280-79dc-11ea-95a0-f500d34014c9.png)

49.
![48](https://user-images.githubusercontent.com/62318423/78793177-3bb97f80-79dc-11ea-914b-4bcf380a3131.png)

50.
![49](https://user-images.githubusercontent.com/62318423/78793152-33f9db00-79dc-11ea-9a40-ab6aa71ce921.png)

51.
![50](https://user-images.githubusercontent.com/62318423/78793159-35c39e80-79dc-11ea-95ae-4eaf9fb8d23c.png)

52.
![51](https://user-images.githubusercontent.com/62318423/78793162-36f4cb80-79dc-11ea-9e01-e4a537cf6330.png)

53.
![52](https://user-images.githubusercontent.com/62318423/78793165-378d6200-79dc-11ea-949e-02f475de5308.png)

54.
![53](https://user-images.githubusercontent.com/62318423/78793168-38be8f00-79dc-11ea-85fb-0c0198472dde.png)

55.
![54](https://user-images.githubusercontent.com/62318423/78793171-39efbc00-79dc-11ea-9dbf-de11d4b5824f.png)

56.
![56](https://user-images.githubusercontent.com/62318423/78793250-525fd680-79dc-11ea-8fcd-5f4635c8a955.png)

57.
![55](https://user-images.githubusercontent.com/62318423/78793220-4aa03200-79dc-11ea-85a7-f614fd4c04e0.png)

58.
![57](https://user-images.githubusercontent.com/62318423/78793234-4ecc4f80-79dc-11ea-9995-5b2779e99ba0.png)

59.
![58](https://user-images.githubusercontent.com/62318423/78793242-50961300-79dc-11ea-82cf-e206eff289d2.png)

60.
![59](https://user-images.githubusercontent.com/62318423/78793246-51c74000-79dc-11ea-84f6-4320dc3e67db.png)
