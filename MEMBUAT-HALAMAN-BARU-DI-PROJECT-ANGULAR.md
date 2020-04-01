**MEMBUAT HALAMAN BARU DI PROJECT ANGULAR**
Langkah-Langkah :
Pertama generate folder project dengan perintah ng new PROJECT_NAME. Perintah ini akan membuat folder project Angular Anda dengan cepat. Setelah membuat folder project, Angular CLI juga akan memasangkan kan dependensi yang dibutuhkan secara otomatis sehingga biasanya proses ini akan memakan waktu yang cukup lama tergantung pada kondisi dan kecepatan internet Anda.

Setelah proses diatas selesai berikutnya kita akan menjalankan project yang sudah dibuat dengan cara
// untuk pidah ke folder project
cd PROJECT_NAME

// untuk menjalankan project
ng serve
Buka peramban kesayangan Anda dan akses halaman http://localhost:4200/, jika semua langkah berjalan dengan lancar Anda akan dibawa ke halaman dasar project Angular Anda.

Project yang di-generate ini sudah termasuk dengan kemampuan hot reload ketika Anda mengubah file didalamnya.

Membuat Komponen Baru
Selain kemampuan men-generate folder awal, Angular-CLI juga bisa men-generate banyak hal di project Anda, seperti component.
untuk men-generate komponen Anda bisa menggunakan perintah

ng generate component my-new-component

// atau

ng g component my-new-component
Dengan cara semudah ini, maka kita sudah membuat component baru.

