## Halo, Cargo! (Hello, Cargo!)

Cargo adalah sistem pembuat (build system) dan manajer paket (package manager) Rust. Sebagian besar Rustacean menggunakan alat ini
untuk mengelola proyek Rust mereka karena Cargo menangani banyak tugas untuk Anda,
seperti membangun (building) kode Anda, mengunduh pustaka tempat kode Anda bergantung, dan
membangun pustaka tersebut. (Kami menyebut pustaka yang dibutuhkan kode Anda
_dependensi_.)

Program Rust yang paling sederhana, seperti yang telah kita tulis sejauh ini, tidak memiliki
dependensi. Jika kita membangun proyek "Hello, world!" dengan Cargo, proyek itu
hanya akan menggunakan bagian dari Cargo yang menangani pembuatan kode Anda. Saat Anda menulis
program Rust yang lebih kompleks, Anda akan menambahkan dependensi, dan jika Anda memulai sebuah proyek
menggunakan Cargo, menambahkan dependensi akan jauh lebih mudah untuk dilakukan.

Karena sebagian besar proyek Rust menggunakan Cargo, sisa buku ini
mengasumsikan bahwa Anda juga menggunakan Cargo. Cargo sudah terinstal dengan Rust jika Anda
menggunakan penginstal resmi yang dibahas dalam
bagian ["Instalasi"][installation]<!-- ignore -->. Jika Anda menginstal Rust
melalui cara lain, periksa apakah Cargo telah terinstal dengan memasukkan perintah
berikut di terminal Anda:

```console
$ cargo --version
```

Jika Anda melihat nomor versi, Anda memilikinya! Jika Anda melihat kesalahan, seperti `command
not found`, lihat dokumentasi untuk metode penginstalan Anda untuk
menentukan cara menginstal Cargo secara terpisah.

### Membuat Proyek dengan Cargo

Mari kita buat proyek baru menggunakan Cargo dan melihat perbedaannya dari
proyek "Hello, world!" awal kita. Navigasikan kembali ke direktori _projects_ Anda
(atau di mana pun Anda memutuskan untuk menyimpan kode Anda). Kemudian, pada sistem operasi apa pun,
jalankan perintah berikut:

```console
$ cargo new hello_cargo
$ cd hello_cargo
```

Perintah pertama membuat direktori baru dan proyek bernama _hello_cargo_.
Kami menamai proyek kami _hello_cargo_, dan Cargo membuat filenya di
direktori dengan nama yang sama.

Masuk ke dalam direktori _hello_cargo_ dan daftarkan (list) filenya. Anda akan melihat bahwa Cargo
telah membuatkan dua file dan satu direktori untuk kita: sebuah file _Cargo.toml_ dan sebuah
direktori _src_ dengan file _main.rs_ di dalamnya.

Ini juga telah menginisialisasi repositori Git baru beserta file _.gitignore_.
File Git tidak akan dihasilkan jika Anda menjalankan `cargo new` di dalam repositori
Git yang sudah ada; Anda dapat mengesampingkan perilaku ini dengan menggunakan `cargo new --vcs=git`.

> Catatan: Git adalah sistem kontrol versi (version control system) yang umum. Anda dapat mengubah `cargo new` untuk
> menggunakan sistem kontrol versi yang berbeda atau tanpa sistem kontrol versi dengan menggunakan
> bendera (flag) `--vcs`. Jalankan `cargo new --help` untuk melihat opsi yang tersedia.

Buka _Cargo.toml_ di editor teks pilihan Anda. Seharusnya terlihat mirip dengan
kode pada Listing 1-2.

<Listing number="1-2" file-name="Cargo.toml" caption="Isi *Cargo.toml* yang dihasilkan oleh `cargo new`">

```toml
[package]
name = "hello_cargo"
version = "0.1.0"
edition = "2024"

[dependencies]
```

</Listing>

File ini dalam format [_TOML_][toml]<!-- ignore --> (_Tom’s Obvious, Minimal
Language_), yang merupakan format konfigurasi Cargo.

Baris pertama, `[package]`, adalah judul bagian yang menunjukkan bahwa
pernyataan berikut mengonfigurasi sebuah paket. Saat kita menambahkan lebih banyak informasi ke
file ini, kita akan menambahkan bagian lainnya.

Tiga baris berikutnya menetapkan informasi konfigurasi yang dibutuhkan Cargo untuk mengkompilasi
program Anda: nama, versi, dan edisi Rust yang digunakan. Kita akan membahas
tentang kunci `edition` di [Apendiks E][appendix-e]<!-- ignore -->.

Baris terakhir, `[dependencies]`, adalah awal dari bagian bagi Anda untuk mendaftarkan dependensi apa pun
dari proyek Anda. Di Rust, paket kode disebut sebagai
_crates_. Kita tidak akan membutuhkan crates lain untuk proyek ini, tetapi kita akan membutuhkannya di
proyek pertama di Bab 2, jadi kita akan menggunakan bagian dependencies ini saat itu.

Sekarang buka _src/main.rs_ dan lihatlah:

<span class="filename">Nama file: src/main.rs</span>

```rust
fn main() {
    println!("Hello, world!");
}
```

Cargo telah membuatkan program "Hello, world!" untuk Anda, sama seperti yang
kita tulis di Listing 1-1! Sejauh ini, perbedaan antara proyek kita dan
proyek yang dihasilkan Cargo adalah bahwa Cargo menempatkan kode di direktori _src_,
dan kita memiliki file konfigurasi _Cargo.toml_ di direktori teratas.

Cargo mengharapkan file sumber Anda berada di dalam direktori _src_. Direktori proyek tingkat teratas
hanya untuk file README, informasi lisensi,
file konfigurasi, dan apa pun yang tidak terkait dengan kode Anda. Menggunakan Cargo
membantu Anda mengatur proyek Anda. Ada tempat untuk semuanya, dan
semuanya ada pada tempatnya.

Jika Anda memulai proyek yang tidak menggunakan Cargo, seperti yang kita lakukan dengan proyek "Hello,
world!", Anda dapat mengonversinya ke proyek yang menggunakan Cargo. Pindahkan
kode proyek ke dalam direktori _src_ dan buat file _Cargo.toml_ yang sesuai.
Salah satu cara mudah untuk mendapatkan file _Cargo.toml_ itu adalah dengan menjalankan `cargo init`, yang
akan membuatnya untuk Anda secara otomatis.

### Membangun (Building) dan Menjalankan Proyek Cargo

Sekarang mari kita lihat apa perbedaannya ketika kita membangun dan menjalankan program "Hello, world!"
dengan Cargo! Dari direktori _hello_cargo_ Anda, bangun proyek Anda dengan
memasukkan perintah berikut:

```console
$ cargo build
   Compiling hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 2.85 secs
```

Perintah ini membuat file yang dapat dieksekusi di _target/debug/hello_cargo_ (atau
_target\debug\hello_cargo.exe_ di Windows) daripada di direktori Anda saat ini.
Karena build default adalah build debug, Cargo meletakkan binernya di
sebuah direktori bernama _debug_. Anda dapat menjalankan file yang dapat dieksekusi ini dengan perintah:

```console
$ ./target/debug/hello_cargo # atau .\target\debug\hello_cargo.exe di Windows
Hello, world!
```

Jika semuanya berjalan lancar, `Hello, world!` harus tercetak ke terminal. Menjalankan `cargo
build` untuk pertama kalinya juga menyebabkan Cargo membuat file baru di
tingkat teratas: _Cargo.lock_. File ini melacak versi persis dari
dependensi dalam proyek Anda. Proyek ini tidak memiliki dependensi, sehingga
filenya agak kosong. Anda tidak akan pernah perlu mengubah file ini secara manual; Cargo
mengelola isinya untuk Anda.

Kita baru saja membangun proyek dengan `cargo build` dan menjalankannya dengan
`./target/debug/hello_cargo`, tetapi kita juga dapat menggunakan `cargo run` untuk mengkompilasi
kode dan kemudian menjalankan executable yang dihasilkan semuanya dalam satu perintah:

```console
$ cargo run
    Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
     Running `target/debug/hello_cargo`
Hello, world!
```

Menggunakan `cargo run` lebih nyaman daripada harus mengingat untuk menjalankan `cargo
build` dan kemudian menggunakan seluruh jalur ke biner, sehingga sebagian besar pengembang menggunakan `cargo
run`.

Perhatikan bahwa kali ini kita tidak melihat output yang menunjukkan bahwa Cargo sedang mengkompilasi
`hello_cargo`. Cargo mengetahui bahwa file-filenya belum berubah, sehingga tidak
membangun ulang (rebuild) tetapi hanya menjalankan binernya. Jika Anda telah memodifikasi kode sumber Anda, Cargo
akan membangun ulang proyek tersebut sebelum menjalankannya, dan Anda akan melihat output
ini:

```console
$ cargo run
   Compiling hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 0.33 secs
     Running `target/debug/hello_cargo`
Hello, world!
```

Cargo juga menyediakan perintah bernama `cargo check`. Perintah ini dengan cepat memeriksa
kode Anda untuk memastikannya dapat dikompilasi tetapi tidak menghasilkan file yang dapat dieksekusi:

```console
$ cargo check
   Checking hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 0.32 secs
```

Mengapa Anda tidak menginginkan file yang dapat dieksekusi? Sering kali, `cargo check` jauh lebih cepat daripada
`cargo build` karena melewati langkah menghasilkan file yang dapat dieksekusi. Jika Anda
terus-menerus memeriksa pekerjaan Anda saat menulis kode, menggunakan `cargo check` akan
mempercepat proses untuk memberi tahu Anda jika proyek Anda masih bisa dikompilasi! Karena
itu, banyak Rustacean menjalankan `cargo check` secara berkala saat mereka menulis
program mereka untuk memastikannya dapat dikompilasi. Kemudian, mereka menjalankan `cargo build` ketika mereka
siap menggunakan file executable.

Mari kita rangkum apa yang telah kita pelajari sejauh ini tentang Cargo:

- Kita dapat membuat proyek menggunakan `cargo new`.
- Kita dapat membangun proyek menggunakan `cargo build`.
- Kita dapat membangun dan menjalankan proyek dalam satu langkah menggunakan `cargo run`.
- Kita dapat membangun proyek tanpa menghasilkan biner untuk memeriksa kesalahan menggunakan
  `cargo check`.
- Alih-alih menyimpan hasil pembuatan di direktori yang sama dengan kode kita,
  Cargo menyimpannya di dalam direktori _target/debug_.

Keuntungan tambahan dari menggunakan Cargo adalah perintah-perintahnya sama tidak
peduli sistem operasi mana yang Anda gunakan. Jadi, pada titik ini, kami tidak akan
lagi memberikan instruksi spesifik untuk Linux dan macOS dibandingkan Windows.

### Membangun untuk Rilis (Release)

Ketika proyek Anda akhirnya siap untuk dirilis, Anda dapat menggunakan `cargo build
--release` untuk mengkompilasinya dengan optimasi. Perintah ini akan membuat
file yang dapat dieksekusi di _target/release_ alih-alih di _target/debug_. Optimasi
membuat kode Rust Anda berjalan lebih cepat, tetapi menyalakannya akan memperpanjang waktu yang dibutuhkan
program Anda untuk dikompilasi. Inilah sebabnya mengapa ada dua profil berbeda: satu
untuk pengembangan, ketika Anda ingin membangun ulang dengan cepat dan sering, dan satu lagi untuk
membangun program akhir yang akan Anda berikan kepada pengguna yang tidak akan dibangun ulang
berulang kali dan yang akan berjalan secepat mungkin. Jika Anda sedang melakukan benchmarking (mengukur kinerja)
waktu berjalan kode Anda, pastikan untuk menjalankan `cargo build --release` dan benchmark dengan
executable di _target/release_.

<!-- Old headings. Do not remove or links may break. -->
<a id="cargo-as-convention"></a>

### Memanfaatkan Konvensi Cargo

Dengan proyek sederhana, Cargo tidak memberikan banyak nilai lebih daripada sekadar menggunakan
`rustc`, tetapi itu akan membuktikan nilainya saat program Anda menjadi lebih rumit.
Setelah program berkembang menjadi beberapa file atau membutuhkan dependensi, jauh lebih mudah untuk
membiarkan Cargo mengoordinasikan build.

Meskipun proyek `hello_cargo` sederhana, ia sekarang menggunakan banyak alat permesinan nyata
yang akan Anda gunakan di sisa karier Rust Anda. Faktanya, untuk mengerjakan proyek
yang ada, Anda dapat menggunakan perintah berikut untuk check out kodenya
menggunakan Git, mengubah direktori ke proyek tersebut, dan membangunnya (build):

```console
$ git clone example.org/someproject
$ cd someproject
$ cargo build
```

Untuk informasi lebih lanjut tentang Cargo, periksa [dokumentasinya][cargo].

## Ringkasan (Summary)

Anda sudah memulai perjalanan Rust Anda dengan sangat baik! Dalam bab ini, Anda
telah mempelajari cara:

- Menginstal versi stabil terbaru dari Rust menggunakan `rustup`.
- Memperbarui ke versi Rust yang lebih baru.
- Membuka dokumentasi yang diinstal secara lokal.
- Menulis dan menjalankan program "Hello, world!" langsung menggunakan `rustc`.
- Membuat dan menjalankan proyek baru menggunakan konvensi Cargo.

Ini adalah saat yang tepat untuk membangun program yang lebih substansial untuk membiasakan diri membaca
dan menulis kode Rust. Jadi, di Bab 2, kita akan membangun program permainan tebak-tebakan.
Jika Anda lebih suka memulai dengan mempelajari bagaimana konsep pemrograman umum bekerja di
Rust, lihat Bab 3 dan kemudian kembali ke Bab 2.

[installation]: ch01-01-installation.html#installation
[toml]: https://toml.io
[appendix-e]: appendix-05-editions.html
[cargo]: https://doc.rust-lang.org/cargo/


{{#quiz quizzes/ch01-03-hello-cargo.toml}}

