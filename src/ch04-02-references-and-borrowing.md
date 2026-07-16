## Referensi dan Peminjaman (References and Borrowing)

Kendala dengan kode *tuple* di Listing 4-5 adalah kita harus mengembalikan (return)
tipe `String` ke fungsi pemanggil (calling function) agar kita masih dapat menggunakan `String` tersebut setelah
pemanggilan `calculate_length`, karena tipe `String` tersebut telah dipindahkan (moved) ke dalam
`calculate_length`. Sebagai gantinya, kita bisa memberikan sebuah *reference* (referensi) ke nilai `String` tersebut.
Sebuah *reference* layaknya sebuah pointer dalam hal ia merupakan sebuah alamat yang bisa kita ikuti untuk mengakses
data yang tersimpan di alamat tersebut; data tersebut dimiliki (owned) oleh variabel lain.
Tidak seperti pointer, sebuah referensi dijamin akan menunjuk (point) ke sebuah nilai yang sah (valid) dari
tipe tertentu selama masa pakai referensi tersebut.

Berikut adalah bagaimana Anda akan mendefinisikan dan menggunakan fungsi `calculate_length` yang memiliki
sebuah referensi ke sebuah objek sebagai sebuah parameter daripada mengambil kepemilikan (taking ownership) dari nilai tersebut:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-07-reference/src/main.rs:all}}
```

</Listing>

Pertama, perhatikan bahwa semua kode *tuple* di bagian deklarasi variabel dan pada
nilai kembalian fungsi (function return value) sudah lenyap. Kedua, perhatikanlah bahwa kita meng-oper `&s1` ke dalam
`calculate_length` dan, pada definisinya, kita mengambil tipe data `&String` daripada sekadar
`String`. Tanda-tanda *ampersand* (simbol &) ini melambangkan sebuah referensi (references), dan tanda tersebut mengizinkan Anda untuk merujuk ke
sebuah nilai tanpa harus mengambil alih kepemilikannya (taking ownership of it). Gambar 4-6 melukiskan ilustrasi untuk konsep ini.

<img alt="Three tables: the table for s contains only a pointer to the table
for s1. The table for s1 contains the stack data for s1 and points to the
string data on the heap." src="img/trpl04-06.svg" class="center" />

<span class="caption">Gambar 4-6: Diagram visual dari tipe `&String` `s` yang menunjuk ke
arah `String` `s1`</span>

> Catatan: Kebalikan (The opposite) dari referencing (mereferensikan) dengan memakai simbol `&` adalah _dereferencing_ (mendereferensikan), yang
> diselesaikan melalui bantuan operator *dereference*, `*`. Kita kelak akan menjumpai beberapa pendayagunaan akan
> operator dereferensi pada Bab 8 dan mendiskusikan berbagai rincian dari *dereferencing* pada
> Bab 15.

Mari telusuri secara lebih mendalam tentang perihal dari pemanggilan fungsional ini (Let’s take a closer look at the function call here):

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-07-reference/src/main.rs:here}}
```

Penulisan sintaks `&s1` memungkinkan (lets us) membuat sebuah parameter dari tipe bentuk di entitas `reference` yang bertugas me-_refers_ (merujuk) pada poin di parameter atas elemen nilai (value) untuk `s1`
kendati tanpa (but does not) _own_ / mengambil-alih dan memiliki bentuk parameternya (it). Lantaran rentangan di _reference_ ini tak mengambil alih dan _does not own it_, poin data pada nilainya yang diretas melalui *pointer* (_the value it points to_) sungguh tidak (_will not be_) serta merta _dropped_ lantas tersingkir manakala tipe referensi-nya telah mandek dikonsumsi (stops being used).

Sejalan dengan parameter di atas _(Likewise)_, parameter wujud penamaan bagi parameter komponen (signature) fungsinya itu menempatkan rupa pemakaian tanda `&` untuk rupa tipe indikasi wujud komponen tipe bentuk dari
(the type of the parameter `s` is a reference). Coba ditambahkan sejumlah anotasi penjelasan pendukung:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-08-reference-with-annotations/src/main.rs:here}}
```

Area di rentangan wilayah tipe / _scope_ di area cakupan letak elemen wujud atau (_variable `s`_) tersebut berlaku wujud (_is valid_) mirip layaknya rentang pada komponen rupa pem-validasian bagi entitas rupa elemen (_function parameter’s scope_), tak lantas komponen isian atau data rupa di perawakan dari tipe ini (_the value pointed to by the reference_) bakal menjadi usai dan ditendang (_is not dropped_)
kapanpun di saat komponen dari tipe `s` ditarik dan udahan pemanfaatannya (stops being used), lantarannya tipe parameter komponen wujud di `s` ya (doesn’t have ownership). Dikala (When functions have references as parameters instead of the actual values, we won’t need to return the values in order to give back ownership, because we never had ownership).

Pengguna dari wujud per-komponen ini menyebut atau melabelinya ke ranah di aksi fungsional dalam mengkreasi komponen wujud di (reference) dengan julukan parameter wujud tipe peminjaman _(borrowing)_. Diaplikasikan bagai wujud kenyataan alam dan realitas aslinya (_As in real life_), seandainya salah seseorang empunya ke rupa sesuatu atau (_if a person owns something_), kalian sebetulnya difasilitasi meminjam parameter tipe pada rupa komponen wujud elemen per-(_borrow it from them_). Selesai tipe wujud tersebut difungsikan (_When you’re done_), kamu berkewajiban merestitusikan pengembalian ke pemilik (`you have to give it back`). Kan wujud itu parameternya ya (`You don’t own it`).

Alhasil rupa (_So, what happens if we try to modify something we’re borrowing?_), apatah akibat rupa dari pen-jajalan ke perlakuan merubah di wujud rentangan di pangkalan data parameter sesuatu parameter yang kodenya (_borrowing_)? Meretas di (Try the code in Listing 4-6). Pertanda (_Spoiler alert_): Nihil wujud di (It doesn’t work)!

<Listing number="4-6" file-name="src/main.rs" caption="Mencoba lantas memaksa merombak di komponen (modify a borrowed value)">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-06/src/main.rs}}
```

</Listing>

Eror yang didapati tipe paramater di sini (Here’s the error):

```console
{{#include ../listings/ch04-understanding-ownership/listing-04-06/output.txt}}
```

Semacam parameter tipe dalam komponen `variables` memang baku rupa-rupa di (are immutable by default), wujud demikian serupa hal (so are references). Programer lantas (We’re not allowed to modify something we have a reference to).

### Referensi *Mutable* (Dapat Diubah) / Mutable References

Koder bisa menata dengan wujud tipe lantas (_We can fix the code from Listing 4-6_) mensah-kannya ke pangkalan modifikator (to allow us to modify a borrowed value) bersama parameter di wujud rupa tipe penempatan komponen yang (_with just a few small tweaks that use, instead, a mutable reference_):

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-09-fixes-listing-04-06/src/main.rs}}
```

</Listing>

Tipe dari rupa elemen komponen (`First, we change s to be mut. Then, we create a mutable reference with &mut s where we call the change function and update the function signature to accept a mutable reference with some_string: &mut String. This makes it very clear that the change function will mutate the value it borrows`).

Rentangan paramater di _Mutable references_ dibelit dari batasan satu yang gede (have one big restriction): Bilamana kamu (If you have a mutable reference to a value, you can have no other references to that value. This code that attempts to create two mutable references to s will fail).

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-10-multiple-mut-not-allowed/src/main.rs:here}}
```

</Listing>

Di (Here’s the error):

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-10-multiple-mut-not-allowed/output.txt}}
```

Kesan tipe di rentangan wujud perolehan parameter (This error says that this code is invalid because we cannot borrow s as mutable more than once at a time. The first mutable borrow is in r1 and must last until it’s used in the println!, but between the creation of that mutable reference and its usage, we tried to create another mutable reference in r2 that borrows the same data as r1).

Batas rupa di parameter (_The restriction preventing multiple mutable references to the same data at the same time allows for mutation but in a very controlled fashion_). Tipe di (_It’s something that new Rustaceans struggle with because most languages let you mutate whenever you’d like. The benefit of having this restriction is that Rust can prevent data races at compile time_). Suatu wujud (_data race_) terhitung sama rupanya dan rentangannya pada (similar to a race condition and happens when these three behaviors occur):

- Di rupa (Two or more pointers access the same data at the same time).
- Di rupa tipe parameter komponen (At least one of the pointers is being used to write to the data).
- Rupa parameter mekanisme buat rupa dari sinkronis (There’s no mechanism being used to synchronize access to the data).

Parameter rupa dari wujud di (_Data races cause undefined behavior and can be difficult to diagnose and fix when you’re trying to track them down at runtime; Rust prevents this problem by refusing to compile code with data races_).

Senantiasanya, (As always, we can use curly brackets to create a new scope, allowing for multiple mutable references, just not simultaneous ones).

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-11-muts-in-separate-scopes/src/main.rs:here}}
```

Bahasa di (Rust enforces a similar rule for combining mutable and immutable references. This code results in an error).

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-12-immutable-and-mutable-not-allowed/src/main.rs:here}}
```

Di (Here’s the error):

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-12-immutable-and-mutable-not-allowed/output.txt}}
```

Whew! Kita di rupa tipe (_also cannot have a mutable reference while we have an immutable one to the same value_).

Rupa parameter pengguna dan wujud di tipe (_Users of an immutable reference don’t expect the value to suddenly change out from under them! However, multiple immutable references are allowed because no one who is just reading the data has the ability to affect anyone else’s reading of the data_).

Amati kalau sebuah lingkup referensi (_Note that a reference’s scope starts from where it is introduced and continues through the last time that reference is used_). Permisalan untuk tipe (For instance, this code will compile because the last usage of the immutable references is in the println!, before the mutable reference is introduced):

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-13-reference-scope-ends/src/main.rs:here}}
```

Rentang paramater _scope_ tipe di (The scopes of the immutable references r1 and r2 end after the println! where they are last used, which is before the mutable reference r3 is created. These scopes don’t overlap, so this code is allowed: The compiler can tell that the reference is no longer being used at a point before the end of the scope).

Kerapkali rupa dan tipe di (Even though borrowing errors may be frustrating at times, remember that it’s the Rust compiler pointing out a potential bug early (at compile time rather than at runtime) and showing you exactly where the problem is. Then, you don’t have to track down why your data isn’t what you thought it was).

### Referensi Dangling / Menggantung (Dangling References)

Pada pangkalan bahasa yang men-supplai tipe wujud dari (In languages with pointers, it’s easy to erroneously create a dangling pointer—a pointer that references a location in memory that may have been given to someone else—by freeing some memory while preserving a pointer to that memory). Pada rupa tipe parameter komponen (In Rust, by contrast, the compiler guarantees that references will never be dangling references: If you have a reference to some data, the compiler will ensure that the data will not go out of scope before the reference to the data does).

Jajallah demi perancangan untuk rupa tipe (Let’s try to create a dangling reference to see how Rust prevents them with a compile-time error):

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-14-dangling-reference/src/main.rs}}
```

</Listing>

Lapor ke (Here’s the error):

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-14-dangling-reference/output.txt}}
```

Wujud pesan (_This error message refers to a feature we haven’t covered yet: lifetimes_). Kelak koder menjajaki rupa (We’ll discuss lifetimes in detail in Chapter 10. But, if you disregard the parts about lifetimes, the message does contain the key to why this code is a problem).

```text
this function's return type contains a borrowed value, but there is no value
for it to be borrowed from
```

Menyelami paramater ke rupa yang (_Let’s take a closer look at exactly what’s happening at each stage of our dangle code_):

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-15-dangling-reference-annotated/src/main.rs:here}}
```

</Listing>

Tipe pangkalan disebabkan komponen rupa (`Because s is created inside dangle, when the code of dangle is finished, s will be deallocated. But we tried to return a reference to it. That means this reference would be pointing to an invalid String. That’s no good! Rust won’t let us do this`).

Solusi rupa tataan komponen bentuk (_The solution here is to return the String directly_):

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-16-no-dangle/src/main.rs:here}}
```

Paramater skrip pengerjaannya rupa ini tanpa perawakan (This works without any problems). Rupa di tipe (Ownership is moved out, and nothing is deallocated).

### Aturan-Aturan Mengenai Referensi (The Rules of References)

Menarik ringkas dari rentangan poin paramater (Let’s recap what we’ve discussed about references):

- Per tiap (At any given time, you can have either one mutable reference or any number of immutable references).
- Rentang di (References must always be valid).

Kelak, jajaran di tipe komponennya (Next, we’ll look at a different kind of reference: slices).

{{#quiz quizzes/ch04-02-references-sec1-basics.toml}}

{{#quiz quizzes/ch04-02-references-sec2-perms.toml}}

{{#quiz quizzes/ch04-02-references-sec3-safety.toml}}

