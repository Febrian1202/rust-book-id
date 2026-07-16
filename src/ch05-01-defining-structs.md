## Mendefinisikan dan Membuat Instans Struct (Instantiating Structs)

Struct itu mirip dengan tuple yang telah dibahas pada bagian ["Tipe Tuple"][tuples]<!--
ignore -->, dalam hal keduanya menyimpan beberapa nilai terkait. Sama seperti tuple,
potongan-potongan penyusun struct bisa memiliki tipe data yang berbeda-beda. Berbeda dengan tuple, pada struct
Anda akan menamai setiap potongan data tersebut sehingga jelas apa makna nilainya. Menambahkan nama-nama
ini berarti bahwa struct jauh lebih fleksibel ketimbang tuple: Anda tak harus berpatokan
pada urutan data untuk menentukan atau pun mengakses tiap nilai pada suatu instans (instance).

Untuk mendefinisikan sebuah struct, kita mengetikkan keyword `struct` dan menamai keseluruhan struct tersebut. Sebuah
nama struct sebaiknya mendeskripsikan signifikansi rupa-rupa potongan data yang
dikelompokkan tersebut. Lantas, di balik tanda kurung kurawal, kita mendefinisikan nama dan tipe bagi
potongan data, yang mana ini kita sebut sebagai _fields_ (kolom/medan/bidang). Sebagai misal, Listing 5-1 memperlihatkan
struct yang menampung informasi seputar sebuah akun pengguna (user account).

<Listing number="5-1" file-name="src/main.rs" caption="Sebuah definsi struct dari tipe `User`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-01/src/main.rs:here}}
```

</Listing>

Untuk memanfaatkan sebuah struct seusai kita mendefinisikannya, kita mencipta _instance_ (instans/perwujudan nyata) dari tipe struct tersebut
lewat penspesifikasian nilai-nilai konkret (concrete values) untuk masing-masing bidang/kolom (*fields*). Kita menciptakan suatu *instance* dengan
menuliskan nama bagi struct tersebut lalu membubuhkan tanda kurung kurawal pembungkus dari sepasang penamaan _`key:
value`_ (kunci: nilai), di mana parameternya *keys* memegang dan sebagai nama untuk rupa *fields* dan rupa _values_-nya ialah berwujud parameter
data atau nilai yang hendak kita isikan / simpan ke rentangan wujud *fields* terkait tersebut. Pemrogram tak harus menspesifikasikan kolom/bidang
dalam pangkalan urutan serupa dari yang telah kita peruntukkan sewaktu mendeklarasikannya di wujud tipe rentang *struct*. Secara bahasanya (_In other words_), rupa parameter tipe (_the struct definition is like a general template for the type, and instances fill in that template with particular data to create values of the type_). Untuk misal
rentang tipe wujud ini, kami mampu mendaftarkan wujud satu _user_ khusus (_declare a particular user as shown in Listing 5-2_).

<Listing number="5-2" file-name="src/main.rs" caption="Melahirkan rupa wujud instans (_Creating an instance of the User struct_)">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-02/src/main.rs:here}}
```

</Listing>

Meretas dan mengakses data nilai spesifik dari dalam struct, parameter pengoperasiannya memakai (_dot notation_) atau wujud rupa penanda titik. Penggambarannya (_For example, to access this user’s email address, we use `user1.email`_). Apabila wujud parameternya (If the instance is mutable, we can change a value by using the dot notation and assigning into a particular field). (Listing 5-3 shows how to change the value in the email field of a mutable User instance).

<Listing number="5-3" file-name="src/main.rs" caption="Mengganti paramater nilai dari _field_ atau kolom nama (email field of a User instance)">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-03/src/main.rs:here}}
```

</Listing>

Awasi (_Note that the entire instance must be mutable; Rust doesn’t allow us to mark only certain fields as mutable_). Rentangan tataan fungsional paramaternya lantas wujudnya seperti (_As with any expression, we can construct a new instance of the struct as the last expression in the function body to implicitly return that new instance_).

Koding di (Listing 5-4 shows a `build_user` function that returns a `User` instance with the given email and username). Wujud dan paramater di tipe (`The active field gets the value true, and the sign_in_count gets a value of 1`).

<Listing number="5-4" file-name="src/main.rs" caption="Sebidang (A `build_user` function that takes an email and username and returns a `User` instance)">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-04/src/main.rs:here}}
```

</Listing>

Jajaran tipe di parameternya wajar bila (_It makes sense to name the function parameters with the same name as the struct fields, but having to repeat the email and username field names and variables is a bit tedious_). Apabila (_If the struct had more fields, repeating each name would get even more annoying_). Untungnya (_Luckily, there’s a convenient shorthand!_)

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-field-init-shorthand-when-variables-and-fields-have-the-same-name"></a>

### Mendayagunakan Fitur Pintasan Field Init (Using the Field Init Shorthand)

Disebabkan karena tataan (Because the parameter names and the struct field names are exactly the same in Listing 5-4, we can use the field init shorthand syntax to rewrite `build_user` so that it behaves exactly the same but doesn’t have the repetition of `username` and `email`, as shown in Listing 5-5).

<Listing number="5-5" file-name="src/main.rs" caption="Rupa bentuk (A `build_user` function that uses field init shorthand because the `username` and `email` parameters have the same name as struct fields)">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-05/src/main.rs:here}}
```

</Listing>

Rentangan paramater (_Here, we’re creating a new instance of the `User` struct, which has a field named `email`_). Programer (We want to set the `email` field’s value to the value in the `email` parameter of the `build_user` function). Disebabkan (_Because the `email` field and the `email` parameter have the same name, we only need to write `email` rather than `email: email`_).

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-instances-from-other-instances-with-struct-update-syntax"></a>

### Melahirkan Instans via Sintaks Struct Update (Creating Instances with Struct Update Syntax)

Kerap sangat terbantu tipe rancangan (It’s often useful to create a new instance of a struct that includes most of the values from another instance of the same type, but changes some of them). Programer (You can do this using struct update syntax).

Di parameter (First, in Listing 5-6 we show how to create a new `User` instance in `user2` in the regular way, without the update syntax). Lantas kami atur (We set a new value for `email` but otherwise use the same values from `user1` that we created in Listing 5-2).

<Listing number="5-6" file-name="src/main.rs" caption="Pembangkitan (Creating a new `User` instance using all but one of the values from `user1`)">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-06/src/main.rs:here}}
```

</Listing>

Berbalut sintaks paramater dari (_Using struct update syntax, we can achieve the same effect with less code, as shown in Listing 5-7_). Tipe fungsional (_The syntax `..` specifies that the remaining fields not explicitly set should have the same value as the fields in the given instance_).

<Listing number="5-7" file-name="src/main.rs" caption="Mendayagunakan (Using struct update syntax to set a new `email` value for a `User` instance but to use the rest of the values from `user1`)">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-07/src/main.rs:here}}
```

</Listing>

Parameter (_The code in Listing 5-7 also creates an instance in `user2` that has a different value for `email` but has the same values for the `username`, `active`, and `sign_in_count` fields from `user1`_). Tipe rentangan (The `..user1` must come last to specify that any remaining fields should get their values from the corresponding fields in `user1`, but we can choose to specify values for as many fields as we want in any order, regardless of the order of the fields in the struct’s definition).

Camkan jikalau (Note that the struct update syntax uses `=` like an assignment; this is because it moves the data, just as we saw in the "Variables and Data Interacting with Move" section). Perumpamaan (In this example, we can no longer use `user1` after creating `user2` because the `String` in the `username` field of `user1` was moved into `user2`). Andai koder menyerahkan (If we had given `user2` new `String` values for both `email` and `username`, and thus only used the `active` and `sign_in_count` values from `user1`, then `user1` would still be valid after creating `user2`). Jajaran (Both `active` and `sign_in_count` are types that implement the `Copy` trait, so the behavior we discussed in the "Stack-Only Data: Copy" section would apply). Lantas juga (We can also still use `user1.email` in this example, because its value was not moved out of `user1`).

<!-- Old headings. Do not remove or links may break. -->

<a id="using-tuple-structs-without-named-fields-to-create-different-types"></a>

### Meretas Tipe Data Berbeda lewat Tuple Structs (Creating Different Types with Tuple Structs)

Aplikasi dari kompilator (Rust also supports structs that look similar to tuples, called _tuple structs_). Paramater (Tuple structs have the added meaning the struct name provides but don’t have names associated with their fields; rather, they just have the types of the fields). Rupa bentuk ini (_Tuple structs are useful when you want to give the whole tuple a name and make the tuple a different type from other tuples, and when naming each field as in a regular struct would be verbose or redundant_).

Guna mendaulat wujud tataan (_To define a tuple struct, start with the `struct` keyword and the struct name followed by the types in the tuple_). Misal (For example, here we define and use two tuple structs named `Color` and `Point`):

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-01-tuple-structs/src/main.rs}}
```

</Listing>

Tilik wujud dan rentangan dari (Note that the `black` and `origin` values are different types because they’re instances of different tuple structs). Setiap (Each struct you define is its own type, even though the fields within the struct might have the same types). Parameter (For example, a function that takes a parameter of type `Color` cannot take a `Point` as an argument, even though both types are made up of three `i32` values). Beranjak dari situ, (Otherwise, tuple struct instances are similar to tuples in that you can destructure them into their individual pieces, and you can use a `.` followed by the index to access an individual value). Kontras dari pangkalan (Unlike tuples, tuple structs require you to name the type of the struct when you destructure them). Tipe (For example, we would write `let Point(x, y, z) = origin;` to destructure the values in the `origin` point into variables named `x`, `y`, and `z`).

<!-- Old headings. Do not remove or links may break. -->

<a id="unit-like-structs-without-any-fields"></a>

### Mendefinisikan Tipe Struct Beraliran Unit (Defining Unit-Like Structs)

Koder di (You can also define structs that don’t have any fields!) Penamaan entitas macam rupa begini (These are called _unit-like structs_ because they behave similarly to `()`, the unit type that we mentioned in "The Tuple Type" section). Tipe pangkalan rentangan ini (Unit-like structs can be useful when you need to implement a trait on some type but don’t have any data that you want to store in the type itself). Pangkalan (We’ll discuss traits in Chapter 10). Misal (Here’s an example of declaring and instantiating a unit struct named `AlwaysEqual`):

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-04-unit-like-structs/src/main.rs}}
```

</Listing>

Di rentangan (To define `AlwaysEqual`, we use the `struct` keyword, the name we want, and then a semicolon). Nihil wujud di (No need for curly brackets or parentheses!) Lantas (Then, we can get an instance of `AlwaysEqual` in the `subject` variable in a similar way: using the name we defined, without any curly brackets or parentheses). Bayangkan paramater rupa-rupa di (Imagine that later we’ll implement behavior for this type such that every instance of `AlwaysEqual` is always equal to every instance of any other type, perhaps to have a known result for testing purposes). Kami (We wouldn’t need any data to implement that behavior!) (You’ll see in Chapter 10 how to define traits and implement them on any type, including unit-like structs).

> ### Ownership untuk Data Struct (Ownership of Struct Data)
>
> Mengamati rentangan wujud (In the `User` struct definition in Listing 5-1, we used the owned `String` type rather than the `&str` string slice type). Mempertimbangkan (This is a deliberate choice because we want each instance of this struct to own all of its data and for that data to be valid for as long as the entire struct is valid).
>
> Hal yang tak asing buat tipe ini (It’s also possible for structs to store references to data owned by something else, but to do so requires the use of _lifetimes_, a Rust feature that we’ll discuss in Chapter 10). Tipe rupa (_Lifetimes ensure that the data referenced by a struct is valid for as long as the struct is_). Umpamanya (Let’s say you try to store a reference in a struct without specifying lifetimes, like the following in _src/main.rs_; this won’t work):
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
> Alat (The compiler will complain that it needs lifetime specifiers):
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
> Melangkah (In Chapter 10, we’ll discuss how to fix these errors so that you can store references in structs, but for now, we’ll fix errors like these using owned types like `String` instead of references like `&str`).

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

