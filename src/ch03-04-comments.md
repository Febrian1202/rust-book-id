## Komentar (Comments)

Seorang perancang (*All programmers strive to make their code easy to understand, but sometimes extra explanation is warranted*) program sudah selayaknya senantiasa berusaha menyajikan serta membuat kode yang dirancangnya mudah buat diamati dan dipahami, akan tetapi seringkali dibutuhkan (*extra explanation is warranted*) kehadiran porsi ulasan dan tambahan info penjelasan pada kodenya. Menimbang hal (*In these cases, programmers leave comments in their source code that the compiler will ignore but that people reading the source code may find useful*) tersebut, lantas banyak pemrogram (*programmers*) gemar mencantumkan tambahan baris _comments_ atau ulasan komentar ke dalam penulisan (*source code*) kode kodenya; piranti atau mesin eksekutor program (_compiler_) senantiasa me-lewatkannya (ignore), lantas para pembaca (_people_) kelak melihat info tambahan tersebut serta merasa terbantu karenanya (find useful).

Berikut rupa sederhana sebuah (*Here’s a simple comment*) komentar:

```rust
// hello, world
```

Pada tipe bahasa pemrograman (*In Rust, the idiomatic comment style starts a comment with two slashes, and the comment continues until the end of the line*) ini, penulisan *idiomatic* (lazimnya) dari komentar itu dikomandoi dari dua simbol garis miring di (`two slashes`), lantas rentangan atau tulisan itu membentang secara laju terus memakan di porsi ranah akhir (the end of the line). Pada penulisan komentar (*For comments that extend beyond a single line, you’ll need to include // on each line, like this*) yang membutuhkan baris jamak membentang lebih dari satu (*beyond a single line*), modifikator perlu mengekor membubuhkan rentetan awalan `//` secara utuh ke setiap rentangan baris (on each line), macam parameter begini (like this):

```rust
// Jadi kita melakukan sesuatu yang rumit di sini, cukup panjang hingga kita perlu
// beberapa baris komentar untuk melakukannya! Fiuh! Mudah-mudahan, komentar ini akan
// menjelaskan apa yang sedang terjadi.
```

(Comments can also be placed at the end of lines containing code) Komentar bisa saja juga disematkan di pojok sisi dari parameter garis koding yang (*containing code*) berisi serangkaian barisan program lho (*at the end of lines*):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-24-comments-end-of-line/src/main.rs}}
```

Tapi di sering kalinya, lazim nampak dan lebih berlimpah sering wara-wiri penggunannya dalam kerangka tataan rupa begini (_But you’ll more often see them used in this format, with the comment on a separate line above the code it’s annotating_), di mana komentar berdiri memisah (_comment on a separate line_) persis pada rupa bagian atas dari sisi per-kodingan (_above the code_) yang fungsinya tengah ditunjukkan dan dielaborasi (_it’s annotating_):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-25-comments-above-line/src/main.rs}}
```

Tipe pada (Rust also has another kind of comment, documentation comments, which we’ll discuss in the "Publishing a Crate to Crates.io" section of Chapter 14) varian bahasa (Rust) juga dilengkapi lantas memiliki rupa bentuk *komentar* (comment) tipe lain lho, yakni tipe ulasan buat dokumentasi (_documentation comments_), wujud macam variasi ini kita nanti singgung lantas bongkar pada bagian bahasan ["Mempublikasikan Crate ke Crates.io"][publishing]<!-- ignore --> dalam naungan bagian ke Bab 14 (Chapter 14).

[publishing]: ch14-02-publishing-to-crates-io.html