## Instalasi

Langkah pertama adalah menginstal Rust. Kita akan mengunduh Rust melalui `rustup`, sebuah
alat baris perintah untuk mengelola versi Rust dan alat terkait. Anda akan memerlukan
koneksi internet untuk mengunduh.

> Catatan: Jika Anda lebih suka tidak menggunakan `rustup` karena alasan tertentu, silakan lihat
> [Halaman Metode Instalasi Rust Lainnya][otherinstall] untuk lebih banyak opsi.

Langkah-langkah berikut menginstal versi stabil terbaru dari kompiler Rust.
Jaminan stabilitas Rust memastikan bahwa semua contoh dalam buku yang
dapat dikompilasi akan terus dikompilasi dengan versi Rust yang lebih baru. Outputnya mungkin
sedikit berbeda antar versi karena Rust sering kali meningkatkan pesan kesalahan dan
peringatan. Dengan kata lain, setiap versi Rust yang lebih baru dan stabil yang Anda instal menggunakan
langkah-langkah ini harus berfungsi seperti yang diharapkan dengan isi buku ini.

> ### Notasi Baris Perintah (Command Line Notation)
>
> Di bab ini dan di seluruh buku, kita akan menunjukkan beberapa perintah yang digunakan di
> terminal. Baris yang harus Anda masukkan di terminal semuanya dimulai dengan `$`. Anda
> tidak perlu mengetikkan karakter `$`; ini adalah prompt baris perintah yang ditampilkan untuk
> menunjukkan awal setiap perintah. Baris yang tidak dimulai dengan `$` biasanya
> menunjukkan output dari perintah sebelumnya. Selain itu, contoh khusus PowerShell
> akan menggunakan `>` alih-alih `$`.

### Menginstal `rustup` di Linux atau macOS

Jika Anda menggunakan Linux atau macOS, buka terminal dan masukkan perintah berikut:

```console
$ curl --proto '=https' --tlsv1.2 https://sh.rustup.rs -sSf | sh
```

Perintah ini mengunduh skrip dan memulai instalasi alat `rustup`,
yang menginstal versi stabil terbaru dari Rust. Anda mungkin diminta
untuk memasukkan kata sandi (password). Jika instalasi berhasil, baris berikut akan muncul:

```text
Rust is installed now. Great!
```

Anda juga akan membutuhkan sebuah _linker_, yang merupakan program yang digunakan Rust untuk menggabungkan
output kompilasinya ke dalam satu file. Kemungkinan besar Anda sudah memilikinya. Jika Anda mendapatkan
kesalahan linker, Anda harus menginstal kompiler C, yang biasanya akan menyertakan
linker. Kompiler C juga berguna karena beberapa paket Rust umum bergantung pada
kode C dan akan membutuhkan kompiler C.

Di macOS, Anda bisa mendapatkan kompiler C dengan menjalankan:

```console
$ xcode-select --install
```

Pengguna Linux pada umumnya harus menginstal GCC atau Clang, menurut
dokumentasi distribusinya. Misalnya, jika Anda menggunakan Ubuntu, Anda dapat menginstal
paket `build-essential`.

### Menginstal `rustup` di Windows

Di Windows, buka [https://www.rust-lang.org/tools/install][install]<!-- ignore
--> dan ikuti instruksi untuk menginstal Rust. Pada suatu titik di
instalasi, Anda akan diminta untuk menginstal Visual Studio. Ini menyediakan
linker dan pustaka asli (native libraries) yang dibutuhkan untuk mengkompilasi program. Jika Anda membutuhkan bantuan lebih lanjut
dengan langkah ini, lihat
[https://rust-lang.github.io/rustup/installation/windows-msvc.html][msvc]<!--
ignore -->.

Sisa buku ini menggunakan perintah yang berfungsi di _cmd.exe_ dan PowerShell.
Jika ada perbedaan spesifik, kami akan menjelaskan mana yang harus digunakan.

### Pemecahan Masalah (Troubleshooting)

Untuk memeriksa apakah Anda telah menginstal Rust dengan benar, buka shell dan masukkan baris
ini:

```console
$ rustc --version
```

Anda akan melihat nomor versi, commit hash, dan tanggal commit untuk versi stabil
terbaru yang telah dirilis, dalam format berikut:

```text
rustc x.y.z (abcabcabc yyyy-mm-dd)
```

Jika Anda melihat informasi ini, Anda telah berhasil menginstal Rust! Jika Anda tidak
melihat informasi ini, periksa apakah Rust berada dalam variabel sistem `%PATH%` Anda
sebagai berikut.

Di Windows CMD, gunakan:

```console
> echo %PATH%
```

Di PowerShell, gunakan:

```powershell
> echo $env:Path
```

Di Linux dan macOS, gunakan:

```console
$ echo $PATH
```

Jika semuanya benar dan Rust masih belum berfungsi, ada sejumlah
tempat di mana Anda bisa mendapatkan bantuan. Cari tahu cara menghubungi sesama Rustacean (julukan
konyol yang kami sebut untuk diri kami sendiri) di [halaman komunitas][community].

### Memperbarui (Updating) dan Menghapus Instalasi (Uninstalling)

Setelah Rust diinstal melalui `rustup`, memperbarui ke versi yang baru dirilis
sangatlah mudah. Dari shell Anda, jalankan skrip pembaruan berikut:

```console
$ rustup update
```

Untuk menghapus instalasi Rust dan `rustup`, jalankan skrip uninstall berikut dari
shell Anda:

```console
$ rustup self uninstall
```

<!-- Old headings. Do not remove or links may break. -->
<a id="local-documentation"></a>

### Membaca Dokumentasi Lokal

Instalasi Rust juga mencakup salinan lokal dari dokumentasi sehingga
Anda dapat membacanya secara offline. Jalankan `rustup doc` untuk membuka dokumentasi lokal
di peramban (browser) Anda.

Kapan pun suatu tipe atau fungsi disediakan oleh pustaka standar dan Anda tidak
yakin apa yang dilakukannya atau cara menggunakannya, gunakan dokumentasi antarmuka pemrograman aplikasi
(API) untuk mencari tahu!

<!-- Old headings. Do not remove or links may break. -->
<a id="text-editors-and-integrated-development-environments"></a>

### Menggunakan Editor Teks dan IDE

Buku ini tidak membuat asumsi tentang alat apa yang Anda gunakan untuk menulis kode Rust.
Hampir semua editor teks dapat menyelesaikan pekerjaan ini! Namun, banyak editor teks dan
lingkungan pengembangan terintegrasi (IDE) memiliki dukungan bawaan untuk Rust. Anda
selalu dapat menemukan daftar terbaru yang cukup lengkap dari banyak editor dan IDE di [halaman alat (tools)
][tools] di situs web Rust.

### Bekerja Offline dengan Buku Ini

Dalam beberapa contoh, kami akan menggunakan paket Rust selain dari pustaka standar. Untuk
mengerjakan contoh-contoh tersebut, Anda harus memiliki koneksi internet
atau telah mengunduh dependensi tersebut sebelumnya. Untuk mengunduh
dependensi sebelumnya, Anda dapat menjalankan perintah berikut. (Kami akan menjelaskan
apa itu `cargo` dan apa fungsi dari masing-masing perintah ini secara detail nanti.)

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:

* ch02-00-guessing-game-tutorial.md
* ch07-04-bringing-paths-into-scope-with-the-use-keyword.md
* ch14-03-cargo-workspaces.md
-->

```console
$ cargo new get-dependencies
$ cd get-dependencies
$ cargo add rand@0.10.1 trpl@0.2.0
```

Ini akan meng-cache unduhan untuk paket-paket ini sehingga Anda tidak perlu
mengunduhnya lagi nanti. Setelah Anda menjalankan perintah ini, Anda tidak perlu menyimpan folder
`get-dependencies`. Jika Anda telah menjalankan perintah ini, Anda dapat menggunakan bendera (flag)
`--offline` dengan semua perintah `cargo` di sisa buku ini untuk menggunakan versi
cache tersebut daripada mencoba menggunakan jaringan.

[otherinstall]: https://forge.rust-lang.org/infra/other-installation-methods.html
[install]: https://www.rust-lang.org/tools/install
[msvc]: https://rust-lang.github.io/rustup/installation/windows-msvc.html
[community]: https://www.rust-lang.org/community
[tools]: https://www.rust-lang.org/tools


{{#quiz quizzes/ch01-01-installation.toml}}

