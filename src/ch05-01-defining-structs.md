## Mendefinisikan dan Membuat Instans Struct (Instantiating Structs)

Struct itu mirip dengan tuple yang telah dibahas pada bagian ["Tipe Tuple"][tuples]<!--
ignore -->, dalam hal keduanya menyimpan beberapa nilai yang saling terkait. Sama seperti tuple,
potongan-potongan penyusun struct bisa memiliki tipe data yang berbeda-beda. Berbeda dengan tuple, pada struct
Anda akan menamai setiap potongan data tersebut sehingga makna dari nilainya menjadi jelas. Menambahkan nama-nama
ini berarti bahwa struct jauh lebih fleksibel ketimbang tuple: Anda tak harus bergantung
pada urutan data untuk menentukan atau pun mengakses tiap nilai pada suatu instans (instance).

Untuk mendefinisikan sebuah struct, kita mengetikkan kata kunci (`keyword`) `struct` dan memberikan nama untuk keseluruhan struct tersebut. Sebuah
nama struct sebaiknya mendeskripsikan kegunaan atau makna dari rupa-rupa potongan data yang
dikelompokkan tersebut. Lantas, di dalam tanda kurung kurawal, kita mendefinisikan nama dan tipe data bagi
tiap potongan data, yang mana hal ini kita sebut sebagai _fields_ (kolom/bidang). Sebagai misal, Listing 5-1 memperlihatkan
sebuah struct yang menampung informasi terkait sebuah akun pengguna (user account).

<Listing number="5-1" file-name="src/main.rs" caption="Sebuah definisi struct dari tipe `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-01/src/main.rs:here}}
```

</Listing>

Untuk memanfaatkan sebuah struct seusai kita mendefinisikannya, kita membuat sebuah _instance_ (instans/wujud percontohan) dari tipe struct tersebut
lewat penspesifikasian nilai-nilai nyata (concrete values) untuk masing-masing *fields* (kolom). Kita menciptakan suatu *instance* dengan
menuliskan nama dari struct tersebut lalu membubuhkan tanda kurung kurawal pembungkus dari sepasang penamaan _`key:
value`_ (kunci: nilai), di mana parameternya (keys) adalah nama-nama *fields* dan rupa _values_-nya ialah berwujud nilai
data yang hendak kita simpan ke dalam *fields* terkait tersebut. Kita tidak diharuskan menspesifikasikan nama-nama *fields* tersebut
dalam urutan yang sama persis dengan urutan sewaktu kita mendeklarasikannya di definisi *struct*. Dengan kata lain (_In other words_), definisi tipe struct (*the struct definition*) bertindak layaknya templat rancangan umum bagi suatu tipe, dan tiap-tiap *instances* (instans) mengisi templat rancangan tersebut dengan data-data khusus guna melahirkan nilai (values) yang utuh dari tipe tersebut. Sebagai permisalan
dari bentuk rancangan tipe ini, kita bisa mendeklarasikan data seorang pengguna tertentu (*declare a particular user*) seperti yang ditunjukkan di Listing 5-2.

<Listing number="5-2" file-name="src/main.rs" caption="Menciptakan sebuah instans dari tipe `User` struct">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-02/src/main.rs:here}}
```

</Listing>

Untuk memperoleh sebuah nilai spesifik dari dalam struct, kita mendayagunakan (*dot notation*) atau wujud notasi titik. Sebagai peragaan (_For example, to access this user’s email address_), kita bisa memakai sintaks `user1.email`. Apabila wujud *instance*-nya (*If the instance is mutable*), kita diperkenankan untuk merubah nilai dari parameter yang ada (change a value by using the dot notation and assigning into a particular field). Di Listing 5-3 akan menunjukan (shows how to change the value in the email field of a mutable User instance).

<Listing number="5-3" file-name="src/main.rs" caption="Mengganti nilai dari sebuah *email field* (kolom e-mail) pada sebuah tipe instans yang bersifat *mutable* (User instance)">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-03/src/main.rs:here}}
```

</Listing>

Satu hal yang patut diawasi (_Note that the entire instance must be mutable_), Anda tak diperkenankan hanya menandai (_Rust doesn’t allow us to mark only certain fields as mutable_). Layaknya tataan dalam berbagai ekspresi lainnya (_As with any expression, we can construct a new instance of the struct as the last expression in the function body to implicitly return that new instance_).

Koding di (Listing 5-4) menunjukkan rupa sebuah fungsi (`build_user`) yang melontarkan tipe balikan wujud (_returns a `User` instance with the given email and username_). Adapun tipe paramater data lainnya yaitu (`The active field gets the value true, and the sign_in_count gets a value of 1`).

<Listing number="5-4" file-name="src/main.rs" caption="Sebuah fungsi (`build_user` function) yang menelan argumen berupa nilai email dan username lantas ia membalikkan tipe (returns a `User` instance)">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-04/src/main.rs:here}}
```

</Listing>

Memberikan penamaan bagi parameter fungsi (function parameters) sama persis dengan wujud penamaan _struct fields_-nya, sungguh dirasa wajar (makes sense), namun menuntut kita melakukan hal repetitif pada parameter (_having to repeat the email and username field names and variables is a bit tedious_). Apabila struktur datanya (_If the struct had more fields_), kegiatan menjejer penulisan setiap namanya berpotensi lebih bikin muak (_repeating each name would get even more annoying_). Syukurnya, (*Luckily, there’s a convenient shorthand!*) (terdapat pintasan nyaman yang praktis).

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-field-init-shorthand-when-variables-and-fields-have-the-same-name"></a>

### Mendayagunakan Fitur Pintasan Field Init (Using the Field Init Shorthand)

Dikarenakan penamaan parameter argumen dan nama struktur *field* (struct field names) adalah sama persis pada Listing 5-4, kita bisa menggunakan sintaks pintasan penulisan (field init shorthand syntax). Kita bisa menulis ulang `build_user` agar ia bekerja dengan cara yang sama persis tanpa perlu menduplikasi penulisan `username` dan `email`. Contoh penerapannya bisa disimak pada Listing 5-5.

<Listing number="5-5" file-name="src/main.rs" caption="Fungsi `build_user` yang mendayagunakan fitur *field init shorthand* karena parameter `username` dan `email`-nya bernama sama persis dengan nama-nama pada field *struct*-nya">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-05/src/main.rs:here}}
```

</Listing>

Di sini, kita membuat sebuah instans baru dari struct `User`, yang memuat kolom (*field*) bernama `email`. Kita hendak menargetkan nilai dari kolom `email` agar diisi dari nilai parameter `email` yang ada di fungsi `build_user`. Karena nama kolom `email` dan nama parameter `email` adalah persis sama, kita cukup menuliskan `email` saja alih-alih menuliskannya secara repetitif sebagai `email: email`.

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-instances-from-other-instances-with-struct-update-syntax"></a>

### Melahirkan Instans via Sintaks Struct Update (Creating Instances with Struct Update Syntax)

Kerap kali kita merasa sangat terbantu jika bisa melahirkan instans struct baru yang memuat sebagian besar nilai dari instans lainnya yang bertipe sepadan, namun dengan segelintir modifikasi dari nilai aslinya. Anda dimampukan melakukan ini dengan menggunakan sintaks _struct update_.

Pertama-tama, di dalam Listing 5-6 kita mempertunjukkan cara kuno dalam membuat instance `User` baru pada variabel `user2` yang menggunakan cara reguler, tanpa bantuan sintaks pembaruan (update syntax). Kita atur nilai baru untuk pengisian `email` sembari menyedot sisa *value* (nilai) dari instans `user1` yang telah kita ciptakan dari Listing 5-2 sebelumnya.

<Listing number="5-6" file-name="src/main.rs" caption="Menciptakan sebuah tipe *instance* bernama `user2` dengan menyalin keseluruhan nilainya dari `user1` terkecuali pada satu nilai modifikasinya">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-06/src/main.rs:here}}
```

</Listing>

Berbalut sintaks *struct update*, efek penciptaan nilai yang sama tersebut bisa terlahir dengan barisan kode yang jauh lebih sedikit, layaknya dipamerkan di Listing 5-7. Simbol `..` mensyaratkan bahwasanya sisa *fields* yang tidak di set nilainya secara implisit maka mereka wajib mencaplok atau mewarisi pengisian nilai *fields*-nya dari nilai yang disuplai di wujud instans tersebut.

<Listing number="5-7" file-name="src/main.rs" caption="Mendayagunakan sintaks *struct update* untuk menarget penempatan nilai `email` terbarukan buat instans variabel `user2` kendati masih mewarisi semua sisa nilai milik `user1`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-07/src/main.rs:here}}
```

</Listing>

Baris kode pada Listing 5-7 juga bertugas menciptakan sebuah *instance* di varibel `user2` di mana di dalamnya mengantongi nilai spesifik pada isian `email`-nya sendiri akan tetapi ia punya kemiripan seratus persen dalam memuat isi untuk *fields* pada isian `username`, `active`, serta `sign_in_count` layaknya nilai bawaan kepunyaan di instans `user1`. Karakter wujud sintaks perawakan awalan titik ganda `..user1` mutlak harus dibaringkan atau di posisikan secara *trailing* (akhir) sebagai pamungkas agar spesifikasi penyalinan bagi isian nilai sembarang fields dari rupa `user1` bisa mewarisinya, tapi walau disyaratkan wajib harus ditaruh di belakangan kita tetap saja diperbolehkan menjejer barisan pengisian kolom pada urutan bebas tak teratur acak apapun sewaktu penataan *struct*-nya dirumuskan.

Mohon dicamkan bahwasanya rupa _struct update syntax_ ini mendayagunakan perlambangan operasi tanda sama-dengan `=` layaknya proses *assignment* (penugasan) biasa; mekanisme dari proses sistem rentangan internal tipe wujud ekosistem nilai fungsional perlakuan ini menyebabkan operasi pemindahan kepemilikan lantas *move* (*just as we saw in the "Variables and Data Interacting with Move" section*). Di permisalan ini, kelak paska diciptakannya bentuk tipe instans variabel rupa dari wujud perawakan tipe komponen untuk tipe perawakan pada nilai parameter pangkalan (we can no longer use `user1` after creating `user2` because the `String` in the `username` field of `user1` was moved into `user2`). Andai programer meracik penataan komponen (If we had given `user2` new `String` values for both `email` and `username`), otomatis perlakuan tersebut membuat rentang hanya sebatas memanfaatkan rupa (and thus only used the `active` and `sign_in_count` values from `user1`). Olehnya itu (_then `user1` would still be valid after creating `user2`_). Parameter kedua isian rupa (_Both `active` and `sign_in_count` are types that implement the `Copy` trait_), alhasil perilaku tatanan data _stack-only_ (_so the behavior we discussed in the "Stack-Only Data: Copy" section would apply_). Koder senantiasa tak dilarang mendayagunakan (_We can also still use `user1.email` in this example, because its value was not moved out of `user1`_).

<!-- Old headings. Do not remove or links may break. -->

<a id="using-tuple-structs-without-named-fields-to-create-different-types"></a>

### Meretas Tipe Data Berbeda lewat Tuple Structs (Creating Different Types with Tuple Structs)

Rust juga mendukung tipe struct yang terlihat mirip dengan tuple, tipe ini dinamakan sebagai _tuple structs_. Struct jenis ini memilki kemaknaan ekstra (*added meaning*) melalui penyediaan nama tipe struct-nya, tetapi tidak menamai nilai setiap _fields_-nya; melainkan, ia hanya memberikan tipe datanya secara berurutan. Pendeklarasian tipe data _tuple structs_ sangat berfaedah manakala Anda bermaksud menamai kesatuan *tuple* tersebut menjadi tipe data unik ketimbang tipe *tuples* lainnya, dan dalam situasi di mana penamaan dari tiap masing-masing *fields* (seperti struct pada umumnya) dirasa terlalu berlebihan (_verbose_) atau redundan (_redundant_).

Guna mendefinisikan sebuah *tuple struct*, mulailah dengan *keyword* `struct` lantas dibarengi dengan nama tipe struct tersebut dan diikuti dengan tipe-tipe data yang berada di dalamnya (dalam kurung). Sebagai contoh rupa, di sini kita mendefinisikan sekaligus mempraktekkan pemakaian dua *tuple structs* bernama `Color` dan `Point`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-01-tuple-structs/src/main.rs}}
```

</Listing>

Sadarilah bahwa nilai di variabel `black` dan `origin` berstatus sebagai tipe data yang berbeda, lantaran keduanya terlahir dari *instance* dengan tipe _tuple struct_ yang beda. Setiap *struct* yang Anda definisikan merupakan tipenya masing-masing (_its own type_), kendati ragam tipe di dalam rupa *fields*-nya kemungkinan memuat tipe data yang berbaris identik. Misalkan, sebuah fungsi yang meminta parameter masukan bertipe `Color` niscaya bakal menolak dimasuki instans tipe wujud `Point` sebagai argumennya, sekalipun realitanya kedua tipe tersebut sama-sama diracik dari wujud susunan rupa tiga _value_ `i32`. Selain dari hal perihal itu, wujud perawakan tipe *tuple struct* amat serupa tabiatnya layaknya wujud tuple biasa; contohnya Anda sanggup memecahnya (_destructure_) ke rupa satuan bagian (*individual pieces*), lantas Anda pun leluasa meretas akses menggunakan ekstensi sintaks titik `.` diakhiri letak angka *index*-nya demi menyedot suatu nilai darinya. Bedanya dari sebuah tuple reguler (_Unlike tuples_), wujud rentang perawakan *tuple structs* mensyaratkan kepada Anda menyebutkan tipe wujud *struct* miliknya manakala Anda mengeksekusi (_destructure_). Umpamanya, kita mesti menulis `let Point(x, y, z) = origin;` jika bermaksud membelah nilai-nilai (_destructure the values_) dalam variabel `origin` lantas menyimpannya di penamaan variabel baru bernama `x`, `y`, beserta `z`.

<!-- Old headings. Do not remove or links may break. -->

<a id="unit-like-structs-without-any-fields"></a>

### Mendefinisikan Tipe Struct Beraliran Unit (Defining Unit-Like Structs)

Anda juga bisa mendefinisikan *struct* yang tidak memuat _fields_ sama sekali! Tipe data tak ber-_fields_ begini disebut _unit-like structs_ lantaran mereka bertingkah laku mirip rupa tipe unit `()` yang telah kita singgung di porsi bab "Tipe Tuple". Sebuah perawakan dari rancang wujud entitas _unit-like struct_ seringkali amat krusial dan mujarab apabila koder berupaya meng-_implement_ semacam sifat (*trait*) di sebuah *type* tapi dia sebenarnya tiada menghendaki adanya penyimpanan parameter nilai informasi data apapun ke tipe wujud (*store in the type itself*). Porsi bahasan sifat *traits* (_We’ll discuss traits in Chapter 10_) bakal didedahkan kelak. Berikut tertera contoh deklarasi instans *unit struct* beralias wujud nama tipe rupa `AlwaysEqual`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-04-unit-like-structs/src/main.rs}}
```

</Listing>

Untuk men-definisikan `AlwaysEqual`, kita pakai _keyword_ `struct`, disambung dengan nama yang dihendaki, dan ditutup oleh tanda titik koma (`;`). Tak membutuhkan kurung kurawal maupun tanda kurung biasa! Setelah itu, kita lantas meracik perwujudan (instance) tipe parameter dari `AlwaysEqual` lantas melabuhkannya ke wadah variabel `subject` melalui jalan serupa: memetik rupa penamaan yang di definisikan, murni tanpa sentuhan ragam *brackets* apapun. Andaikan saja nanti kelak kita menyuntik rancang wujud operasional (behavior) pada entitas bertipe ini semisal mematok kriteria jika ragam segala wujud nilai instans dari *struct* beralias (AlwaysEqual) bakal wajib dinilai selaku elemen yang takarannya ekuivalen (_always equal_) kepada seluruh (every instance) perbandingan tipe (any other type), boleh jadi buat memenuhi tuntutan eksperimen *testing*. Sungguh tiada paramater masukan data (*We wouldn’t need any data*) untuk mensahkan operasional rupa itu! Koder kelak (You’ll see in Chapter 10) menyelami parameter dan mendalami tatanan operasional *traits* dan mengimplementasikannya pada rupa tipe wujud manapun, utamanya wujud tipe seperti *unit-like structs*.

> ### Ownership untuk Data Struct (Ownership of Struct Data)
>
> Di struktur pendefinisian rupa tipe *struct* wujud entitas (`User`) di dalam Listing 5-1, kita memasang wujud data `String` (dimana entitas tipe miliknya berstatus *owned* / milik penuh) tinimbang memakai rupa tipe untuk rentangan *string slice* semacam tipe data perawakan `&str`. Ini merupakan *deliberate choice* (pilihan sengaja) sebab kita menuntut tiap perawakan wujud instans dari rentangan wujud *struct* tipe data ini mampu berkuasa 100% penuh atas (own all of its data) paramater rentangannya lantas menjadikannya terus berlaku (valid) senyampang masa keabsahan *struct* ini pula valid.
>
> Sangat sah dan mumpuni juga apabila ragam tipe *struct* diracik supaya mampu menampung (*store references*) simpanan untuk nilai rujukan tipe wujud data yang kepemilikannya (*owned*) bersandar ke tipe perawakan data entitas milik orang (lain), akan tetapi upaya ini mensyaratkan pemberdayaan dari paramater perlakuan umur / *lifetimes*, yakni sebentuk sarana pangkalan fungsional bawaan Rust yang (we’ll discuss in Chapter 10). Paramater fungsional alat (_Lifetimes_) ini men-sahkan rupa bahwasannya perawakan tipe rentang rujukan (data referenced) ke paramater *struct* itu tetap absah atau (*valid for as long as the struct is*). Katakanlah (Let’s say) Anda bersikukuh menyisipkan sebuah referensi di dalam _struct_ dengan alfa menjabarkan perawakan spesifikasi untuk (_lifetimes_), rentangan tataan di dalam (_like the following in src/main.rs_) tentu memicu kode untuk berbuat lapor *error*:
>
> <Listing file-name="src/main.rs">
>
> <!-- CAN'T EXTRACT SEE https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust,ignore,does_not_compile
> struct User {
>     active: bool,
>     username: &str,
>     email: &str,
>     sign_in_count: u64,
> }
>
> fn main() {
>     let user1 = User {
>         active: true,
>         username: "someusername123",
>         email: "someone@example.com",
>         sign_in_count: 1,
>     };
> }
> ```
>
> </Listing>
>
> Sang kompiler bakal ber-argumentasi (The compiler will complain that it needs lifetime specifiers):
>
> ```console
> $ cargo run
>    Compiling structs v0.1.0 (file:///projects/structs)
> error[E0106]: missing lifetime specifier
>  --> src/main.rs:3:15
>   |
> 3 |     username: &str,
>   |               ^ expected named lifetime parameter
>   |
> help: consider introducing a named lifetime parameter
>   |
> 1 ~ struct User<'a> {
> 2 |     active: bool,
> 3 ~     username: &'a str,
>   |
>
> error[E0106]: missing lifetime specifier
>  --> src/main.rs:4:12
>   |
> 4 |     email: &str,
>   |            ^ expected named lifetime parameter
>   |
> help: consider introducing a named lifetime parameter
>   |
> 1 ~ struct User<'a> {
> 2 |     active: bool,
> 3 |     username: &str,
> 4 ~     email: &'a str,
>   |
>
> For more information about this error, try `rustc --explain E0106`.
> error: could not compile `structs` (bin "structs") due to 2 previous errors
> ```
>
> Di Bab 10 kelak, kita akan membedah jalan keluar menambal perihal _errors_ tipe begini agar rentangan parameter tipe referensimu dapat bernaung ke perawakan *structs*. Namum untuk kurun sementara (_but for now_), kita obati hal galat semacam rupa wujud tipe ini dengan memasang wujud data yang memiliki paramater porsi *owned* misal diwujudkan ke wujud *type* `String`, alih-alih melempar rentang parameter rujukan nilai ke tipe macam `&str`.

<!-- manual-regeneration
for the error above
after running update-rustc.sh:
pbcopy < listings/ch05-using-structs-to-structure-related-data/no-listing-02-reference-in-struct/output.txt
paste above
add `> ` before every line -->

[tuples]: ch03-02-data-types.html#the-tuple-type
[move]: ch04-01-what-is-ownership.html#variables-and-data-interacting-with-move
[copy]: ch04-01-what-is-ownership.html#stack-only-data-copy

{{#quiz quizzes/ch05-01-structs.toml}}


<!-- manual-regeneration
for the error above
after running update-rustc.sh:
pbcopy < listings/ch05-using-structs-to-structure-related-data/no-listing-02-reference-in-struct/output.txt
paste above
add `> ` before every line -->

[tuples]: ch03-02-data-types.html#the-tuple-type
[move]: ch04-01-what-is-ownership.html#variables-and-data-interacting-with-move
[copy]: ch04-01-what-is-ownership.html#stack-only-data-copy

{{#quiz quizzes/ch05-01-structs.toml}}


