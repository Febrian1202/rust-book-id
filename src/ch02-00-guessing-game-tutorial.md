# Memprogram Permainan Tebak Angka

Mari selami Rust dengan mengerjakan proyek langsung (hands-on) bersama-sama! Bab ini
memperkenalkan Anda pada beberapa konsep umum Rust dengan menunjukkan kepada Anda cara menggunakannya
dalam program nyata. Anda akan belajar tentang `let`, `match`, metode (methods), fungsi terkait
(associated functions), crate eksternal, dan banyak lagi! Pada bab-bab selanjutnya, kita akan menjelajahi
ide-ide ini secara lebih mendetail. Pada bab ini, Anda hanya akan mempraktikkan hal-hal
mendasarnya.

Kita akan mengimplementasikan masalah pemrograman pemula yang klasik: permainan tebak angka (guessing game). Begini
cara kerjanya: Program akan menghasilkan bilangan bulat (integer) acak antara 1 dan 100. Kemudian
program akan meminta pemain untuk memasukkan tebakan. Setelah tebakan dimasukkan,
program akan menunjukkan apakah tebakan tersebut terlalu rendah atau terlalu tinggi. Jika tebakannya
benar, permainan akan mencetak pesan ucapan selamat dan keluar.

## Menyiapkan Proyek Baru

Untuk menyiapkan proyek baru, pergi ke direktori _projects_ yang Anda buat di
Bab 1 dan buat proyek baru menggunakan Cargo, seperti ini:

```console
$ cargo new guessing_game
$ cd guessing_game
```

Perintah pertama, `cargo new`, mengambil nama proyek (`guessing_game`)
sebagai argumen pertama. Perintah kedua mengubah lokasi ke direktori
proyek baru.

Lihatlah file _Cargo.toml_ yang dihasilkan:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial
rm -rf no-listing-01-cargo-new
cargo new no-listing-01-cargo-new --name guessing_game
cd no-listing-01-cargo-new
cargo run > output.txt 2>&1
cd ../../..
-->

<span class="filename">Nama file: Cargo.toml</span>

```toml
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/Cargo.toml}}
```

Seperti yang Anda lihat di Bab 1, `cargo new` menghasilkan program "Hello, world!" untuk
Anda. Periksa file _src/main.rs_:

<span class="filename">Nama file: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/src/main.rs}}
```

Sekarang mari kompilasi program "Hello, world!" ini dan menjalankannya dalam langkah yang sama
menggunakan perintah `cargo run`:

```console
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-01-cargo-new/output.txt}}
```

Perintah `run` berguna ketika Anda perlu melakukan iterasi proyek dengan cepat,
seperti yang akan kita lakukan dalam permainan ini, menguji setiap iterasi dengan cepat sebelum beralih ke
iterasi berikutnya.

Buka kembali file _src/main.rs_. Anda akan menulis semua kode di dalam file ini.

## Memproses Tebakan

Bagian pertama dari program permainan tebak angka akan meminta input pengguna, memproses
input tersebut, dan memeriksa bahwa input berada dalam bentuk yang diharapkan. Sebagai awalan, kita akan
mengizinkan pemain untuk memasukkan tebakan. Masukkan kode pada Listing 2-1 ke dalam
_src/main.rs_.

<Listing number="2-1" file-name="src/main.rs" caption="Kode yang mendapatkan tebakan dari pengguna dan mencetaknya">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:all}}
```

</Listing>

Kode ini memuat banyak informasi, jadi mari kita bahas baris demi baris. Untuk
mendapatkan input pengguna dan kemudian mencetak hasilnya sebagai output, kita perlu membawa
pustaka input/output `io` ke dalam lingkup (scope). Pustaka `io` berasal dari pustaka standar
(standard library), yang dikenal sebagai `std`:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:io}}
```

Secara bawaan (default), Rust memiliki serangkaian item yang didefinisikan dalam pustaka standar yang
dibawanya ke dalam lingkup setiap program. Rangkaian ini disebut _prelude_, dan
Anda dapat melihat semua isinya [dalam dokumentasi pustaka standar][prelude].

Jika sebuah tipe yang ingin Anda gunakan tidak ada dalam prelude, Anda harus membawa tipe tersebut
ke dalam lingkup secara eksplisit dengan pernyataan `use`. Menggunakan pustaka `std::io`
memberi Anda sejumlah fitur berguna, termasuk kemampuan untuk menerima
input pengguna.

Seperti yang Anda lihat di Bab 1, fungsi `main` adalah titik masuk (entry point) ke dalam
program:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:main}}
```

Sintaks `fn` mendeklarasikan fungsi baru; tanda kurung, `()`, menunjukkan
tidak ada parameter; dan tanda kurung kurawal, `{`, memulai isi (body) dari fungsi.

Seperti yang Anda juga pelajari di Bab 1, `println!` adalah makro (macro) yang mencetak string ke
layar:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:print}}
```

Kode ini mencetak permintaan (prompt) yang menyatakan game apa ini dan meminta input
dari pengguna.

### Menyimpan Nilai dengan Variabel

Selanjutnya, kita akan membuat _variabel_ untuk menyimpan input pengguna, seperti ini:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:string}}
```

Sekarang program menjadi menarik! Ada banyak hal yang terjadi dalam baris kecil
ini. Kita menggunakan pernyataan `let` untuk membuat variabel. Berikut contoh lainnya:

```rust,ignore
let apples = 5;
```

Baris ini membuat variabel baru bernama `apples` dan mengikatnya (binds it) pada nilai `5`.
Di Rust, variabel bersifat tidak dapat diubah (immutable) secara bawaan, artinya setelah kita memberi variabel
sebuah nilai, nilai tersebut tidak akan berubah. Kita akan membahas konsep ini secara rinci di
bagian ["Variabel dan Mutabilitas (Variables and Mutability)"][variables-and-mutability]<!-- ignore -->
pada Bab 3. Untuk membuat variabel dapat diubah (mutable), kita menambahkan `mut` sebelum
nama variabel:

```rust,ignore
let apples = 5; // tidak dapat diubah (immutable)
let mut bananas = 5; // dapat diubah (mutable)
```

> Catatan: Sintaks `//` memulai sebuah komentar yang berlanjut hingga akhir
> baris. Rust mengabaikan semua yang ada di dalam komentar. Kita akan membahas komentar secara lebih
> mendetail di [Bab 3][comments]<!-- ignore -->.

Kembali ke program permainan tebak angka, sekarang Anda tahu bahwa `let mut guess` akan
memperkenalkan variabel yang dapat diubah bernama `guess`. Tanda sama dengan (`=`) memberi tahu Rust bahwa kita
ingin mengikat sesuatu ke variabel tersebut sekarang. Di sebelah kanan tanda sama dengan adalah
nilai yang diikat dengan `guess`, yang mana adalah hasil pemanggilan
`String::new`, sebuah fungsi yang mengembalikan (returns) instans (instance) baru dari `String`.
[`String`][string]<!-- ignore --> adalah tipe string yang disediakan oleh pustaka standar
(standard library) yang merupakan bit teks bersandi UTF-8 dan dapat bertambah besar (growable).

Sintaks `::` dalam baris `::new` menunjukkan bahwa `new` adalah fungsi terkait
(associated function) dari tipe `String`. _Fungsi terkait_ adalah fungsi yang
diimplementasikan pada sebuah tipe, dalam kasus ini `String`. Fungsi `new` ini membuat
string baru yang kosong. Anda akan menemukan fungsi `new` pada banyak tipe karena ini adalah
nama yang umum untuk fungsi yang membuat nilai baru dalam bentuk apa pun.

Secara lengkap, baris `let mut guess = String::new();` telah membuat variabel yang dapat diubah (mutable
variable) yang saat ini terikat ke sebuah instans `String` yang baru dan kosong. Fiuh!

### Menerima Input Pengguna

Ingat kembali bahwa kita menyertakan fungsionalitas input/output dari pustaka standar
dengan `use std::io;` di baris pertama program. Sekarang kita akan memanggil
fungsi `stdin` dari modul `io`, yang memungkinkan kita menangani input
pengguna:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:read}}
```

Jika kita belum mengimpor modul `io` dengan `use std::io;` di awal
program, kita masih bisa menggunakan fungsinya dengan menulis pemanggilan fungsi ini sebagai
`std::io::stdin`. Fungsi `stdin` mengembalikan sebuah instans dari
[`std::io::Stdin`][iostdin]<!-- ignore -->, yang mana adalah tipe yang mewakili sebuah
penanganan (handle) ke input standar (standard input) untuk terminal Anda.

Selanjutnya, baris `.read_line(&mut guess)` memanggil metode [`read_line`][read_line]<!--
ignore --> pada penanganan input standar (standard input handle) untuk mendapatkan input dari pengguna.
Kita juga memberikan `&mut guess` sebagai argumen (argument) ke `read_line` untuk memberitahunya dalam string apa
ia harus menyimpan input dari pengguna. Pekerjaan penuh `read_line` adalah mengambil
apa pun yang diketik pengguna ke dalam input standar (standard input) dan menambahkannya (append) ke dalam sebuah string
(tanpa menimpa isi string tersebut), sehingga kita memberikan string tersebut sebagai
argumen. Argumen string tersebut harus dapat diubah (mutable) agar metode dapat mengubah
konten dari string.

Tanda `&` menunjukkan bahwa argumen ini adalah sebuah _referensi (reference)_, yang memberi Anda cara untuk
membiarkan berbagai bagian dari kode Anda mengakses satu bagian data tanpa perlu
menyalin (copy) data tersebut ke dalam memori berulang kali. Referensi adalah fitur yang kompleks,
dan salah satu keuntungan utama Rust adalah betapa aman dan mudahnya menggunakan
referensi. Anda tidak perlu tahu banyak tentang detail tersebut untuk menyelesaikan program
ini. Untuk saat ini, yang perlu Anda ketahui hanyalah, sama seperti variabel, referensi bersifat
tidak dapat diubah (immutable) secara bawaan. Oleh karena itu, Anda harus menulis `&mut guess` ketimbang
`&guess` untuk membuatnya dapat diubah. (Bab 4 akan menjelaskan referensi secara lebih
menyeluruh.)

<!-- Old headings. Do not remove or links may break. -->

<a id="handling-potential-failure-with-the-result-type"></a>

### Menangani Potensi Kegagalan dengan `Result`

Kita masih bekerja pada baris kode ini. Sekarang kita membahas baris teks
ketiga, namun perlu diingat bahwa ini masih merupakan bagian dari satu baris kode logis. Bagian
selanjutnya adalah metode ini:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:expect}}
```

Kita bisa saja menulis kode ini sebagai:

```rust,ignore
io::stdin().read_line(&mut guess).expect("Gagal membaca baris");
```

Namun, satu baris yang panjang itu sulit dibaca, jadi sebaiknya dibagi-bagi. Hal
yang sering kali bijak adalah dengan memasukkan baris baru (newline) dan spasi (whitespace) lainnya untuk membantu memecah baris
panjang saat Anda memanggil metode dengan sintaks `.method_name()`. Sekarang mari
kita bahas apa fungsi baris ini.

Seperti yang disebutkan sebelumnya, `read_line` menempatkan apa pun yang dimasukkan pengguna ke dalam string
yang kita berikan, namun ia juga mengembalikan sebuah nilai `Result`. [`Result`][result]<!--
ignore --> adalah sebuah [_enum (enumeration)_][enums]<!-- ignore -->, sering disebut _enum_,
yang mana adalah tipe yang dapat berada dalam salah satu dari beberapa status yang mungkin. Kita menyebut setiap
kemungkinan status tersebut sebagai _varian (variant)_.

[Bab 6][enums]<!-- ignore --> akan membahas enums secara lebih detail. Tujuan
dari tipe `Result` ini adalah untuk menyandikan (encode) informasi penanganan kesalahan (error-handling).

Varian (variants) dari `Result` adalah `Ok` dan `Err`. Varian `Ok` menunjukkan
bahwa operasi tersebut berhasil, dan di dalamnya terdapat nilai yang berhasil dihasilkan.
Varian `Err` berarti bahwa operasi tersebut gagal, dan ia berisi informasi
tentang bagaimana atau mengapa operasi itu gagal.

Nilai dari tipe `Result`, layaknya nilai tipe apa pun, memiliki metode-metode yang didefinisikan pada
mereka. Instans dari `Result` memiliki sebuah [metode `expect`][expect]<!-- ignore -->
yang dapat Anda panggil. Jika instans dari `Result` ini adalah nilai `Err`, `expect`
akan menyebabkan program berhenti mendadak (crash) dan menampilkan pesan yang Anda berikan sebagai
argumen ke `expect`. Jika metode `read_line` mengembalikan (returns) `Err`, kemungkinan itu
adalah hasil dari kesalahan (error) yang berasal dari sistem operasi yang mendasarinya.
Jika instans dari `Result` ini adalah nilai `Ok`, `expect` akan mengambil nilai kembalian
(return value) yang ditampung oleh `Ok` dan hanya mengembalikan nilai tersebut kepada Anda sehingga Anda
dapat menggunakannya. Dalam kasus ini, nilainya adalah jumlah byte dari input pengguna.

Jika Anda tidak memanggil `expect`, program akan dikompilasi, namun Anda akan mendapatkan peringatan:

```console
{{#include ../listings/ch02-guessing-game-tutorial/no-listing-02-without-expect/output.txt}}
```

Rust memperingatkan bahwa Anda tidak menggunakan nilai `Result` yang dikembalikan dari `read_line`,
yang menandakan bahwa program belum menangani kemungkinan kesalahan (error).

Cara yang tepat untuk menyembunyikan peringatan adalah dengan benar-benar menulis kode penanganan kesalahan,
namun dalam kasus kita, kita hanya ingin menghentikan program (crash) ini jika terjadi masalah, jadi kita
bisa menggunakan `expect`. Anda akan belajar tentang pemulihan (recovering) dari kesalahan di [Bab
9][recover]<!-- ignore -->.

### Mencetak Nilai dengan Placeholder `println!`

Di samping tanda kurung kurawal penutup, hanya ada satu baris lagi yang perlu dibahas pada
kode sejauh ini:

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-01/src/main.rs:print_guess}}
```

Baris ini mencetak string yang kini memuat input pengguna. Sepasang
tanda kurung kurawal `{}` adalah placeholder: Anggap `{}` sebagai capit kepiting kecil yang menahan
sebuah nilai di tempatnya. Saat mencetak nilai suatu variabel, nama variabel dapat
diletakkan di dalam tanda kurung kurawal. Saat mencetak hasil evaluasi dari sebuah
ekspresi, tempatkan tanda kurung kurawal kosong dalam string format, lalu ikuti
string format tersebut dengan daftar ekspresi yang dipisahkan oleh koma untuk dicetak di setiap placeholder
kurung kurawal kosong, sesuai urutan. Mencetak sebuah variabel dan hasil dari sebuah
ekspresi dalam satu pemanggilan `println!` akan terlihat seperti ini:

```rust
let x = 5;
let y = 10;

println!("x = {x} dan y + 2 = {}", y + 2);
```

Kode ini akan mencetak `x = 5 dan y + 2 = 12`.

### Menguji Bagian Pertama

Mari kita uji bagian pertama dari permainan tebak angka. Jalankan menggunakan `cargo run`:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-01/
cargo clean
cargo run
input 6 -->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 6.44s
     Running `target/debug/guessing_game`
Guess the number!
Please input your guess.
6
You guessed: 6
```

Pada tahap ini, bagian pertama dari game ini telah selesai: Kita mendapatkan input dari
keyboard dan kemudian mencetaknya.

## Menghasilkan Angka Rahasia

Selanjutnya, kita perlu menghasilkan angka rahasia yang akan dicoba ditebak oleh pengguna.
Angka rahasia ini seharusnya berbeda setiap saat sehingga permainannya menyenangkan untuk dimainkan
lebih dari sekali. Kita akan menggunakan angka acak antara 1 dan 100 agar permainannya
tidak terlalu sulit. Saat ini Rust belum menyertakan fungsi bilangan acak (random number)
dalam pustaka standarnya. Namun, tim Rust menyediakan [crate `rand`][randcrate] dengan fungsi tersebut.

<!-- Old headings. Do not remove or links may break. -->
<a id="using-a-crate-to-get-more-functionality"></a>

### Menambah Fungsi dengan Sebuah Crate

Ingatlah bahwa sebuah crate adalah koleksi file kode sumber (source code) Rust. Proyek
yang sedang kita bangun adalah sebuah binary crate, yang mana dapat dieksekusi (executable). Crate `rand`
adalah sebuah library crate (crate pustaka), yang berisi kode yang dimaksudkan untuk digunakan pada
program lain dan tidak dapat dieksekusi dengan sendirinya.

Koordinasi Cargo terhadap crate eksternal adalah tempat di mana Cargo benar-benar bersinar. Sebelum kita
dapat menulis kode yang menggunakan `rand`, kita perlu memodifikasi file _Cargo.toml_ untuk
memasukkan crate `rand` sebagai suatu dependensi. Buka file itu sekarang dan tambahkan
baris berikut di bagian bawah, di bawah bagian judul `[dependencies]` yang
Cargo buatkan untuk Anda. Pastikan untuk menentukan `rand` persis seperti yang kita miliki di sini, dengan
nomor versi ini, atau contoh kode pada tutorial ini mungkin tidak akan berfungsi:

<!-- When updating the version of `rand` used, also update the version of
`rand` used in these files so they all match:

* ch01-01-installation.md
* ch07-04-bringing-paths-into-scope-with-the-use-keyword.md
* ch14-03-cargo-workspaces.md
-->

<span class="filename">Nama file: Cargo.toml</span>

```toml
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-02/Cargo.toml:8:}}
```

Di dalam file _Cargo.toml_, semua yang berada di bawah judul (header) merupakan bagian dari bagian
tersebut (section) yang akan berlanjut hingga bagian lain dimulai. Di dalam `[dependencies]`, Anda
memberi tahu Cargo crate eksternal mana yang menjadi dependensi proyek Anda dan versi dari
crate tersebut yang Anda butuhkan. Dalam kasus ini, kita menentukan crate `rand` dengan
penentu (specifier) semantic version (versi semantik) `0.10.1`. Cargo memahami [Semantic
Versioning][semver]<!-- ignore --> (terkadang disebut _SemVer_), yang mana merupakan
sebuah standar untuk menulis nomor versi. Penentu `0.10.1` sebenarnya
adalah singkatan dari `^0.10.1`, yang artinya versi manapun yang minimal 0.10.1 namun
di bawah 0.11.0.

Cargo menganggap versi-versi ini memiliki public API yang kompatibel dengan versi
0.10.1, dan penentu (specification) ini memastikan bahwa Anda akan mendapatkan patch rilis terbaru
yang masih dapat dikompilasi dengan kode pada bab ini. Setiap versi 0.11.0 atau
yang lebih tinggi tidak dijamin memiliki API yang sama dengan apa yang contoh-contoh berikut ini
gunakan.

Sekarang, tanpa mengubah kodenya, mari kita bangun (build) proyek tersebut, seperti yang diperlihatkan di
Listing 2-2.

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
rm Cargo.lock
cargo clean
cargo build -->

<Listing number="2-2" caption="Keluaran (output) dari menjalankan `cargo build` setelah menambahkan crate `rand` sebagai dependensi">

```console
$ cargo build
    Updating crates.io index
     Locking 8 packages to latest Rust 1.96.0 compatible versions
  Downloaded rand_core v0.10.1
  Downloaded chacha20 v0.10.1
  Downloaded rand v0.10.1
  Downloaded 3 crates (162.9KiB) in 0.59s
   Compiling libc v0.2.186
   Compiling rand_core v0.10.1
   Compiling getrandom v0.4.3
   Compiling cfg-if v1.0.4
   Compiling chacha20 v0.10.1
   Compiling rand v0.10.1
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 2.03s
```

</Listing>

Anda mungkin melihat nomor versi yang berbeda (namun semuanya akan kompatibel dengan
kode Anda, berkat SemVer!) dan baris-baris yang berbeda (tergantung pada sistem operasi
Anda), dan baris-baris tersebut mungkin juga urutannya berbeda.

Saat kita menyertakan (include) sebuah dependensi eksternal, Cargo mengambil (fetches) versi terbaru dari
semua kebutuhan dependensi tersebut dari _registry_ (registri), yang merupakan sebuah salinan data
dari [Crates.io][cratesio]. Crates.io adalah tempat di mana orang-orang di dalam ekosistem Rust
mengunggah proyek (open source) Rust mereka agar dapat digunakan oleh orang lain.

Setelah memperbarui registri (registry), Cargo memeriksa bagian `[dependencies]` dan
mengunduh setiap crate yang terdaftar yang belum diunduh sebelumnya. Dalam kasus ini,
meskipun kita hanya mendaftarkan `rand` sebagai dependensi, Cargo juga mengambil crate lain
yang dibutuhkan `rand` agar berfungsi (dependencies dari `rand`). Setelah mengunduh crate-crate tersebut, Rust akan mengkompilasinya
(compiles) dan kemudian mengkompilasi (compiles) proyek beserta dengan dependensi (dependencies) yang tersedia.

Jika Anda segera menjalankan `cargo build` lagi tanpa membuat perubahan apa pun, Anda
tidak akan mendapatkan output apa pun selain baris `Finished`. Cargo tahu bahwa ia sudah
mengunduh dan mengkompilasi dependensi (dependencies), dan Anda tidak mengubah apa pun
mengenai mereka di dalam file _Cargo.toml_ Anda. Cargo juga tahu bahwa Anda tidak mengubah
apa pun pada kode Anda, sehingga tidak melakukan kompilasi ulang (recompile) terhadap kode Anda juga. Karena tidak ada
yang harus dilakukan, ia (Cargo) hanya akan keluar (exits).

Jika Anda membuka file _src/main.rs_, melakukan perubahan sederhana, kemudian menyimpannya dan
melakukan build (cargo build) lagi, Anda hanya akan melihat dua baris output:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
touch src/main.rs
cargo build -->

```console
$ cargo build
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.13s
```

Baris-baris ini menunjukkan bahwa Cargo hanya memperbarui build (update the build) sehubungan dengan perubahan kecil Anda pada
file _src/main.rs_. Dependensi (dependencies) Anda belum berubah, sehingga Cargo tahu bahwa ia bisa
menggunakan kembali apa yang sudah diunduh (downloaded) dan dikompilasi (compiled) untuk dependencies tersebut.

<!-- Old headings. Do not remove or links may break. -->
<a id="ensuring-reproducible-builds-with-the-cargo-lock-file"></a>

#### Memastikan Build yang Dapat Direproduksi (Reproducible Builds)

Cargo memiliki mekanisme yang memastikan bahwa Anda dapat membangun ulang (rebuild) artefak yang sama setiap
kali Anda atau orang lain membangun (builds) kode Anda: Cargo hanya akan menggunakan versi dari
dependensi (dependencies) yang Anda tentukan hingga Anda mengindikasikan sebaliknya. Misalnya, katakanlah
minggu depan versi 0.10.2 dari crate `rand` rilis, dan versi tersebut
berisi sebuah perbaikan bug (bug fix) yang penting, tetapi ia juga berisi sebuah regresi (regression) yang akan
merusak kode Anda. Untuk menanganinya, Rust membuat file _Cargo.lock_ saat pertama
kali Anda menjalankan `cargo build`, jadi kita sekarang memilikinya di direktori
_guessing_game_.

Saat Anda membangun (build) sebuah proyek untuk pertama kalinya, Cargo memikirkan semua versi
dari dependensi (dependencies) yang sesuai kriteria kemudian menuliskannya pada
file _Cargo.lock_. Saat Anda membangun (build) proyek Anda di masa depan, Cargo akan melihat
bahwa file _Cargo.lock_ itu ada dan ia akan menggunakan versi (versions) yang dispesifikasikan di sana
ketimbang melakukan pekerjaan untuk memikirkan kembali versinya lagi. Ini memungkinkan Anda
memiliki sebuah build yang dapat direproduksi (reproducible build) secara otomatis. Dengan kata lain, proyek Anda akan
tetap berada pada 0.10.1 hingga Anda melakukan pembaruan (upgrade) secara eksplisit, berkat file _Cargo.lock_ .
Karena file _Cargo.lock_ sangat penting bagi reproducible builds, ia (Cargo.lock) sering kali
dimasukkan (checked into) ke version control beserta kode program Anda.

#### Memperbarui Crate ke Versi yang Baru

Saat Anda _benar-benar_ ingin memperbarui (update) sebuah crate, Cargo menyediakan perintah `update`,
yang mana akan mengabaikan (ignore) file _Cargo.lock_ dan memikirkan semua versi terbaru
yang sesuai dengan spesifikasi (specifications) Anda di dalam _Cargo.toml_. Kemudian Cargo akan menuliskan
versi-versi (versions) tersebut ke dalam file _Cargo.lock_. Jika tidak, secara default (bawaan), Cargo hanya akan mencari
versi (versions) yang lebih besar dari 0.10.1 dan lebih kecil dari 0.11.0. Jika crate `rand` telah
merilis dua versi baru yaitu 0.10.2 dan 0.999.0, Anda akan melihat output berikut jika
Anda menjalankan `cargo update`:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-02/
cargo update
assuming there is a new version of rand; otherwise use another update
as a guide to creating the hypothetical output shown here -->

```console
$ cargo update
    Updating crates.io index
     Locking 1 package to latest Rust 1.96.0 compatible version
    Updating rand v0.10.1 -> v0.10.2 (available: v0.999.0)
```

Cargo mengabaikan (ignores) versi (release) 0.999.0. Pada titik ini, Anda juga akan menyadari sebuah
perubahan di file _Cargo.lock_ Anda yang mencatat bahwa versi dari crate `rand`
yang Anda gunakan sekarang adalah 0.10.2. Untuk menggunakan versi (version) `rand` 0.999.0 atau versi manapun di
seri 0.999._x_, Anda harus memperbarui (update) file _Cargo.toml_ untuk terlihat seperti ini
(namun jangan lakukan perubahannya karena contoh-contoh berikut ini mengasumsikan bahwa
Anda menggunakan `rand` 0.10):

```toml
[dependencies]
rand = "0.999.0"
```

Lain kali saat Anda menjalankan `cargo build`, Cargo akan memperbarui registri (registry) crate-crate yang
tersedia (available) dan mengevaluasi kembali persyaratan `rand` (rand requirements) Anda berdasarkan versi baru
yang Anda spesifikasikan.

Ada banyak hal lagi yang dapat dikatakan mengenai [Cargo][doccargo]<!-- ignore --> dan [ekosistemnya][doccratesio]<!-- ignore -->, yang akan kita diskusikan pada Bab 14, namun
untuk saat ini, itu saja yang perlu Anda ketahui. Cargo membuat penggunaannya ulang dari suatu
pustaka (library) menjadi sangat mudah, sehingga para pengembang (Rustaceans) mampu menulis proyek yang lebih kecil yang dirakit (assembled)
dari sejumlah paket (packages).

### Menghasilkan Angka Acak

Mari mulai menggunakan `rand` untuk menghasilkan angka yang harus ditebak. Langkah selanjutnya adalah dengan
memperbarui (update) _src/main.rs_, seperti yang ditampilkan di Listing 2-3.

<Listing number="2-3" file-name="src/main.rs" caption="Menambahkan kode untuk menghasilkan sebuah angka acak">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-03/src/main.rs:all}}
```

</Listing>

Pertama, kita tambahkan baris `use rand::prelude::*;`. Modul `prelude` berisi
bagian yang paling sering digunakan pada crate `rand`, dan `use` membuat hal-hal (items) tersebut
tersedia dalam lingkup program kita.

Selanjutnya, kita menambahkan dua baris di tengah-tengah. Pada baris pertama, kita memanggil
fungsi `rand::rng` yang memberi kita penghasil bilangan acak tertentu yang akan kita
gunakan: sebuah bilangan acak yang bersifat lokal untuk thread eksekusi saat ini dan
diberi *seed* (benih) oleh sistem operasi. Kemudian, kita memanggil metode `random_range` pada
penghasil bilangan acak tersebut. Metode ini didefinisikan oleh *trait* `RngExt` yang
merupakan bagian dari modul `rand::prelude` yang kita bawa ke dalam lingkup dengan pernyataan `use
rand::prelude::*;`. Metode `random_range` mengambil sebuah
ekspresi rentang (range expression) sebagai argumen dan menghasilkan bilangan acak dalam rentang tersebut. Jenis
ekspresi rentang yang kita gunakan di sini mengambil bentuk `start..=end` dan
bersifat inklusif pada batas bawah dan atas, sehingga kita perlu menspesifikasikan `1..=100` untuk
meminta sebuah angka antara 1 dan 100.

> Catatan: Anda tidak akan langsung tahu apa yang harus dibawa ke dalam cakupan (scope) dan metode serta
> fungsi apa yang harus dipanggil dari suatu *crate*, oleh karena itu setiap *crate* memiliki dokumentasi dengan
> instruksi untuk menggunakannya. Fitur hebat lain dari Cargo adalah jika Anda menjalankan perintah
> `cargo doc --open`, Cargo akan membuat (build) dokumentasi yang disediakan oleh semua
> dependensi Anda secara lokal dan membukanya di *browser* Anda. Sebagai contoh, jika Anda tertarik
> dengan fungsionalitas lain dalam crate `rand`, jalankan `cargo doc --open`
> lalu klik `rand` di bilah sisi (sidebar) di sebelah kiri.

Baris baru kedua mencetak bilangan rahasia. Hal ini berguna selagi kita sedang
mengembangkan program ini agar dapat mengujinya, namun kita akan menghapusnya pada
versi final. Ini tidak akan menjadi sebuah permainan jika program tersebut mencetak jawabannya segera setelah
program tersebut berjalan!

Cobalah untuk menjalankan programnya beberapa kali:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-03/
cargo run
4
cargo run
5
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.02s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 7
Please input your guess.
4
You guessed: 4

$ cargo run
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.02s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 83
Please input your guess.
5
You guessed: 5
```

Anda semestinya mendapatkan nomor acak yang berbeda-beda, dan semuanya harus merupakan nomor di antara
1 dan 100. Jika Anda mendapati peringatan (warnings), hal tersebut aman untuk dihiraukan (ignore). Jika Anda mendapatkan kesalahan (errors),
harap pastikan bahwa Anda mempunyai `rand = "0.10.1"` di dalam *Cargo.toml* Anda karena rilis terbaru
pada `rand` dimungkinkan memiliki API (Application Programming Interface) yang berbeda, tetapi semua versi dalam seri `0.10`
seharusnya dapat berjalan (work) dengan berbagai kode (code) di bab ini.

## Membandingkan Tebakan Dengan Angka Rahasia

Sekarang, oleh karena kita sudah mendapatkan input dari pengguna dan angka acak, kita bisa membandingkan keduanya. Langkah tersebut
ditampilkan di Listing 2-4. Perlu diketahui bahwa kode ini belum dapat dikompilasi terlebih dahulu, sebagaimana akan
kami jelaskan.

<Listing number="2-4" file-name="src/main.rs" caption="Menangani kemungkinan nilai pengembalian dengan membandingkan dua nomor">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-04/src/main.rs:here}}
```

</Listing>

Pertama, kita tambahkan *statement* `use` yang lain, untuk membawa sebuah tipe bernama
`std::cmp::Ordering` ke dalam lingkup dari *standard library*. Tipe `Ordering` ini
adalah sebuah *enum* yang memiliki varian `Less`, `Greater`, dan `Equal`. Ketiga ini adalah
kemungkinan hasil saat Anda membandingkan dua nilai.

Kemudian, kita tambahkan 5 baris baru di bawahnya yang menggunakan tipe dari `Ordering`. Metode
`cmp` berfungsi membandingkan 2 bilangan dan bisa dipanggil pada apapun yang dapat
diperbandingkan. Metode itu menggunakan referensi (reference) dari apapun yang ingin Anda bandingkan: Di sini, metode
membandingkan `guess` terhadap `secret_number`. Lalu ia menghasilkan sebuah *variant* dari tipe
`Ordering` dari *enum* yang telah kita bawa ke lingkup menggunakan perintah *statement* `use`. Kita pakai ekspresi
[`match`][match]<!-- ignore --> untuk memutuskan langkah selanjutnya dengan mempertimbangkan variasi
`Ordering` mana yang telah dihasilkan dari pemanggilan `cmp` pada `guess` beserta `secret_number`.

Sebuah ekspresi `match` tersusun dari beberapa lengan (*arms*). Setiap lengan berisi sebuah pola (*pattern*) yang akan
dicocokkan (*matched*), dan kode yang harus dijalankan saat nilai yang diberikan pada `match`
sesuai dengan pola (*pattern*) lengan (*arm*) tersebut. Rust mengambil nilai yang diberikan pada `match` dan memeriksa
semua pola (*patterns*) dari masing-masing lengan (*arms*) secara berurutan. *Patterns* (pola) maupun konstruksi `match` merupakan
fitur hebat dari Rust: Mereka memberi Anda cara untuk merepresentasikan berbagai kemungkinan situasi yang akan ditemui pada kode Anda,
selain juga untuk menjaga agar Anda menangani semuanya dengan tepat. Fitur-fitur ini akan kita
ulas secara mendetail pada Bab 6 dan 19 secara berturut-turut.

Mari cermati sebuah contoh ekspresi `match` yang dipakai di sini. Misalkan
pengguna menebak angka 50 sedangkan angka rahasia saat
ini adalah 38.

Saat kode program membandingkan 50 dengan 38, pemanggilan `cmp` akan menghasilkan
`Ordering::Greater` karena nilai 50 lebih besar daripada 38. Ekspresi `match` kemudian menerima nilai `Ordering::Greater` tersebut
lalu memeriksa setiap *arms pattern* yang ada. Ia melihat pada pola pertama (*first arm*), yaitu `Ordering::Less`,
namun nilai `Ordering::Greater` tentunya tidak cocok (*does not match*) dengan `Ordering::Less`, sehingga program akan mengabaikan kode di
lengan tersebut lalu berpindah ke lengan selanjutnya. Lengan selanjutnya memiliki pola
`Ordering::Greater`, yang mana tentu saja cocok! Oleh karena itu, bagian kode pada
lengan tersebut akan dijalankan sehingga muncul pesan `Too big!` ke layar. Karena ekspresi `match`
berakhir pada saat kecocokan (*match*) pertama tercapai, maka program
tidak akan memeriksa lengan terakhir pada skenario ini.

Namun, kode pada Listing 2-4 belum dapat dikompilasi (compile). Mari kita coba:

<!--
Nomor error pada keluaran ini harus sesuai dengan kode **TANPA** komentar anchor atau snip
-->

```console
{{#include ../listings/ch02-guessing-game-tutorial/listing-02-04/output.txt}}
```

Inti dari kesalahan tersebut menyatakan bahwa ada _tipe yang tidak cocok_ (mismatched types). Rust memiliki
sistem tipe (type system) statis yang kuat (strong). Namun, Rust juga memiliki inferensi tipe (type inference). Ketika kita menulis
`let mut guess = String::new()`, Rust dapat menyimpulkan bahwa `guess` seharusnya adalah
sebuah `String` dan tidak membuat kita (didn’t make us) menuliskan tipenya. `secret_number`, di sisi lain,
adalah tipe angka. Beberapa tipe angka Rust dapat memiliki nilai antara 1
dan 100: `i32`, sebuah angka 32-bit; `u32`, sebuah angka 32-bit tak bertanda (unsigned); `i64`,
sebuah angka 64-bit; serta yang lainnya. Kecuali ditentukan lain, Rust secara default menggunakan
sebuah `i32`, yang merupakan tipe dari `secret_number` kecuali Anda menambahkan informasi tipe
di tempat lain yang akan menyebabkan Rust menyimpulkan (infer) tipe angka yang berbeda. Alasan
dari kesalahan ini adalah Rust tidak dapat membandingkan (compare) tipe string dan tipe angka.

Pada akhirnya, kita ingin mengubah `String` yang dibaca (reads as input) program sebagai input ke dalam
tipe angka sehingga kita dapat membandingkannya (compare) secara numerik dengan angka rahasia. Kita melakukan hal ini (We do so)
dengan menambahkan baris ini ke dalam isi (body) fungsi `main`:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-03-convert-string-to-number/src/main.rs:here}}
```

Baris tersebut adalah:

```rust,ignore
let guess: u32 = guess.trim().parse().expect("Please type a number!");
```

Kita membuat sebuah variabel bernama `guess`. Tapi tunggu, bukankah program tersebut sudah memiliki
sebuah variabel bernama `guess`? Ya benar, tetapi untungnya Rust mengizinkan kita untuk membayangi (shadow)
nilai sebelumnya dari `guess` dengan sebuah nilai yang baru. _Shadowing_ (pembayangan) memungkinkan kita menggunakan kembali nama
variabel `guess` alih-alih memaksa kita untuk membuat dua variabel yang unik, seperti
`guess_str` dan `guess`. Kita akan membahas ini secara lebih mendetail dalam
[Bab 3][shadowing]<!-- ignore -->, tetapi untuk saat ini, ketahuilah bahwa fitur ini
sering digunakan ketika Anda ingin mengkonversi sebuah nilai dari suatu tipe ke tipe yang lain.

Kita mengikat (*bind*) variabel baru ini ke ekspresi `guess.trim().parse()`. Variabel `guess` yang ada
dalam ekspresi ini merujuk ke variabel `guess` asli yang memuat
masukan dari pengguna dalam bentuk string. Metode `trim` pada sebuah instance `String` akan
menghilangkan spasi (*whitespace*) di awal dan akhir karakter string. Ini harus dilakukan sebelum kita dapat mengubah tipe string ke tipe `u32`, karena tipe numerik hanya boleh berisi data bilangan. Pengguna harus menekan
<kbd>enter</kbd> untuk menyelesaikan input pada `read_line`,
yang menyisipkan karakter baris baru ke dalam string. Misalnya, jika pengguna mengetik angka <kbd>5</kbd> dan
menekan <kbd>enter</kbd>, nilai pada `guess` akan terlihat seperti: `5\n`. Simbol `\n` mewakili
baris baru (newline). (Pada Windows, menekan <kbd>enter</kbd> akan menghasilkan sebuah tanda kembali (carriage return) dan garis baru: `\r\n`.) Metode `trim` menghapus `\n` atau `\r\n` ini, dan menyisakan angka `5`.

[Metode `parse` pada string][parse]<!-- ignore --> mengonversi suatu string ke
tipe data lain. Di sini, kita menggunakannya untuk mengubah string menjadi sebuah angka (number). Kita harus memberi
tahu Rust tipe angka persis apa yang kita inginkan melalui pernyataan `let guess: u32`. Titik dua
(`:`) setelah variabel `guess` memberi tahu Rust bahwa kita akan mendeklarasikan tipe variabel
tersebut. Rust memiliki beberapa tipe angka bawaan; `u32` merupakan angka integer tak bertanda (*unsigned*) 32-bit.
Tipe data ini merupakan pilihan default yang baik untuk bilangan positif kecil. Anda akan
belajar lebih banyak mengenai jenis angka lain pada [Bab 3][integers]<!-- ignore -->.

Selain itu, anotasi tipe `u32` pada contoh program ini dan membandingkannya
dengan `secret_number` memberikan informasi bagi Rust untuk menyimpulkan bahwa tipe `secret_number` juga
seharusnya `u32`. Sehingga nanti nilai-nilai ini dapat dibandingkan berdasarkan dua nilai tipe data yang sama!

Metode `parse` hanya akan dapat mengonversi string ke dalam angka secara logis jika string tersebut berisi angka saja,
sehingga metode ini dengan mudah akan menghasilkan galat (*error*). Apabila sebuah string
menyimpan bentuk yang tidak logis secara numerik seperti misalnya `A👍%`, sangat tidak mungkin karakter ini diubah ke angka
matematis. Oleh karenanya, metode `parse` akan mengembalikan tipe
`Result`, seperti layaknya metode `read_line` (dijelaskan sebelumnya dalam ["Menangani Potensi Kegagalan dengan `Result`"](#handling-potential-failure-with-result)<!-- ignore -->). Kita akan menangani
tipe `Result` ini dengan menggunakan metode `expect` sekali lagi. Jika `parse`
mengembalikan varian `Err` dari `Result` dikarenakan ia gagal membuat angka matematis dari tipe string, fungsi `expect`
akan memicu program berhenti mendadak (crash) sembari mencetak pesan peringatan galat yang sudah kita sampaikan kepadanya.
Apabila `parse` sanggup untuk dieksekusi dengan sukses dan mengonversi string, metode ini akan mengembalikan
tipe varian `Ok` dari `Result`. Fungsi `expect` pada kondisi nilai kembali ini (`Ok value`), lalu akan mengambil nilai
kembalian di dalam nilai `Ok` tadi, sehingga pada gilirannya Anda dapat memperoleh nomor yang Anda butuhkan tersebut.

Kini kita mulai jalankan (*run*) kembali programnya:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/no-listing-03-convert-string-to-number/
touch src/main.rs
cargo run
  76
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.26s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 58
Please input your guess.
  76
You guessed: 76
Too big!
```

Hebat! Meskipun kita menambahkan spasi sebelum menebak angka, komputer akan senantiasa mengerti
tebakan yang dimasukkan pengguna (76). Jalankan programnya beberapa kali untuk memvalidasi
perilaku yang berbeda untuk beberapa jenis masukan (*input*) yang berbeda: Tebak angka secara tepat dan benar,
tebak sebuah angka yang terlalu besar, tebak sebuah angka yang terlalu
kecil.

Sebagian besar permainan sekarang sudah dapat berjalan, tetapi pengguna hanya bisa menebak satu kali.
Mari kita ubah ini dengan menambahkan perulangan (*looping*)!

## Mengizinkan Banyak Tebakan dengan Looping (Perulangan)

Kata kunci (keyword) `loop` menciptakan perulangan tak terbatas (infinite loop). Kita akan menambahkan sebuah *loop* untuk memberi para pengguna
lebih banyak kesempatan untuk menebak angkanya:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-04-looping/src/main.rs:here}}
```

Seperti yang bisa Anda lihat, kita telah memindahkan semuanya mulai dari *prompt* input tebakan dan ke bawahnya
hingga ke dalam *loop*. Pastikan untuk menggeser (*indent*) baris-baris di dalam loop dengan tambahan empat spasi masing-masing
dan jalankan programnya lagi. Program ini sekarang akan meminta tebakan lagi selamanya,
yang mana sebenarnya mendatangkan masalah baru. Tampaknya pengguna tidak bisa berhenti bermain!

Pengguna selalu dapat mengganggu (interrupt) program tersebut dengan menggunakan pintasan papan ketik (keyboard shortcut)
<kbd>ctrl</kbd>-<kbd>C</kbd>. Tetapi ada cara lain untuk keluar dari jebakan *loop* ini, seperti yang telah disebutkan di dalam pembahasan metode `parse` dalam bab ["Membandingkan Tebakan Dengan Angka Rahasia"](#comparing-the-guess-to-the-secret-number)<!-- ignore -->: Apabila pengguna menginput jawaban bukan angka, program lantas akan mogok (crash). Kita bisa memanfaatkan hal tersebut untuk mengizinkan pengguna keluar sesuka hatinya, seperti yang ditunjukkan di sini:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/no-listing-04-looping/
touch src/main.rs
cargo run
(too small guess)
(too big guess)
(correct guess)
quit
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.23s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 59
Please input your guess.
45
You guessed: 45
Too small!
Please input your guess.
60
You guessed: 60
Too big!
Please input your guess.
59
You guessed: 59
You win!
Please input your guess.
quit

thread 'main' (6694925) panicked at src/main.rs:28:47:
Please type a number!: ParseIntError { kind: InvalidDigit }
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

Dengan mengetikkan `quit` permainan akan berhenti, namun seperti yang akan Anda sadari, mengetik input apa pun yang bukan berupa angka juga akan menyebabkan hal yang sama. Hal ini sedikit tidak ideal, karena kita ingin permainannya
juga berhenti ketika angka rahasianya berhasil ditebak dengan benar.

### Keluar Setelah Tebakan yang Benar

Mari kita program gim (*game*) tersebut untuk keluar (*quit*) saat pengguna berhasil menang dengan cara menambahkan pernyataan `break`:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-05-quitting/src/main.rs:here}}
```

Menambahkan pernyataan `break` setelah kata `You win!` akan memberitahu program ini untuk keluar dari perulangan pada saat pengguna menebak
angka rahasia dengan benar. Keluar dari perulangan ini juga membuat program berhenti (*exit*), karena perulangan `loop` merupakan bagian terakhir dari fungsi `main`.

### Menangani Input yang Tidak Valid (Handling Invalid Input)

Untuk menyempurnakan program permainannya lagi, alih-alih menyebabkan program mogok di saat pengguna menginput sesuatu yang bukan angka, mari buat permainannya mengabaikan *(ignore)* sebuah masukan bukan angka
sehingga pengguna dapat melanjutkan untuk terus menebak. Kita dapat melakukannya dengan memodifikasi baris program di mana `guess`
berubah tipe menjadi `u32`, seperti ditunjukkan pada
Listing 2-5.

<Listing number="2-5" file-name="src/main.rs" caption="Mengabaikan (*Ignoring*) tebakan bukan angka sehingga pengguna tidak kehilangan permainan dan meminta kembali tebakannya alih-alih mogok">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-05/src/main.rs:here}}
```

</Listing>

Kita telah beralih (*switch*) dari menggunakan fungsi perintah `expect` kepada sebuah pernyataan `match` (ekspresi kondisi) sehingga kita beralih dari yang menyebabkan galat program (*crashing*) namun kini menanganinya. Ingat kembali kalau nilai balikan `parse` merupakan tipe variabel `Result` yang berupa struktur `enum` dengan variasi yakni `Ok` dan `Err`. Kita memakai ekpresi tipe kondisi `match` kali ini pada tipe `Result`,
persis seperti metode `cmp` yang mengembalikan variasi dari tipe enumerasi `Ordering` tadi.

Jika metode `parse` sanggup mengkonversi dengan sukses tipe string *(teks)* tadi kepada sebuah angka, hasilnya memunculkan sebuah nilai dari struktur variasi tipe `Ok`
yang memuat sebuah nilai angka di dalamnya. Nilai luaran `Ok` ini akan
pas atau cocok bersama dengan padanan struktur lengan bagian pertamanya. Lantas ekspresi kondisi `match` tersebut
akan sekadar mengembalikan nilai angka `num` tadi (yang mana `parse` konversi) dari di dalam strukturnya `Ok`. Nanti nilai dari angka
ini pun akhirnya dapat disimpan pada bagian tipe `guess` baru tersebut.

Seandainya metode `parse` ini malah tidak bisa memecah sebuah *string* ke bentuk *angka*, fungsi tersebut bakal melempar balikan tipe variasi berupa komponen `Err`
yang mengandung berbagai informasi dari masalah galat tersebut (error). Tipe variasi balik `Err` ini tentu tak sesuai (tidak cocok / tidak sama) terhadap model kondisi (*pattern*) `Ok(num)` di dalam komponen baris
*match* lengan kondisional pertamanya. Tapi hal ini malah akan
selaras dan berpasangan bareng kondisi `Err(_)` *pattern* (di bentuk *arm* komponen lengan selanjutnya). Adapun tentang (*The underscore*) tanda `_`, ini merupakan sebuah kaidah struktur model (penampung acak dan bebas (*catch-all value*)); melalui penempatannya di model simulasi, ini menyampaikan kepada kompilator *"Aku bakal cocokkan / *match* dengan tiap nilai tipe varian `Err`, tak usah perduli data macam apa (dan tipe spesifiknya) yang berdiam di baliknya."* Karenanya program kini mampu berjalan masuk kepada *arm* (komponen struktur koding lengan) kedua ini dan mengeksekusi aksi `continue`, yakni bakal memaksa eksekusi program menginstruksikan kepada komputer saat ini supaya berloncat / melewatinya beralih untuk tahapan iterasi *looping* / mengulangnya dari mulai awal `loop` dan lantas kembali memohonkan (mengajukan tanya) penaksiran barunya lagi (*another guess*). Akibatnya efek nyata pada program kita ini, ia akan meloloskannya dari kesalahan (*error*) yang fungsi `parse` tadi berikan secara tepat!

Nah, kini mestinya seluruh rangkaian yang sudah dimodifikasi pada program permainannya niscaya sudah bisa berjalan
sebagaimana ekspektasi kita. Mari coba:

<!-- manual-regeneration
cd listings/ch02-guessing-game-tutorial/listing-02-05/
cargo run
(too small guess)
(too big guess)
foo
(correct guess)
-->

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.13s
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 61
Please input your guess.
10
You guessed: 10
Too small!
Please input your guess.
99
You guessed: 99
Too big!
Please input your guess.
foo
Please input your guess.
61
You guessed: 61
You win!
```

Hebat! Setelah penyempurnaan kecil terakhir ini, kita akhirnya selesai membuat gim tebak angka. Ingat kembali bahwa selama ini kita mencetak angka rahasia ke layar program. Hal itu bagus untuk tahap percobaan permainan, namun hal ini akan merusak tujuan dari game tebak angka tersebut jika kita membiarkannya. Oleh karena itu kita harus menghapus perintah `println!` yang mencetak nilai angka rahasia tersebut. Listing 2-6 menunjukkan wujud akhir dari program tersebut.

<Listing number="2-6" file-name="src/main.rs" caption="Seluruh (Complete) bentuk kode (guessing game code)">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-06/src/main.rs}}
```

</Listing>

Pada titik ini, Anda berhasil membangun gim tebak angka. Selamat!

## Rangkuman (Summary)

Proyek gim tebak angka ini merupakan langkah yang bagus untuk memperkenalkan berbagai konsep dari bahasa pemrograman Rust: yakni mempelajari tentang konsep-konsep seperti fungsi `let`, konsep metode atau tipe kondisional `match`, fungsi untuk pemanfaatan pustaka luar (*external crates*), dan lain sebagainya. Pada bab-bab selanjutnya, kita akan pelajari lebih dalam mengenai hal-hal ini secara perinci. Bab 3 (Chapter 3) akan memperkenalkan konsep paling krusial bagi berbagai bahasa pemrograman modern, yang pastinya juga dianut oleh Rust, yaitu variabel, tipe data, konsep tipe perulangan, dsb., serta menjabarkan bagaimana penerapannya. Bab 4 membahas konsep *Ownership* (Kepemilikan), di mana ini adalah sebuah fitur andalan yang menjadi pembeda besar antara Rust dengan bahasa pemrograman lainnya. Bab 5 menjelaskan struktur objek `structs` beserta metode-metodenya, sementara untuk variasi fungsi tipe komponen `enums` akan disajikan detailnya di bahasan khusus pada Bab 6.

[prelude]: ../std/prelude/index.html
[variables-and-mutability]: ch03-01-variables-and-mutability.html#variables-and-mutability
[comments]: ch03-04-comments.html
[string]: ../std/string/struct.String.html
[iostdin]: ../std/io/struct.Stdin.html
[read_line]: ../std/io/struct.Stdin.html#method.read_line
[result]: ../std/result/enum.Result.html
[enums]: ch06-00-enums.html
[expect]: ../std/result/enum.Result.html#method.expect
[recover]: ch09-02-recoverable-errors-with-result.html
[randcrate]: https://crates.io/crates/rand
[semver]: http://semver.org
[cratesio]: https://crates.io/
[doccargo]: https://doc.rust-lang.org/cargo/
[doccratesio]: https://doc.rust-lang.org/cargo/reference/publishing.html
[match]: ch06-02-match.html
[shadowing]: ch03-01-variables-and-mutability.html#shadowing
[parse]: ../std/primitive.str.html#method.parse
[integers]: ch03-02-data-types.html#integer-types
