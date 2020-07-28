All Hail, di pertemuan kali ini saya akan langkah langkah membuat aplikasi menggunakan angular dan CodeIgniter. Beberapa software yang dibutuhkan sebelum memulai adalah Node Js, Angular CLI, Material for design , dan xampp Membuat Aplikasi dengan menggunakan Angular dan CI, oke lets check down below

### Episode 1 membuat front end (angular)

## pertama seperti biasa membuat file project didalam cmd, setelah itu membuat component login dan Admin. lakukan langkahya dengan menggunakan perintah ng g c login dan ng g c admni seperti dibawah didalam cmd.Maka akan tercipta dua file yang ada didalam projek

![](https://user-images.githubusercontent.com/62318114/88668532-5479ac80-d115-11ea-9cb5-ef7d9ecf5955.PNG)

## Kemudian sesuaikan material design nya dengan perintah ng add @angular/material, setelat instal lalu kita membuat folder material yang berisikan material.ts, beberapa komponen material angular.

![](https://user-images.githubusercontent.com/62318114/88668539-55aad980-d115-11ea-9031-0931236fca34.PNG)

## Kemudian buka app.module.ts dan tambahkan module material desain yang sudah kita buat, sesuaikan seperti dibawah

![](https://user-images.githubusercontent.com/62318114/88668541-56437000-d115-11ea-96b3-a7579b0d1faa.PNG)

## Sedikit perubahan routing agar mempermudahkan navigasi antar halaman, masukkan kode seperti dibawah ini

![](https://user-images.githubusercontent.com/62318114/88668542-57749d00-d115-11ea-8d08-e772886a82d7.PNG)

## Lalu membuat desain halaman utamanya sesuai yang diinginkan, didalam file app.component.html. sesuaikan kode seperti dibawah ini

![](https://user-images.githubusercontent.com/62318114/88668544-580d3380-d115-11ea-9e88-1e15459afa0e.PNG)

## Kemudian lanjut ke file login-component.html nya unutk membuat tampilan login form yang sederhana. Sesuaikan kodenya seperti dibawah ini

![](https://user-images.githubusercontent.com/62318114/88668547-58a5ca00-d115-11ea-9bc8-58e76e671fe4.PNG)

## Untuk mengaturnya jangan lupa untuk sesuaikan kode nya didalam css nya speerti dibawah ini

![](https://user-images.githubusercontent.com/62320683/88566909-ebd0f800-d060-11ea-8496-19b899fffcc3.PNG)

## Selanjutnya sesuaikan lagi kode yang berada di app.module.ts seperti kode dibawah ini

![](https://user-images.githubusercontent.com/62318114/88668541-56437000-d115-11ea-96b3-a7579b0d1faa.PNG)

## Selanjutnya bagian file login.component.ts untuk menambahkan fungsi agar bisa terhubung ke admin nantinya. Masukkan kodenya seperti dibawah ini

![](https://user-images.githubusercontent.com/62318114/88668491-4b88db00-d115-11ea-9463-e564c92f092f.PNG)

## Masuk bagian file admin.comopnet.html untuk mengatur tampilan halamannya

![](https://user-images.githubusercontent.com/62318114/88668499-4cba0800-d115-11ea-97aa-330a17854d9a.PNG)

## Setelah itu sesuaikan pada file admin.componen.css nya agar bisa tersusun rapi

![](https://user-images.githubusercontent.com/62318114/88668501-4deb3500-d115-11ea-99b9-f1b1c6e46bb8.PNG)

## Selanjutnya kita akan membuat dialog untuk menambahkan data / kegiatan. Lakukan dengan perintah ng g c tambah-data, lalu buka bagian file tambah-data.component.html dan tambahkan kode berikut untuk mengatur tampilannya

![](https://user-images.githubusercontent.com/62318114/88668504-4e83cb80-d115-11ea-9010-6565a5efa81a.PNG)

## Kemudian update kode yang ada di bagian app.module.ts seperti dibawah ini

![](https://user-images.githubusercontent.com/62318114/88668541-56437000-d115-11ea-96b3-a7579b0d1faa.PNG)

### Episode 2 Bagian dua Membuat bagian back end (CI)

## Pindahkan File CI Ke htdocs didalam xampp, Mengatur Koneksi HTTP Angular. masukkan kodenya seperti dibawah ini

![](https://user-images.githubusercontent.com/62318114/88668541-56437000-d115-11ea-96b3-a7579b0d1faa.PNG)

## Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.

![](https://user-images.githubusercontent.com/62318114/88668505-4f1c6200-d115-11ea-8cd8-574813375289.png)

## Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Sesuaikan kode berikut ini pada file api.service.ts

![](https://user-images.githubusercontent.com/62318114/88668507-4fb4f880-d115-11ea-9083-1394b47f490a.png)

## Setelah itu, memanggil data pada server melalui komponen admin.component.ts. Sesuaikan kode berikut ini pada file admin.component.ts

![](https://user-images.githubusercontent.com/62318114/88668509-4fb4f880-d115-11ea-9934-53434fc53cd6.PNG)

## Hubungkan database kedalam file database yang sudah kita buat didalam file config database

![](https://user-images.githubusercontent.com/62318114/88668514-50e62580-d115-11ea-8938-4e172a259b3c.PNG)

## Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

![](https://user-images.githubusercontent.com/62320683/88571578-0fe40780-d068-11ea-9899-1fa2af42985e.PNG)

## Hasil

![](https://user-images.githubusercontent.com/62318114/88669347-5e4fdf80-d116-11ea-94a6-edfa3247c01e.png)

![](https://user-images.githubusercontent.com/62318114/88669352-5f810c80-d116-11ea-938d-396c6be1ddb6.png)

### TERIMA KASIH
