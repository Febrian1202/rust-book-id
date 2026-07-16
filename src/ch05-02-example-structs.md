## Sebuah Contoh Program yang Menggunakan Structs

Demi memahami kapan kita sebaiknya menggunakan structs (*To understand when we might want to use structs, let’s write a program that calculates the area of a rectangle*), mari kita tulis sebuah program yang menghitung luas sebuah persegi panjang. Kita akan memulai dengan menggunakan variabel-variabel tunggal dan kemudian melakukan pemfaktoran ulang (refactor) pada program tersebut hingga kita akhirnya menggunakan structs.

Mari kita buat sebuah *binary project* baru dengan Cargo bernama `rectangles` yang akan menerima lebar dan tinggi sebuah persegi panjang dalam satuan piksel dan menghitung luas persegi panjang tersebut. Listing 5-8 menunjukkan sebuah program pendek dengan satu cara untuk melakukan hal tersebut di dalam `src/main.rs` proyek kita.

<Listing number="5-8" file-name="src/main.rs" caption="Menghitung luas persegi panjang berdasarkan variabel lebar dan tinggi yang terpisah">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/src/main.rs:all}}
```

</Listing>

Sekarang, jalankan program ini menggunakan `cargo run`:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/output.txt}}
```

Kode ini berhasil mengetahui luas dari persegi panjang dengan memanggil fungsi `area` beserta setiap dimensinya, namun kita dapat berbuat lebih baik guna membuat kode ini jelas dan lebih terbaca (*clear and readable*).

Ganjalan (masalah) dari kode ini tampak jelas pada *signature* (tanda tangan) fungsi `area`:

```rust,ignore
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-08/src/main.rs:here}}
```

Fungsi `area` seharusnya menghitung luas dari *satu* persegi panjang, namun fungsi yang kita tulis memiliki dua buah parameter, dan tidak ada kejelasan di mana pun di dalam program kita yang menyatakan bahwa kedua parameter tersebut saling terkait. Hal ini akan terasa lebih mudah dibaca serta lebih mudah untuk dikelola apabila kita mengelompokkan lebar (*width*) dan tinggi (*height*) secara bersamaan. Kita telah membahas satu cara untuk melakukannya di bagian "Tipe Tuple" (Bab 3): yakni dengan menggunakan *tuples*.

### Pemfaktoran Ulang Memakai Tuples (Refactoring with Tuples)

Listing 5-9 menampilkan versi lain dari program kita yang menggunakan *tuples*.

<Listing number="5-9" file-name="src/main.rs" caption="Menspesifikasikan ukuran lebar dan tinggi persegi panjang menggunakan *tuple*">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-09/src/main.rs}}
```

</Listing>

Dalam satu hal, program ini menjadi jauh lebih baik. *Tuples* mengizinkan kita membubuhkan sedikit lebih banyak struktur, dan saat ini kita hanya meneruskan satu argumen saja. Akan tetapi secara berbeda, tipe versi ini justru tidaklah cukup jelas: *Tuples* tidak menamai setiap elemen-elemen mereka, hal ini memaksa kita untuk mengindeks satu-per-satu bagian-bagian dari suatu tuple, sehingga menyulitkan proses pembacaan pada proses kalkulasinya (making our calculation less obvious).

Sebenarnya apabila urutan lebar dan tinggi tertukar, ini tidak akan merusak hasil kalkulasi luas persegi panjangnya, namun jika kita ingin menggambar rupa persegi panjang pada layar, maka urutan pastilah sangat dipertimbangkan! Kita wajib untuk terus mengingat bahwa `width` merupakan *tuple index* letak `0` dan sedangkan `height` itu letaknya di *tuple index* nilai `1`. Keruwetan macam ini tentu membuat orang lain kesusahan dalam memahami saat mereka hendak memanfaatkan kode buatan kita. Alhasil dikarenakan program rancangan kita tak memiliki kemampuan me-representasikan arti dibalik serangkaian kodingan datanya, peluang melahirkan bermacam *errors* sangatlah dimudahkan.

<!-- Old headings. Do not remove or links may break. -->

<a id="refactoring-with-structs-adding-more-meaning"></a>

### Pemfaktoran Ulang Lewat Structs (Refactoring with Structs)

Kita memberdayakan peranan *structs* untuk mempertegas pemaknaan melalui pelabelan data. Kita mampu menyulap wujud entitas *tuple* yang sedang kita manfaatkan sekarang menjadi sesosok tipe *struct* dengan nama khusus, lengkap dengan nama-nama teruntuk bagian-bagian komponen data pembentuknya, sepertimana terlihat dalam Listing 5-10.

<Listing number="5-10" file-name="src/main.rs" caption="Mendefinisikan *struct* `Rectangle`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-10/src/main.rs}}
```

</Listing>

Di mari, kita telah merumuskan perawakan sebuah *struct* lantas menyematkan nama `Rectangle` kepadanya. Pada area dalam kungkungan tanda kurung kurawal, barisan *fields* kita definisikan menjadi porsi pengisian rupa nilai dari wujud tipe kolom bernama `width` juga kolom dari parameter yang di naungi sebutan `height`, yang mana kesemuanya dipatok berjenis parameter dengan wujud nilai tipe dasar ke pangkalan berjenis angka bulat numerik dari rupa `u32`. Setelah meracik struktur *struct* kita, maka di dalam ruang lingkup fungsi rupa _(Then, in `main`, we created a particular instance of `Rectangle` that has a width of `30` and a height of `50`)_ kita telah merealisasikan atau merancang sebidang _instance_ khusus kepunyaan `Rectangle` beserta sepasang konfigurasi *value*-nya yakni rupa dari _width_ bertipikal nilai (`30`) serta _height_ pada nilai rentangan di angka (`50`).

Sebuah instrumen fungsi _(Our `area` function is now defined with one parameter, which we’ve named `rectangle`, whose type is an immutable borrow of a struct `Rectangle` instance)_ kini telah diperbarui dimana pendefinisiannya dipasangkan tipe pangkalan _one parameter_, lalu dinamai sebagai _(`rectangle`)_, tipenya menyandang status tipe bentuk pinjaman (_immutable borrow_) kepada bentuk instans wujud komponen bertipe *struct* _(`Rectangle`)_. Tilik di Bab 4 _(As mentioned in Chapter 4, we want to borrow the struct rather than take ownership of it)_, jika bahwasannya (*we want to borrow the struct rather than take ownership of it*). Oleh karena rupa peminjaman nilai itulah _(This way, `main` retains its ownership and can continue using `rect1`, which is the reason we use the `&` in the function signature and where we call the function)_, tipe fungsi parameter `main` tetap menjaga *ownership* lantas masih leluasa menggunakan si _(`rect1`)_, alasan di baliknya pun jelas sebab pengerahan elemen rupa sintaks _(`&`)_ tersemat mantap di penanda (_function signature_) begitupula diletak kala parameter fungsi `area` itu dijajal beroperasional.

Fungsi `area` beraksi meretas isian fungsional rupa _(accesses the `width` and `height` fields of the `Rectangle` instance)_ (camkan, proses ekstraksi peng-akses-an _fields_ kepada *borrowed struct instance* sama sekali menolak pemindahan kepemilikan lantas `moves` pada ragam *value* milik *fields* tersebut, lantaran dari kepatuhan nilai tipe komponen itu kalian kerap kali menemukan praktek _borrows_ ke entitas _structs_). Model sintaks (_Our function signature for area now says exactly what we mean: Calculate the area of Rectangle, using its width and height fields_). Format ini mempertegas rupa _(This conveys that the width and height are related to each other, and it gives descriptive names to the values rather than using the tuple index values of `0` and `1`)_. Jelasnya ini sungguh suatu keuntungan kejelasan (*This is a win for clarity*).

<!-- Old headings. Do not remove or links may break. -->

<a id="adding-useful-functionality-with-derived-traits"></a>

### Memberdayakan Fungsionalitas Menggunakan *Derived Traits* (Adding Functionality with Derived Traits)

Sungguh akan berfaedah rasanya andaikata kita mampu menelurkan atau menampakkan isi dari sebuah _instance_ `Rectangle` pada saat kita me-_debug_ program kita lantas melihat rupa nilai pada semua *fields*-nya. Di Listing 5-11 dicoba pemakaian _macro_ [`println!`][println]<!-- ignore --> sebagaimana yang lumrah kita aplikasikan di porsi materi bab-bab kemarin. Namun, rupanya usaha ini membentur kegagalan.

<Listing number="5-11" file-name="src/main.rs" caption="Berupaya menampilkan pangkalan instans `Rectangle`">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/src/main.rs}}
```

</Listing>

Tatkala kita mengkompilasi kode ini, kita diterpa oleh wujud dari pangkalan (_error_) yang bermuatan pesan utama seperti:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/output.txt:3}}
```

Bentuk makro dari rupa `println!` mampu beraksi memanipulasi pelbagai rupa pemformatan keluaran teks, namun menurut format pakem dasarnya (*by default*), kurung kurawal menginstruksikan `println!` agar menuruti pakem format rupa bawaan (*formatting*) yang dikenal sebagai pangkalan parameter *Display*: yaitu format keluaran (*output*) luasan bentuk diperuntukkan untuk porsi audiens langsung/end-user murni secara harafiah. Sejumlah wujud tipe primitif (The primitive types we’ve seen so far) telah menunjang fungsional `Display` secara mendarah daging semenjak asal kelahirannya dikarenakan hanya ada satu wujud interpretasi sewajarnya demi menampilkan wujud *primitive type* di benak audiens awam/pengguna (user). Kendati berbeda kasus bila dikawinkan dengan tipe berwujud komponen struct, rupa jalan `println!` sewajarnya dalam menggodok output berkesan ambigu bin rancu: Anda sudi ada letak simbol komanya kah apa tak perlu? Bisakah sekalian menampakkan rupa *curly brackets*? Wajib terpampang luaskah sekalian jajaran format dari keseluruhan *fields*? Berlandaskan keambiguan sifat tipe struktur inilah (*Due to this ambiguity*), Rust tiada ingin menjajal menebak-nebak selera Anda, dampaknya *structs* tak lantas difasilitasi ketersediaan dukungan rupa fungsional untuk *trait* `Display` agar manjur bila dikawinkan bersama rupa *placeholder* `{}` pemanggilan makro rupa parameter di *println!*.

Andaikata rupa (If we continue reading the errors, we’ll find this helpful note), lantas ditelisik dalam ke muatan rentang pesannya, bakal ketemu catatan apik ini:

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-11/output.txt:9:10}}
```

Ujilah anjuran ini (Let’s try it!) Rupa wujud pangkalan panggilannya sekarang (The `println!` macro call will now look like `println!("rect1 is {rect1:?}");`). Sisipan bentuk tipe penanda `:?` (specifier `:?` inside the curly brackets) menugaskan *println!* (tells `println!` we want to use an output format called `Debug`) agar outputnya beralih mempergunakan format berjuluk tipe fungsional rentangan rupa _Debug_. Parameter _(The `Debug` trait enables us to print our struct in a way that is useful for developers so that we can see its value while we’re debugging our code)_, sebuah perlengkapan khusus memfasilitasi _developer_ men-siasati kemunculan tampilan wujud tipe-tipe fungsional sewaktu memantau dan memilah parameter nilai *value* guna tujuan kerja *debugging*.

Perbarui lalu susun _compile_ ulang (*Compile the code with this change*). Waduh! (_Drat! We still get an error_):

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-01-debug/output.txt:3}}
```

Balik kembali ke wujud rupa asupan pangkalan (`But again, the compiler gives us a helpful note`):

```text
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-01-debug/output.txt:9:10}}
```

Lingkungan (*Rust _does_ include functionality to print out debugging information, but we have to explicitly opt in to make that functionality available for our struct*). Sekalipun bahasa mumpuni ini memboyong fungsional cetak (*print*) informasi wujud pem-*debug*-an secara pangkalan bawaannya, koder tak luput berkewajiban me-registrasikan ketersediaannya (opt in) rupa paramaternya supaya fasilitas tersebut berfungsi khusus ke wujud rentangan entitas `struct` yang dicetuskan. Demi merealisasikan hasrat itu (To do that, we add the outer attribute `#[derive(Debug)]` just before the struct definition, as shown in Listing 5-12), paramater ini meretas tipe rupa atribut (*attribute*) tempelan yang mendarat di awalan persis letaknya didepan rentangan rumusan paramater *struct*.

<Listing number="5-12" file-name="src/main.rs" caption="Mencatut embel tipe rupa penambahan parameter atribut turunan (`derive` attribute) untuk memanggil dukungan *trait* pangkalan `Debug` lalu men-*print* (cetak) nilai komponen di `Rectangle` dengan pangkalan tipe format *debug*">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-12/src/main.rs}}
```

</Listing>

Tatkala programnya dipacu (Now when we run the program, we won’t get any errors, and we’ll see the following output), ketiadaan lapor _error_ terpampang lantas mendapati luaran rupa wujud format semacam ini:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/listing-05-12/output.txt}}
```

Keren abis (_Nice!_) Parameternya mungkin tak terbilang elok nian (_It’s not the prettiest output, but it shows the values of all the fields for this instance, which would definitely help during debugging_), tapi nilai di kesemua rentangan _fields_-nya telah nampak (shows the values of all the fields), andil rupa paramater rupa begini ini mantap membeking fase debug *debugging* (_which would definitely help during debugging_). Andaikata wujud entitas *structs* bertubuh membengkak dan kian gemuk (_When we have larger structs, it’s useful to have output that’s a bit easier to read; in those cases, we can use `{:#?}` instead of `{:?}` in the `println!` string_), menyengajakan (use `{:#?}` instead of `{:?}`) sangat krusial mencerahkan barisan baca (*easier to read*). Model misal (In this example, using the `{:#?}` style will output the following) penempatan wujud pangkalan `{:#?}` formatnya jadi:

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/output-only-02-pretty-debug/output.txt}}
```

Alternatif jalan untuk peruntukan percetakan informasi ini dengan membonceng (Another way to print out a value using the `Debug` format is to use the [`dbg!` macro][dbg]<!-- ignore -->), yang (which takes ownership of an expression (as opposed to `println!`, which takes a reference), prints the file and line number of where that `dbg!` macro call occurs in your code along with the resultant value of that expression, and returns ownership of the value). 

> Note: Parameter eksekusi di bentuk tipe (Calling the `dbg!` macro prints to the standard error console stream (`stderr`), as opposed to `println!`, which prints to the standard output console stream (`stdout`)). Koder akan (We’ll talk more about `stderr` and `stdout` in the "Redirecting Errors to Standard Error" section in Chapter 12) di Bab ke-12.

Tilik paramater teladan penempatan berikut (_Here’s an example where we’re interested in the value that gets assigned to the `width` field, as well as the value of the whole struct in `rect1`_):

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-05-dbg-macro/src/main.rs}}
```

Programer dipersilahkan menaruh (_We can put `dbg!` around the expression `30 * scale` and, because `dbg!` returns ownership of the expression’s value, the `width` field will get the same value as if we didn’t have the `dbg!` call there_). Tak elok rasanya membiarkan (_We don’t want `dbg!` to take ownership of `rect1`, so we use a reference to `rect1` in the next call_). Performa wujud tatanan lapor di luaran cetak (*output*)-nya (Here’s what the output of this example looks like):

```console
{{#include ../listings/ch05-using-structs-to-structure-related-data/no-listing-05-dbg-macro/output.txt}}
```

Koder memonitor tipe dari luaran bagian (first bit of output came from `src/main.rs` line 10 where we’re debugging the expression `30 * scale`, and its resultant value is `60` (the `Debug` formatting implemented for integers is to print only their value)). Rupa tipe pemanggilan (The dbg! call on line 14 of src/main.rs outputs the value of &rect1, which is the Rectangle struct). Pemunculan tampilannya meretas (This output uses the pretty `Debug` formatting of the `Rectangle` type). Eksekutor dari rupa makro ini, diyakini `dbg!` lumayan (_can be really helpful when you’re trying to figure out what your code is doing!_).

Menggandeng fungsional dari tipe rupa paramater (_In addition to the `Debug` trait, Rust has provided a number of traits for us to use with the `derive` attribute that can add useful behavior to our custom types_). Varian-varian wujud dari (_Those traits and their behaviors are listed in Appendix C_). Bab 10 mengulas tuntas (We’ll cover how to implement these traits with custom behavior as well as how to create your own traits in Chapter 10). Ada deretan wujud paramater (There are also many attributes other than `derive`; for more information, see the "Attributes" section of the Rust Reference).

Fungsi luasan atau `area` milik kita ini kian (_Our area function is very specific: It only computes the area of rectangles_). Rupa di pangkalan wujud bakal sangat bermakna (It would be helpful to tie this behavior more closely to our Rectangle struct because it won’t work with any other type). Silahkan melompat untuk mendaulat porsi (Let’s look at how we can continue to refactor this code by turning the `area` function into an `area` method defined on our `Rectangle` type).

[the-tuple-type]: ch03-02-data-types.html#the-tuple-type
[app-c]: appendix-03-derivable-traits.md
[println]: ../std/macro.println.html
[dbg]: ../std/macro.dbg.html
[err]: ch12-06-writing-to-stderr-instead-of-stdout.html
[attributes]: ../reference/attributes.html

{{#quiz quizzes/ch05-02-example-structs.toml}}

