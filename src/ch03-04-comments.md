## Komentar (Comments)

Seorang peracik (All programmers strive to make their code easy to understand, but sometimes extra explanation is warranted) barisan pemrograman sudah selayaknya senantiasa giat lantas tekun menyajikan serta mendidikasikan wujud penyusunan koding supaya parameter bentuk program kodenya lantas enteng buat diamati plus di-cerna, biar pun ya di suatu keadaan tertentu acap penambahan info (*extra explanation is warranted*) patut didatangkan. Menimbang di wujud (In these cases, programmers leave comments in their source code that the compiler will ignore but that people reading the source code may find useful) model fenomena tadi, lantas banyak yang gemar menambahkan _comments_ atau ulasan parameter penjelas ke file jajaran di skrip `source code` ini lantas alat piranti atau eksekutor program (_compiler_) senantiasa me-lewatkannya (ignore), lantas barisan para manusia (_people_) membaca tulisan skrip-nya (*source code*) lalu mungkin bakalan menyerap info serta menjadikannya berfaedah (find useful).

Rupa bentuk tipe parameter pada ulasan simpel di parameter wujud (`Here’s a simple comment`):

```rust
// hello, world
```

Pada tipe sistem ini (In Rust, the idiomatic comment style starts a comment with two slashes, and the comment continues until the end of the line), ragam pangkalan metode *idiomatic* penorehan atribut komen itu dikomandoi dari sisipan dengan sebarisan garis bersimpang duo di (`two slashes`), lantas rentangan atau tulisan itu membentang secara laju terus memakan di porsi ranah akhir (the end of the line). Ke pada jajaran di ulasan (For comments that extend beyond a single line, you’ll need to include // on each line, like this) komentar bila menyedot berwujud rentetan dari (*beyond a single line*), modifikator perlu mengekor membubuhkan rentetan tipe `//` secara masif ke pertiap rentangan (on each line), macam parameter begini (like this):

```rust
// Jadi kita melakukan sesuatu yang rumit di sini, cukup panjang hingga kita perlu
// beberapa baris komentar untuk melakukannya! Fiuh! Mudah-mudahan, komentar ini akan
// menjelaskan apa yang sedang terjadi.
```

(Comments can also be placed at the end of lines containing code) Komentar bisa dengan ditaruh pada bentuk di belakang atau (_at the end of lines_) berdekatan merapat menyatu ke barisan pangkalan (_containing code_):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-24-comments-end-of-line/src/main.rs}}
```

Tapi di sering kalinya, lazim nampak dan lebih berlimpah sering wara-wiri penggunannya dalam kerangka tataan dari (_But you’ll more often see them used in this format, with the comment on a separate line above the code it’s annotating_), dimana berpadu pangkalan (_comment on a separate line_) rupa di atas wujud dari (_above the code_) dari rupa di penjelasan dan anotasi parameternya (_it’s annotating_):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-25-comments-above-line/src/main.rs}}
```

Tipe (Rust also has another kind of comment, documentation comments, which we’ll discuss in the "Publishing a Crate to Crates.io" section of Chapter 14) pada parameter jenis Rust dilengkapi lantas pula diperkaya rupa berparameter bentuk komentar yang tipe rupa lainnya lho, ulasan dokumentasi (_documentation comments_), wujud macam variasi macam ini kita nanti singgung lantas bongkar pada bagian bahasan ["Mempublikasikan Crate ke Crates.io"][publishing]<!-- ignore --> dalam naungan bagian ke Bab 14 (Chapter 14).

[publishing]: ch14-02-publishing-to-crates-io.html