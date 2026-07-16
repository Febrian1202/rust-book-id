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

## Membandingkan Tebakan (Guess) Dengan Angka Rahasia (Secret Number)

Sekarang, oleh karena kita sudah mendapatkan input dari pengguna dan angka acak, kita bisa membandingkan keduanya. Langkah (step) itu
ditampilkan di (Listing) 2-4. Perlu diketahui bahwa kode (code) ini masih belum (won’t) dapat di kompilasi (compile) terlebih dahulu, sebagai mana akan (will)
kami jelaskan.

<Listing number="2-4" file-name="src/main.rs" caption="Menangani kemungkinan nilai pengembalian (return values) dengan membandingkan dua (two) nomor (numbers)">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-04/src/main.rs:here}}
```

</Listing>

Pertama, kita (we) tambahkan statement `use` (pernyataan) yang lain, untuk menyertakan (*bringing*) suatu (a) tipe (type) bernama (called)
`std::cmp::Ordering` ke (into) dalam (*scope*) ruang lingkup dari (from) *standard library*. Tipe `Ordering` ini
adalah *enum* (enumerasi) lain yang (and) mempunyai variasi varian `Less`, `Greater`, dan `Equal`. Mereka ini (These) adalah
ketiga hal (outcomes) yang memungkinkan jika kita (you) membandingkan (compare) antara 2 hal (values).

Kemudian, kita menambah (add) 5 baris baru di bawahnya yang (that) memakai (use) bentuk (type) dari `Ordering`. Perintah
`cmp` (method) berfungsi membandingkan 2 bilangan dan bisa untuk (can be) memanggil semua apa yang dapat (can be)
diperbandingkan. Hal itu menggunakan bentuk dari sebuah (a) *reference* untuk (to) sesuatu (whatever) yang akan kita compare (bandingkan): Di sini ia (Here, it’s)
memperbandingkan (comparing) `guess` terhadap `secret_number`. Lantas ia kembali memunculkan hasil dari *variant* dari tipe (of the)
`Ordering` dari *enum* yang telah disematkan pada (we brought into scope) penggunaan di perintah *statement* bernama `use`. Kita pakai ekspresi bernama
[`match`][match]<!-- ignore --> untuk mengambil tindakan selanjutnya (decide what to do next) dengan mempertimbangkan variasi dari (based on which variant)
`Ordering` yang telah dihasilkan (`return`) melalui (from the call) dari nilai tebakan pada `cmp` beserta
(and)  `guess`  serta `secret_number`.

Sebuah ekspresi (`match`) tersusun (is made up of) pada struktur  _arms_  (lengan/anggota). Anggota ini (`arm`) berisi dari (pattern to) sebuah struktur bentuk yang (`match`)
diperbandingkan ke (`against`), pada program yang harus dikerjakan (`run`) saat nilai yang dikeluarkan oleh `match`
tepat ke (`fit`) struktur bentuk (arms pattern). Rust mengadopsi (takes) hal (values) yang tertuju pada `match` sehingga memperlihatkan (looks)
semua perulangan bentuk dari _arms_. Bentuk dari _patterns_ (pola/struktur) maupun (and) konstruksi dari `match` (construct) ialah
senjata Rust terhebat (features): Itu akan (They) memberi Anda sebuah ungkapan pada bentuk dari kode program
 (situasi) saat bersinggungan ke depannya (`encounter`), selain juga untuk menjaga ketepatannya (and they make sure you handle them all). Atribut yang keren (features) ini akan (will) kita
ulas dengan terperinci pada (detail in) Bab 6 serta (and) 19 (respectively).

Kita cermati salah satu model ekspresi pada `match` (that we) dipakai di sini. Bayangkan (Say that)
penggunanya menekan (guessed) angka 50 sementara (and) yang telah digenerasikan untuk angka rahasia pada saat
ini adalah 38.

Saat (When the) pemrogram membandingkan 50 ke (to) 38, kode `cmp` akan memunculkan perintah `return` yang menghasilkan
`Ordering::Greater` karena dari angka 50 yang (is) diperbandingkan (greater) 38. Lantas (The `match`) `match` expression mengeluarkan hasil dari perintah `Ordering::Greater` kemudian (`and`) melakukan pemeriksaan tiap bentuk yang ada (`arms pattern`). Hal (It looks) tersebut dilakukan pada (first) `arms pattern`, yakni (yakni) `Ordering::Less`, namun (and) hasil dari
`Ordering::Greater` tentunya (does not match) bukanlah sebuah `Ordering::Less`, oleh sebab itu program takkan mengacuhkannya (ignores the code in
that arm) lalu (and) berpindah ke  (to the next) lengan (arm) sesudahnya. Yang terdapat di lengan sesudahnya yaitu bentuk (pattern is)
`Ordering::Greater`, dengan hal tersebut tentunya telah _benar_ (does match)! Oleh (The associated) sebabnya pada bagian kode yang (code in) tersebut akan dijalankan sehingga (and) muncul kalimat `Too big!` pada (to the) penampil di layar. Dari jalannya `match` akan (The `match`)
usai pada saat kecocokan _match_ pertama sudah tercapai, akibatnya bagian bawah pada lengannya (arms)
sudah tak berguna (won’t look at the last arm in this scenario).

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

Kita membuat sebuah variabel bernama `guess`. Tapi tunggu (But wait), bukankah program tersebut sudah memiliki
sebuah variabel bernama `guess`? Ya benar (It does), tetapi untungnya Rust mengizinkan kita untuk membayangi (shadow)
nilai sebelumnya dari `guess` dengan sebuah nilai yang baru. _Shadowing_ (pembayangan) memungkinkan kita menggunakan kembali nama
variabel `guess` alih-alih memaksa kita untuk membuat dua variabel yang unik, seperti
`guess_str` dan `guess`, misalnya. Kita akan membahas ini secara lebih mendetail dalam
[Bab 3][shadowing]<!-- ignore -->, tetapi untuk saat ini, ketahuilah bahwa fitur ini
sering digunakan ketika Anda ingin mengkonversi sebuah nilai dari suatu tipe (type) ke tipe (type) yang lain.

Kita mengikat (bind) variabel baru ini ke dalam ekspresi `guess.trim().parse()`. `guess` yang ada
dalam (in the) ekspresi ini merujuk ke variabel `guess` asli yang memuat
masukan (input) dalam bentuk (as a) string. Perintah dari metode `trim` di dalam *instance* `String` di (will)
difungsikan dengan melenyapkan tiap jarak spasi (eliminate any whitespace) di saat memulai beserta dan (and)
akan diproses dari sini yang kemudian diproses menjadi angka untuk menata rentetannya (which we must do before we can convert the string to a `u32`, which can only contain numerical data). Seorang pengguna perlu untuk mengetuk papan ketik di posisi (must press)
<kbd>enter</kbd> dengan memuaskan untuk `read_line` dengan nilai dari taksirannya (`guess`), di saat
ini string menyematkan kalimat pembuka di teksnya. Semisal, andai seseorang mengetuk nomor (if the user types) <kbd>5</kbd> lantas
dia melepaskan atau mengetuk di papan berhuruf <kbd>enter</kbd>, untuk tulisan (guess) maka terlihat yang sedemikian : `5\n`. Di mana ada simbol (The) `\n` dimaknai untuk lambang
“newline” (Baris Baru). (Dalam perangkat berbasis Windows, ketukan untuk melangkah (pressing <kbd>enter</kbd>) pada enter (results in a carriage return and a newline, `\r\n`.)). Lalu metode `trim` menghilangkan `\n` ataupun `\r\n`, di mana kelak perubahannya hanya tertulis (resulting in just) `5`.

Pada [metode `parse` pada string][parse]<!-- ignore --> mengubah suatu string ke (to)
tipe yang lain. Di sini, kita menggunakannya untuk (to convert from a) mengubah sebuah string menjadi sebuah angka (number). Kita harus memberi
petunjuk ke program untuk pemakaian tipe (the exact number type) pada Rust sehingga yang akan (want by) difungsikan nanti, dipakai (`let guess: u32`). Melalui tanda kutip untuk mengurai (:).
(`:`) di belakang nama (after) `guess` ini memberi perintah yang (we’ll) berfungsi kepada Rust yang menyatakan bentuk
ke tipe ini nanti diinisialisasikan ke dalamnya. Telah kita ketahui, ada bermacam ragam bentuk tipe angka bawaan yang (built-in) yang disematkan oleh (the) Rust; sementara itu dari `u32` merupakan representasi model tak tertandai (`unsigned`), `32-bit integer`.
Perihal ini cukup sesuai sebagai tipe *default* yang (for a) dimanfaatkan bagi bilangan cacah yang ber-positif nilainya (small positive number). Kelak, tentang yang
bermacam nomor dan lain-lain hal ini kita bakal berpetualang mempelajari banyak di sana (learn about other number types) lewat [Chapter 3][integers]<!-- ignore -->.

Selanjutnya, anotasi (annotation) dari model data (the) `u32` dalam bentuk baris seperti (in this) program tersebut dan pula (and) membandingkannya
pada nilai (with) `secret_number` mengandung suatu artian bagi Rust akan menyamakan bentuk tersebut sesuai dari nilai aslinya yang (infer that `secret_number` should be a) menjadi sebuah `u32` karena ia memiliki peran yang mirip (as well) dan memiliki makna. Maka (So), sesudahnya nanti nilai-nilai ini ketika ditarik perbandingannya akan melahirkan ukuran dua unsur pada jenis (between two values of the same type)!

Metode `parse` pada (will only) ini semata-mata sanggup untuk menjalankan angka pada abjad (characters) tertentu
dengan bentuk urutan karakter angka kemudian lantas dipecah untuk direpresentasikan lagi secara matematis dan sehingga amat fatal memicu kelumpuhan dan banyak menyebabkan masalah (`error`). Kalau-kalau terjadi, seperti umpamanya ketika rangkaian isi karakter atau baris karakter tersebut
menyimpan sebuah bentuk aneh yakni `A👍%`, sangat tidak mungkin dan nihil peluang nilai karakternya diproses ke suatu operasi aljabar yang kemudian diproses sebagai nomor matematis oleh sistem. Sering kali pula berujung pada kekeliruan sistem komputer dari tipe angka untuk mendefinisikannya dan, metode `parse` kelak menghasilkan sebuah balikan nilai (returns a) dengan tipe (type) `Result`, seperti apa yang dimunculkan (does)
oleh metode `read_line` (dijelaskan sebelumnya dalam ["Menangani Potensi Kegagalan dengan `Result`"](#handling-potential-failure-with-result)<!-- ignore -->). Kita akan memperlakukan
tipe `Result` ini (this `Result`) dengan cara (way) yang sama yakni dengan mempergunakan bentuk *method* (the) `expect` sekali lagi (again). Apabila (If) `parse`
mengembalikan tipe keluaran variasi `Err` (an `Err` `Result` variant) lantas tak akan mengubah fungsinya yang (because it couldn’t create) pada dasarnya tak bisa diganti ke model tulisan (from the string), panggil dengan menggunakan bentuk metode `expect` di mana program yang ada maka permainannya (the game) otomatis mati sembari (and) mengeluarkannya sehingga memperingatkannya (print the message we give it).
Apabila (If) `parse` sanggup untuk dieksekusi sedemikian sehingga sistem tersebut dapat dirapikan sedemikian rupa pada metode, akan ditunjukkan nilai (return the) tipe
varian dari keluaran (Ok variant of) yang `Result`, di mana fungsi `expect` bakal membalikkan (return) nilainya supaya sepadan (number) sejalan melalui yang diinginkan
untuk ditarik hasilnya yang (that) bernilai `Ok` (Ok value).

Kini kita mulai (Let’s run the program now):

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

Hebat (Nice)! Kendatipun spasinya ditaruh dahulu pada perulangan tersebut lalu disisipkan nilainya (Even though spaces were added before the guess), komputer akan senantiasa menyimpulkan secara benar
bermula dari data tebakan nomor (the user guessed) yang dimasukkan pengguna (76). Tekan dan (Run the) mainkan game sejenak yang sudah ada supaya memvalidasi (program a few times to verify the different) keunikan cara ini sehingga tak selalu muncul di tipe lain (different behavior with different kinds of input): Taruhan dan cobalah menebak nilainya pas dan tepat dan (Guess the number correctly,), cobalah cari untuk yang terlalu (guess a number that is too high, and guess a number that is too) di luar akal alias ketinggian nilainya, barulah untuk langkah kecil sekalipun nilainya (`low`).

Sebagian besarnya kini pada fase kita sudah masuk langkah selesai, lantas bagaimana andai (We have most of the game working now, but the user can make only one guess).
Sangat bijak kita tambah perulangannya supaya kelak tidak mudah habis dimakan usia lho (Let’s change that by adding a loop)!

## Mengizinkan Banyak Tebakan dengan Looping (Perulangan)

Kata kunci (keyword) `loop` menciptakan perulangan tak terbatas (infinite loop). Kita akan menambahkan sebuah loop untuk memberi para pengguna (users)
lebih banyak kesempatan (more chances) untuk menebak angkanya:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-04-looping/src/main.rs:here}}
```

Seperti yang bisa Anda lihat, kita telah memindahkan semuanya mulai dari prompt input tebakan (from the guess input prompt onward) dan ke bawah (into)
hingga ke dalam loop. Pastikan untuk menjorokkan (indent) baris-baris di dalam loop dengan tambahan empat spasi masing-masing (another four spaces each)
dan jalankan programnya lagi. Program ini sekarang akan meminta (ask for) tebakan lagi selamanya (forever),
yang mana (which) sebenarnya mendatangkan permasalahan yang baru (introduces a new problem). Tampaknya (It doesn’t seem like) pengguna tidak bisa berhenti bermain!

Pengguna selalu dapat mengganggu (interrupt) program tersebut dengan menggunakan pintasan papan ketik (keyboard shortcut)
<kbd>ctrl</kbd>-<kbd>C</kbd>. Tetapi ada cara lain untuk melarikan diri (to escape) dari jebakan loop setan yang tak kunjung terpuaskan (insatiable monster) ini, seperti yang telah disebutkan (mentioned) di dalam pembahasan seputar `parse` dalam bab ["Membandingkan Tebakan Dengan Angka Rahasia (Comparing the Guess to the Secret Number)"](#comparing-the-guess-to-the-secret-number)<!-- ignore -->: Apabila pengguna menginput sebuah kata / abjad di mana (If the user enters a non-number answer), itu artinya secara tak langsung program lantas berakhir. Kondisi demikian itu lantas kita bisa ambil pemanfaatannya lho (We can take advantage) atas (of that to) pengguna untuk menutup programnya sesuka hatinya (allow the user to quit, as shown here):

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

Dengan mengetikkan (Typing) `quit` permainan akan dihentikan (will quit the game), namun seperti yang kelak Anda (as you’ll) sadari, hal itu pun juga akan berlaku pada seluruh rentetan barisan / bentuk model yang kelak akan dipakainya (so will entering any other non-number input). Model rancangan cara permainan kayak ginilah ya secara (This is suboptimal, to say the least); sedikit kurang ideal (suboptimal); kita ingin permainannya
juga (to also) berhenti bilamana angkanya tertebak dengan presisi pas dan cocok (when the correct number is guessed).

### Keluar Setelah Tebakan yang Benar

Mari kita program gim (game) tersebut untuk (to) keluar di saat si pemaian berhasil sukses menyelesaikan nilai dengan jalan memakai metode atau cara dengan memasukkan barisan program / (break statement):

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/no-listing-05-quitting/src/main.rs:here}}
```

Dengan menyelipkan atribut teks (Adding the) `break` usai kemunculan penulisan `You win!` memerintahkan program ini (makes the program exit the loop) ke mana dia akan membawa sistem atau hal itu saat selesai menaksir (the secret number) besaran nomor rahasia pada alur tersebut dan bisa berhenti saat tercapai (correctly). Ketika sistem telah mencapai batas (Exiting the loop also means) berarti sistem akan memberitahu sistem internal komputernya sehingga secara garis lurus otomatis, lantas di sisi ini program akan berhenti juga dikarenakan telah ada pemberitahuan / aba-aba di garis penanda atau `loop` (because the loop is the last part of `main`).

### Menangani Input yang Tidak Valid (Handling Invalid Input)

Untuk (To further refine) perbaikan lagi serta lebih memolesnya (the game’s behavior, rather than crashing the program when), agar di saat pemain terpaksa mengetik kata dan huruf-huruf abjad ketimbang (the user inputs a non-number, let’s make the game ignore a non-number so that) angka-angkanya tak berujung (so that) celaka lalu menjadi tersendat, perkenankan kami menuntun alur baris skrip tersebut guna dapat menerima permainan baru (the user can continue guessing). Kita mampu mengejawantahkannya dan mengerjakannya lho ya di (We can do that by altering the line where) sebuah rentang yang terdapat padanya elemen (guess) berubah dengan perbandingan bentuk karakter atau string. Sebagaimana bentuk perubahan variabel bertipe dari karakter `String` ke dalam suatu variabel bernama / dengan data nilai karakter sebesar (to a) `u32`, kita simulasikan untuk terlihat semacam gambar (as shown in) Listing 2-5.

<Listing number="2-5" file-name="src/main.rs" caption="Mengabaikan (Ignoring) nilai taksiran nomor dari bukan karakter abjad murni / tak valid (a non-number guess and) sehingga permainan senantiasa dilanjutkan dan bertanya ulang demi suatu keberlanjutan baru ketimbang terjerat di perusak komputer">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-05/src/main.rs:here}}
```

</Listing>

Kita berpindah (We switch) menggunakan fungsi perintah `expect` kepada suatu perintah pemrosesan kondisi dalam kode ini sehingga tak akan ada kendala perihal *Error*, tapi alangkah baiknya andai dirawat serta dijaga lebih lanjut lagi. Terbayang bukan bagaimana jika (Remember that) tipe nilai luaran data metode balikan (`parse returns a`) `Result` memiliki model atribut nilai dari kelompok (`Result is an enum that has the`) enumerasi variasi elemen tipe (the variants) yakni di antara varian `Ok` dan (and) `Err`. Di saat inilah fungsi bentuk model struktur data pada tipe kondisi metode atau variabel ini dinamakan sebagai sebuah (We’re using a) tipe kondisi (match expression), sesuai contoh terdahulunya untuk implementasi terhadap rentang ragam dari varian (`as we did with the Ordering result of the`) fungsi atau tipe struktur model pada `cmp`.

Seandainya metode `parse` sanggup menukar dan mengkonversikan dengan sukses (`able to successfully turn`) dari sebarisan karakter atau bentuk `string` ke atribut berupa nomor matematis (`into a number`), hasilnya memunculkan sebaris nilai balikan `Ok` sehingga ini di (value that) berisikan variabel maupun data. Output (That) variabel luaran atau return pada suatu barisan elemen dalam posisi kemunculan metode varian model dari nilai baliknya ini yang (Ok value will) pas atau seirama bersama padanan dari struktur lengan bagian permulaan fungsi kondisi tadi. Lantas kondisi metode (`and the match expression will`) ini pada saat itu bakal memunculkan kembali dengan mengumpankan dari data nilainya secara utuh dan menyeluruh ke bagian pada elemen var (`just return the num value that parse`) dan setelah proses dari itu di taruh dalam `Ok`. Nanti barisan yang (`That number will end up right where we`) terdapat dalam komponen dari (in the new) yang dikehendakinya atau dituju di model wujud barisan `guess`.

Seandainya (If) suatu nilai (parse) ini malah *salah (not)* bisa dengan kata lain kandas untuk menyerap maupun melunakkan nilai dan tipe dari wujud `string` tadi di nilai (into a number), fungsi return pada hal terkait pada proses memori bakal melempar balikan yaitu komponen (return an) `Err` serta memberikan penjabaran untuk bisa diteruskan atas kesalahannya sehingga pengguna tak khawatir. Varian wujud nilai baliknya dari varian metode variabel dari struktur program itu tidak semata-mata selalu cocok dan benar seperti hal semestinya (does not match the `Ok(num)` pattern) dalam baris *match* pada struktur komponen yang kesatu / tahap mula-mula dari fungsi. Hal tersebut akan senantiasa berjalan di perulangan sesuai dengan urut-urutannya lalu setelah itu seirama bersama padanan variabel varian keluaran `Err(_)` di model kedua (in the second arm). Sesuai aturan serta kaidah bakunya lambang pada *underscore*, yakni (The underscore,) `_`, ialah sesuatu di penataan aturan model pengisian wujud (is a) *catch-all* atau dalam bahasanya "penampung secara bebas dari data apapun"; oleh karnanya lewat sarana hal itulah pada simulasi simulasi, dapat disampaikan ke penafsir mesin jika dirasa menghendaki percampuran dan perbandingan ke model semua dan bermacam dari penamaan (*Err*) ke tipe dan tak bersyarat, walau bagaimanapun nilai-nilainya atau bentuk wujud dari nilai rupa data (values, no matter what information they have inside them). Secara keseluruhan programnya berjalan sampai sejauh ini lantas masuk ke lengan kondisi dari model tipe wujud `continue`, yakni memberitahu mesin saat kode ini muncul lantas diteruskan untuk loncat di perulangannya lagi, dan lantas senantiasa mempertanyakan dan tidak menyerah. Hasil akhir rupa-rupa di program itu ialah mampu meloloskannya dari hambatan yang `parse` akan jumpai / bertatapan!

Nah kini mestinya serangkaian semua yang telah ditaruh pada bentuk susunannya tadi niscaya akan mampu beroperasional secara pas serta sukses dan juga persis kehendak si programernya (Now everything in the program should work as expected. Let’s try it):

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

Hebat bukan (Awesome)! Sesudah langkah sentuhan yang sederhana inilah, kita bakal memungkas (finish) gim pada penaksiran angkanya (the guessing game). Sekadar (Recall that) Anda tak lupa bahwa sedari tadi di baris program selalu tampil (printing) pada antarmuka teks perintahnya suatu angka rahasiakan? Tentu tujuannya baik serta amat berguna (That worked well for) ketika masa percobaannya, meskipun demikian rasanya bakal sangat tidak asyik di saat permainan beneran (ruins the game). Oleh sebab di bagian inilah saatnya membuang serangkaian `println!` dan kita periksa keseluruhan alur yang diusungnya. Kode pada (Listing) 2-6 mensimulasikannya wujud kesatuan program (the final code).

<Listing number="2-6" file-name="src/main.rs" caption="Seluruh (Complete) bentuk kode (guessing game code)">

```rust,ignore
{{#rustdoc_include ../listings/ch02-guessing-game-tutorial/listing-02-06/src/main.rs}}
```

</Listing>

Sampai ke akhir poin poin bagiannya, sekarang (At this point,) berhasil kita bangun suatu wujud program *game* kecil dari menebak nomor-nomor rahasia. Wah wah mari bersuka ria dan sampaikan tepuk tangan kepada Anda sekalian (Congratulations)!

## Rangkuman (Summary)

Modul dari sebuah *game* serta perangkaian perangkat dan skripnya tentu membantu perkenalan berbagai perbendaharaan komponen baru serta yang tak asing pada tipe pemrograman (hands-on way to introduce you to many new Rust concepts): yakni sebuah fitur maupun fungsi seperti: fungsi (let), dari tipe maupun perumpamaan perintah kondisi pencocokan semacam fungsi metode bentuk perulangan dari elemen maupun perpaduan nilai tipe yang di-cocokan-nya dengan apa nilainya sehingga ia disebut fungsi dengan pencocokkannya (match), serta ke wujud serangkaian tipe metode tipe baru dari macam bentuk modul-modul maupun varian paket lain seperti fungsi dan sebagainya hingga (*external crates*). Ke bagian lain dan masuk pada materi lainnya, bakal diperkenalkan serta dikenali satu per satu secara perinci dalam bagian di kemudian hari tentang bagaimana semua aspek hal tadi dikerjakan secara komplit (you’ll learn about these concepts in more detail). Di dalamnya tentang bahasan dari perkenalan ke (Chapter 3) diwujudkannya wujud di barisan awal mulanya konsep paling krusial bagi pelbagai wujud macam dari komponen dan pernak-pernik wujud pemrograman modern lainnya yang senantiasa menyinggungnya seperti misal (concepts that most programming languages have, such as) elemen peubah yang selalu bisa (variables), tipe data tipe maupun fitur yang menanganinya, macam dari bentuk tipe fungsi dan masih banyak lainnya beserta penjelasan terperinci implementasinya, hingga pengoperasian semuanya itu (and shows how to use them in Rust). Dan lantas diteruskannya materi serta modul tentang bahasan materi dari (Chapter 4) segenap pengetahuan akan pengakuan sah bagi pengembang pemrograman terhadap sistem penyimpanan hingga metode atau *Ownership*, wujud fitur ini memiliki tingkat pembeda (difference) tertinggi atas sekadar perbandingan dari bahasa wujud selain Rust. Hingga ke tahap pendefinisian dalam rupa bentuk wujud komponen dari tipe bentukan mandiri yaitu berupa entitas objek atau (Chapter 5) `structs` beserta bagaimana syntax penamaan parameternya, lantas sampai titik finalnya nanti yang diakhiri bab di bahasan perihal jenis model varian dari komponen fungsi tipe seperti `enums`.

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
