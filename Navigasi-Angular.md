ada pertemuan ini saya membuat navigasi pada angular di windows:

1.Halaman baru pada angular
2.Navigasi untuk mengarahkan ke halaman baru itu.

 berikut langkah-langkahnya:

1.Tahap pertama kita melakukan perintah (ng g component pages/praktikum1) untuk mengawali membuat isi baru dalam pages. 

![image](https://user-images.githubusercontent.com/62324153/78119468-af82e780-7432-11ea-8c76-b62eded91036.png)


2.Kedua Kita Melakukan Perintah sama (ng generate component pages/praktikum2)


![image](https://user-images.githubusercontent.com/62324153/78119481-b7db2280-7432-11ea-953e-cbac622de155.png)

3.Ketiga Masukan Kembali perintah di atas dengan mengganti namannya menjadi praktikum3


![image](https://user-images.githubusercontent.com/62324153/78119510-c1fd2100-7432-11ea-9687-4a0259b0d892.png)

4.Ketika sudah selesai dan tampil isi pages baru dengan nama(praktikum1,2,3) lalu kita cek isinya apakah sesuai

![image](https://user-images.githubusercontent.com/62324153/78119835-36d05b00-7433-11ea-8b69-b4892414590c.png)


5.Kemudian kita membuka (app-routing.module.ts) seperti dibawah ini. 

![image](https://user-images.githubusercontent.com/62324153/78119967-68492680-7433-11ea-91b5-3b9f680b71e1.png)

6.Lalu pada bagian (app-routing.module.ts)ini kita membuat path baru dengan nama path 'praktikum1','praktikum2','praktikum3' dan component: Praktikum1Component.,component: Praktikum2Component.,component: Praktikum3Component. seperti gambar dibawah ini.

![image](https://user-images.githubusercontent.com/62324153/78120227-bfe79200-7433-11ea-962d-f8039df77090.png)

7.Setelah membuat path baru kemudian kita melakukan import baru seperti gambar dibawah ini, yang sudah saya tandai,untuk mengambil importnya kita masuk di (app.module.ts) seperti gamabr di bawawh.

![image](https://user-images.githubusercontent.com/62324153/78120365-076e1e00-7434-11ea-86c5-3a773c4065b6.png)



![image](https://user-images.githubusercontent.com/62324153/78120409-1b198480-7434-11ea-9765-1df09b405b96.png)

8.Kita buka pada bagian (halaman-utama.html) disini kita membuat bagian yang akan kita bikin link. Seperti dibawah ini.

![image](https://user-images.githubusercontent.com/62324153/78120509-4d2ae680-7434-11ea-8a72-5ecf23eab086.png)

9.Pada bagian ini masih sama pada langkah sebelumnya kita tambhakan perintah sedikit.

![image](https://user-images.githubusercontent.com/62324153/78120623-7b102b00-7434-11ea-9f8f-22c9990df8a4.png)

10.Dan Disini Saya akan Menapilkan beberapa hasilnya
![image](https://user-images.githubusercontent.com/62324153/78126506-d6deb200-743c-11ea-9c30-f5220081c20a.png)

![image](https://user-images.githubusercontent.com/62324153/78126554-e4943780-743c-11ea-8a83-3db19adfc088.png)

![image](https://user-images.githubusercontent.com/62324153/78126596-f249bd00-743c-11ea-8daf-fa571d752729.png)


KURANG LEBIH SEPERTI ITU Yang saya Dapat Paprkan Mohon MAaf kalo Ada Kesalahan


