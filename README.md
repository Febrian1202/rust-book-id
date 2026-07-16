# The Rust Programming Language - Edisi Bahasa Indonesia

Repositori ini merupakan terjemahan Bahasa Indonesia dari buku resmi ["The Rust Programming Language"](https://github.com/rust-lang/book). Seluruh hak cipta dari materi asli adalah milik The Rust Project Developers.

![Build Status](https://github.com/rust-lang/book/workflows/CI/badge.svg)

[Buku aslinya tersedia dalam bentuk cetak dari No Starch Press][nostarch].

[nostarch]: https://nostarch.com/rust-programming-language-2nd-edition

Anda juga dapat membaca buku aslinya secara gratis melalui rilis [stable], [beta], atau [nightly].

[stable]: https://doc.rust-lang.org/stable/book/
[beta]: https://doc.rust-lang.org/beta/book/
[nightly]: https://doc.rust-lang.org/nightly/book/

## Requirements

Membangun (build) buku ini membutuhkan [mdBook], idealnya menggunakan versi yang sama dengan yang digunakan oleh rust-lang/rust di [file ini][rust-mdbook].

[mdBook]: https://github.com/rust-lang/mdBook
[rust-mdbook]: https://github.com/rust-lang/rust/blob/HEAD/src/tools/rustbook/Cargo.toml

```bash
$ cargo install mdbook
```

## Building

Untuk mem-build buku ini, jalankan perintah:

```bash
$ mdbook build
```

Hasil build (berupa HTML) akan berada di dalam direktori `book`. Anda dapat membukanya melalui web browser. Anda juga bisa menjalankan server lokal dengan:

```bash
$ mdbook serve --open
```
