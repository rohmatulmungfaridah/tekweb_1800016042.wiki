Silahkan buka file .angular-cli.json
Setelah selesai, silahkan buka app.module.ts di dalam folder src/app, 
Lalu kita memerlukan import pada bagian annotation @NgModule
Langkah selanjutnya kita akan coba membuat 2 component, dimana nanti 2 component ini yang akan kita gunakan untuk kebutuhan routing. Disini penulis akan mencoba membuat 2 component yaitu not-found dan dashboard. Untuk membuat component silahkan jalankan perintah berikut.
Untuk melakukan setting routing, silahkan buat sebuah file di dalam folder src/app dengan nama app.routing.module.ts. Lalu silahkan masukkan codingan.
Nah kemudian silahkan buka file app.module.ts, silahkan ubah codingan.
Nah dapat dilihat pada source code diatas, bahwa component yang tadi nya telah diregister telah dipindahkan ke file app.routing.module.ts. Langkah selanjutnya kita harus mendeklarasikan routing nya pada file app.component.html, silahkan ubah codingan nya.
Agar halaman nya tampil maka dibutuhkan css tambahan,silahkan buka file index.html di dalam folder src lalu silahkan ubah.
Lihat pada gambar di bawah.
![1 1](https://user-images.githubusercontent.com/62323333/78147076-35b42380-745d-11ea-9f36-21beff492832.png)
![2](https://user-images.githubusercontent.com/62323333/78147054-2f25ac00-745d-11ea-994f-ab007605bd25.png)

