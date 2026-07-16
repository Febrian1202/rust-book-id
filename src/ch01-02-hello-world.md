## Halo, Dunia! (Hello, World!)

Sekarang setelah Anda menginstal Rust, saatnya menulis program Rust pertama Anda.
Sudah menjadi tradisi ketika mempelajari bahasa baru untuk menulis program kecil yang
mencetak teks `Hello, world!` (Halo, dunia!) ke layar, jadi kita akan melakukan hal yang sama di sini!

> Catatan: Buku ini mengasumsikan keakraban dasar dengan baris perintah (command line). Rust tidak membuat
> tuntutan khusus tentang alat pengeditan Anda atau di mana kode Anda berada, jadi
> jika Anda lebih suka menggunakan IDE daripada baris perintah, silakan gunakan IDE favorit
> Anda. Banyak IDE sekarang memiliki tingkat dukungan Rust; periksa dokumentasi IDE
> untuk detailnya. Tim Rust telah berfokus pada pengaktifan dukungan IDE yang hebat
> melalui `rust-analyzer`. Lihat [Apendiks D][devtools]<!-- ignore -->
> untuk detail lebih lanjut.

<!-- Old headings. Do not remove or links may break. -->
<a id="creating-a-project-directory"></a>

### Penyiapan Direktori Proyek

Anda akan memulai dengan membuat direktori (folder) untuk menyimpan kode Rust Anda. Tidak masalah
bagi Rust di mana kode Anda berada, tetapi untuk latihan dan proyek dalam buku ini,
kami menyarankan untuk membuat direktori _projects_ (proyek) di direktori home Anda dan menyimpan semua
proyek Anda di sana.

Buka terminal dan masukkan perintah berikut untuk membuat direktori _projects_
dan direktori untuk proyek "Hello, world!" di dalam direktori _projects_.

Untuk Linux, macOS, dan PowerShell di Windows, masukkan ini:

```console
$ mkdir ~/projects
$ cd ~/projects
$ mkdir hello_world
$ cd hello_world
```

Untuk CMD Windows, masukkan ini:

```cmd
> mkdir "%USERPROFILE%\projects"
> cd /d "%USERPROFILE%\projects"
> mkdir hello_world
> cd hello_world
```

<!-- Old headings. Do not remove or links may break. -->
<a id="writing-and-running-a-rust-program"></a>

### Dasar-dasar Program Rust

Selanjutnya, buat file sumber (source file) baru dan panggil _main.rs_. File Rust selalu diakhiri dengan
ekstensi _.rs_. Jika Anda menggunakan lebih dari satu kata dalam nama file Anda,
konvensinya adalah menggunakan garis bawah (underscore) untuk memisahkannya. Misalnya, gunakan
_hello_world.rs_ daripada _helloworld.rs_.

Sekarang buka file _main.rs_ yang baru saja Anda buat dan masukkan kode pada Listing 1-1.

<Listing number="1-1" file-name="main.rs" caption="Program yang mencetak `Hello, world!`">

```rust
fn main() {
    println!("Hello, world!");
}
```

</Listing>

Simpan file dan kembali ke jendela terminal Anda di direktori
_~/projects/hello_world_. Di Linux atau macOS, masukkan perintah berikut
untuk mengkompilasi dan menjalankan file:

```console
$ rustc main.rs
$ ./main
Hello, world!
```

Di Windows, masukkan perintah `.\main` alih-alih `./main`:

```powershell
> rustc main.rs
> .\main
Hello, world!
```

Terlepas dari sistem operasi Anda, string `Hello, world!` harus tercetak ke
terminal. Jika Anda tidak melihat output ini, kembali ke
bagian ["Pemecahan Masalah"][troubleshooting]<!-- ignore --> dari bagian Instalasi
untuk cara mendapatkan bantuan.

Jika `Hello, world!` tercetak, selamat! Anda telah resmi menulis program Rust.
Itu membuat Anda menjadi programmer Rust—selamat datang!

<!-- Old headings. Do not remove or links may break. -->

<a id="anatomy-of-a-rust-program"></a>

### Anatomi Program Rust

Mari kita tinjau program "Hello, world!" ini secara mendetail. Berikut adalah bagian pertama dari
teka-teki ini:

```rust
fn main() {

}
```

Baris-baris ini mendefinisikan sebuah fungsi bernama `main`. Fungsi `main` itu spesial: Ini
selalu merupakan kode pertama yang berjalan di setiap program Rust yang dapat dieksekusi (executable). Di sini,
baris pertama mendeklarasikan fungsi bernama `main` yang tidak memiliki parameter dan tidak mengembalikan
apa pun. Jika ada parameter, mereka akan berada di dalam tanda kurung (`()`).

Isi fungsi dibungkus dalam `{}`. Rust membutuhkan tanda kurung kurawal di sekitar semua
isi fungsi. Adalah gaya yang baik (good style) untuk menempatkan kurung kurawal pembuka pada baris yang sama
dengan deklarasi fungsi, menambahkan satu spasi di antaranya.

> Catatan: Jika Anda ingin tetap berpegang pada gaya standar di seluruh proyek Rust, Anda dapat
> menggunakan alat pemformatan otomatis bernama `rustfmt` untuk memformat kode Anda dalam gaya
> tertentu (lebih lanjut tentang `rustfmt` di
> [Apendiks D][devtools]<!-- ignore -->). Tim Rust telah menyertakan alat ini
> dengan distribusi Rust standar, sama seperti `rustc`, jadi ini seharusnya sudah
> diinstal di komputer Anda!

Isi dari fungsi `main` menampung kode berikut:

```rust
println!("Hello, world!");
```

Baris ini melakukan semua pekerjaan dalam program kecil ini: Ini mencetak teks ke
layar. Ada tiga detail penting yang perlu diperhatikan di sini.

Pertama, `println!` memanggil macro Rust. Jika itu memanggil fungsi, itu
akan dimasukkan sebagai `println` (tanpa `!`). Macro Rust adalah cara menulis
kode yang menghasilkan kode untuk memperluas sintaks Rust, dan kita akan membahasnya lebih
detail di [Bab 20][ch20-macros]<!-- ignore -->. Untuk saat ini, Anda hanya perlu
tahu bahwa menggunakan `!` berarti Anda memanggil macro alih-alih fungsi biasa
dan bahwa macro tidak selalu mengikuti aturan yang sama dengan fungsi.

Kedua, Anda melihat string `"Hello, world!"`. Kami memberikan string ini sebagai argumen
ke `println!`, dan string tersebut dicetak ke layar.

Ketiga, kita mengakhiri baris dengan titik koma (`;`), yang menunjukkan bahwa
ekspresi ini sudah selesai, dan ekspresi berikutnya siap untuk dimulai. Sebagian besar baris kode Rust
diakhiri dengan titik koma.

<!-- Old headings. Do not remove or links may break. -->
<a id="compiling-and-running-are-separate-steps"></a>

### Kompilasi dan Eksekusi

Anda baru saja menjalankan program yang baru dibuat, jadi mari kita periksa setiap langkah dalam
prosesnya.

Sebelum menjalankan program Rust, Anda harus mengkompilasinya menggunakan kompiler Rust dengan
memasukkan perintah `rustc` dan memberikannya nama file sumber Anda, seperti
ini:

```console
$ rustc main.rs
```

Jika Anda memiliki latar belakang C atau C++, Anda akan menyadari bahwa ini mirip dengan `gcc`
atau `clang`. Setelah kompilasi berhasil, Rust mengeluarkan eksekusi biner (binary executable).

Di Linux, macOS, dan PowerShell di Windows, Anda dapat melihat file yang dapat dieksekusi dengan
memasukkan perintah `ls` di shell Anda:

```console
$ ls
main  main.rs
```

Di Linux dan macOS, Anda akan melihat dua file. Dengan PowerShell di Windows, Anda akan
melihat tiga file yang sama dengan yang Anda lihat menggunakan CMD. Dengan CMD di Windows, Anda
akan memasukkan yang berikut ini:

```cmd
> dir /B %= the /B option says to only show the file names =%
main.exe
main.pdb
main.rs
```

Ini menunjukkan file kode sumber dengan ekstensi _.rs_, file yang dapat dieksekusi
(_main.exe_ di Windows, tetapi _main_ di semua platform lain), dan, saat menggunakan
Windows, sebuah file yang berisi informasi debugging dengan ekstensi _.pdb_.
Dari sini, Anda menjalankan file _main_ atau _main.exe_, seperti ini:

```console
$ ./main # atau .\main di Windows
```

Jika _main.rs_ Anda adalah program "Hello, world!" Anda, baris ini mencetak `Hello,
world!` ke terminal Anda.

Jika Anda lebih akrab dengan bahasa dinamis, seperti Ruby, Python, atau
JavaScript, Anda mungkin tidak terbiasa mengkompilasi dan menjalankan program sebagai
langkah yang terpisah. Rust adalah bahasa yang _dikompilasi sebelum waktunya (ahead-of-time compiled)_, artinya Anda dapat
mengkompilasi program dan memberikan file yang dapat dieksekusi kepada orang lain, dan mereka dapat menjalankannya
bahkan tanpa menginstal Rust. Jika Anda memberi seseorang file _.rb_, _.py_, atau
_.js_, mereka harus menginstal implementasi Ruby, Python, atau JavaScript
(masing-masing). Tetapi dalam bahasa tersebut, Anda hanya memerlukan satu perintah untuk
mengkompilasi dan menjalankan program Anda. Semuanya adalah pertukaran (trade-off) dalam desain bahasa.

Hanya kompilasi dengan `rustc` tidak masalah untuk program sederhana, tetapi seiring dengan
berkembangnya proyek Anda, Anda akan ingin mengelola semua opsi dan membuatnya mudah untuk membagikan
kode Anda. Selanjutnya, kami akan memperkenalkan Anda pada alat Cargo, yang akan membantu Anda menulis
program Rust di dunia nyata.

[troubleshooting]: ch01-01-installation.html#troubleshooting
[devtools]: appendix-04-useful-development-tools.html
[ch20-macros]: ch20-05-macros.html


{{#quiz quizzes/ch01-02-hello-world.toml}}

