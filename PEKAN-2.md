LANGKAH-LANGKAH
1. MEMBUAT APLIKASI ANGULAR


Pastikan PC/Komputer sudah terinstall NodeJS dan Angular.
Membuat project baru Angular, bukalah Command Prompt (CMD) lalu ketikkan ng new trip-app. Pada saat akan proses pembuatan project akan muncul pertanyaan Would you like to add Angular routing? (y/N) maka ketik y lalu enter, untuk membuat Angular Routing yang berfungsi untuk mengatur navigasi halaman.
Kemudian akan muncul pertanyaan Which stylesheet format would you like to use? maka pilihlah CSS untuk membuat pengaturan style desain menggunakan CSS. (DISINI SAYA LUPA SS)

2. Setelah itu masuk kedalam folder aplikasi Angular dengan menuliskan perintah cd project-uas dan untuk menjalankan project maka ketiklah perintah ng s --open atau bisa juga ng serve lalu ketik y seperti pada gambar berikut.

3. 

Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita harus paham struktur file pada Angular. Struktur file pada Angular adalah sebagai berikut.

    app-routing-module.ts untuk mengatur navigasi.
    app.component.css untuk membuat style desain user interface
    app.component.html untuk membuat desain user interface.
    app.component.spec.ts
    app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
    app.module.ts adalah file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.

Memasang Template

    Menambahkan material desain ke dalam project Angular dengan perintah ng add @angular/material, untuk material desain dapat diakses melalui http://material.angular.io. Jika server sebelumnya masih berjalan, tekan Ctrl+C untuk menghentikan server Angular yang berjalan dan prosesnya seperti gambar berikut ini.
4. Membuat Modul

    Sesuai dengan desain aplikasi yang akan dibuat maka akan terdapat dua modul yaitu :
        AppModule (sudah dibuat secara default)
        AplikasiProdukModule

    Untuk membuat module tersebut jalankan perintah berikut ng g module aplikasi-produk.
nanti akan muncul langsung di vscodenya

![image](https://user-images.githubusercontent.com/83333291/121785534-77edfe80-cbe4-11eb-8a36-a3d064147759.png)

5. Membuat Halaman Baru

    Pertama buatlah halaman login dimana ini berfungsi untuk mengatur ke halaman mana pengguna akan diarahkan. Halaman login ter-registrasi dalam modul AppModule. Jalankan perintah ng g c login sebagai berikut.

    Selanjutnya kita akan membuat halaman baru untuk halaman utama aplikasi-produk. Jalankan perintah ng g c aplikasi-produk sebagai berikut.
6. Untuk detail-produk ketikkan perintah ng g c aplikasi-produk/detail-produk.
7.Karena kita menggunakan beberapa modul dalam aplikasi ini, maka kita perlu membuat file khusus untuk memasang material desain yang nantinya dapat di masukkan kedalam modul-modul yang kita buat. Tujuannya adalah agar kita tidak menyisipkan perintah import yang terlalu banyak dan berulang-ulang.
8. Mengatur Router

    Tahap berikutnya adalah mengatur routing untuk semua halaman. Setiap aplikasi dijalankan maka sebenarnya secara default akan mengarah ke halaman cover.component.ts Oleh sebab itu, file HTML terkait yakni app.component.html akan menjadi kontainer utama aplikasi. Sehingga dalam file tersebut harus dimasukkan yang digunakan sebagai sarana untuk menampilkan halaman-halaman lain

![image](https://user-images.githubusercontent.com/83333291/121785489-32c9cc80-cbe4-11eb-955b-bd9c24f593d3.png)

kemudian kita langsung run dan akan muncul seperti ini. 

![image](https://user-images.githubusercontent.com/83333291/121785561-b4b9f580-cbe4-11eb-8cc1-e4de5f73660b.png)

