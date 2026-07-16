## Mendefinisikan Enum (Defining an Enum)

Struct (Where structs give you a way of grouping together related fields and data, like a `Rectangle` with its `width` and `height`, enums give you a way of saying a value is one of a possible set of values). Ibarat kata (_For example, we may want to say that `Rectangle` is one of a set of possible shapes that also includes `Circle` and `Triangle`_). Merealisasikannya (_To do this, Rust allows us to encode these possibilities as an enum_).

Telusuri _(Let’s look at a situation we might want to express in code and see why enums are useful and more appropriate than structs in this case)_. Kita _(Say we need to work with IP addresses)_. Sampai (`Currently, two major standards are used for IP addresses: version four and version six`). Keduanya (_Because these are the only possibilities for an IP address that our program will come across, we can enumerate all possible variants, which is where enumeration gets its name_).

Entitas (`Any IP address can be either a version four or a version six address, but not both at the same time`). Tipe _(That property of IP addresses makes the enum data structure appropriate because an enum value can only be one of its variants)_. Berbarengan (_Both version four and version six addresses are still fundamentally IP addresses, so they should be treated as the same type when the code is handling situations that apply to any kind of IP address_).

Menerapkannya (_We can express this concept in code by defining an `IpAddrKind` enumeration and listing the possible kinds an IP address can be, `V4` and `V6`_). Parameter (These are the variants of the enum):

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:def}}
```

_IpAddrKind_ (IpAddrKind is now a custom data type that we can use elsewhere in our code).

### Nilai-Nilai Enum (Enum Values)

Koder leluasa (_We can create instances of each of the two variants of `IpAddrKind` like this_):

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:instance}}
```

Perhatikan (_Note that the variants of the enum are namespaced under its identifier, and we use a double colon to separate the two_). Kondisi ini (_This is useful because now both values `IpAddrKind::V4` and `IpAddrKind::V6` are of the same type: `IpAddrKind`_). Parameter (_We can then, for instance, define a function that takes any `IpAddrKind`_):

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:fn}}
```

Lantas (And we can call this function with either variant):

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-01-defining-enums/src/main.rs:fn_call}}
```

Mendayagunakan (Using enums has even more advantages). Menganalisis (_Thinking more about our IP address type, at the moment we don’t have a way to store the actual IP address data; we only know what kind it is_). Berangkat (_Given that you just learned about structs in Chapter 5, you might be tempted to tackle this problem with structs as shown in Listing 6-1_).

<Listing number="6-1" caption="Mengisi tipe (Storing the data and `IpAddrKind` variant of an IP address using a `struct`)">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-01/src/main.rs:here}}
```

</Listing>

Tipe parameternya (Here, we’ve defined a struct `IpAddr` that has two fields: a `kind` field that is of type `IpAddrKind` (the enum we defined previously) and an `address` field of type `String`). Pangkalan di (We have two instances of this struct). Pertama (_The first is `home`, and it has the value `IpAddrKind::V4` as its `kind` with associated address data of `127.0.0.1`_). Kedua (_The second instance is `loopback`_). Rupa (It has the other variant of `IpAddrKind` as its `kind` value, `V6`, and has address `::1` associated with it). Pemanfaatan (`We’ve used a struct to bundle the kind and address values together, so now the variant is associated with the value`).

Tetapi (However, representing the same concept using just an enum is more concise: Rather than an enum inside a struct, we can put data directly into each enum variant). Tipe (_This new definition of the `IpAddr` enum says that both `V4` and `V6` variants will have associated `String` values_):

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-02-enum-with-data/src/main.rs:here}}
```

Mengekor (We attach data to each variant of the enum directly, so there is no need for an extra struct). Lebih dari itu (_Here, it’s also easier to see another detail of how enums work: The name of each enum variant that we define also becomes a function that constructs an instance of the enum_). Dengan (That is, `IpAddr::V4()` is a function call that takes a `String` argument and returns an instance of the `IpAddr` type). Fungsi (We automatically get this constructor function defined as a result of defining the enum).

Terdapat (`There’s another advantage to using an enum rather than a struct: Each variant can have different types and amounts of associated data`). Versi (`Version four IP addresses will always have four numeric components that will have values between 0 and 255`). Jika (`If we wanted to store V4 addresses as four u8 values but still express V6 addresses as one String value, we wouldn’t be able to with a struct`). Sangat (_Enums handle this case with ease_):

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-03-variants-with-different-data/src/main.rs:here}}
```

Beragam (We’ve shown several different ways to define data structures to store version four and version six IP addresses). Tipe (_However, as it turns out, wanting to store IP addresses and encode which kind they are is so common that the standard library has a definition we can use!_). Melongok (Let’s look at how the standard library defines `IpAddr`). Parameter (_It has the exact enum and variants that we’ve defined and used, but it embeds the address data inside the variants in the form of two different structs, which are defined differently for each variant_):

```rust
struct Ipv4Addr {
    // --snip--
}

struct Ipv6Addr {
    // --snip--
}

enum IpAddr {
    V4(Ipv4Addr),
    V6(Ipv6Addr),
}
```

Bentuk (This code illustrates that you can put any kind of data inside an enum variant: strings, numeric types, or structs, for example). Menyelinapkan (_You can even include another enum!_) Juga (Also, standard library types are often not much more complicated than what you might come up with).

Walau (_Note that even though the standard library contains a definition for `IpAddr`, we can still create and use our own definition without conflict because we haven’t brought the standard library’s definition into our scope_). Bab 7 akan (_We’ll talk more about bringing types into scope in Chapter 7_).

Pantau (Let’s look at another example of an enum in Listing 6-2: This one has a wide variety of types embedded in its variants).

<Listing number="6-2" caption="Sesuatu _(`Message` enum whose variants each store different amounts and types of values)_">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-02/src/main.rs:here}}
```

</Listing>

Parameter (_This enum has four variants with different types_):

- `Quit`: Memang (Has no data associated with it at all)
- `Move`: Paramater (_Has named fields, like a struct does_)
- `Write`: Termasuk (_Includes a single `String`_)
- `ChangeColor`: Ada (_Includes three `i32` values_)

Membuat (Defining an enum with variants such as the ones in Listing 6-2 is similar to defining different kinds of struct definitions, except the enum doesn’t use the `struct` keyword and all the variants are grouped together under the `Message` type). Macam (_The following structs could hold the same data that the preceding enum variants hold_):

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-04-structs-similar-to-message-enum/src/main.rs:here}}
```

Andai (But if we used the different structs, each of which has its own type, we couldn’t as easily define a function to take any of these kinds of messages as we could with the `Message` enum defined in Listing 6-2, which is a single type).

Wujud (_There is one more similarity between enums and structs: Just as we’re able to define methods on structs using `impl`, we’re also able to define methods on enums_). Menilik (Here’s a method named `call` that we could define on our `Message` enum):

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-05-methods-on-enums/src/main.rs:here}}
```

Blok (The body of the method would use `self` to get the value that we called the method on). Pada (_In this example, we’ve created a variable `m` that has the value `Message::Write(String::from("hello"))`, and that is what `self` will be in the body of the `call` method when `m.call()` runs_).

Kini (Let’s look at another enum in the standard library that is very common and useful: `Option`).

<!-- Old headings. Do not remove or links may break. -->

<a id="the-option-enum-and-its-advantages-over-null-values"></a>

### Enum Tipe `Option` (The Option Enum)

Bagian (_This section explores a case study of `Option`, which is another enum defined by the standard library_). Tipe (_The `Option` type encodes the very common scenario in which a value could be something, or it could be nothing_).

Pengandaian (_For example, if you request the first item in a non-empty list, you would get a value_). Lantas (If you request the first item in an empty list, you would get nothing). Rupa (Expressing this concept in terms of the type system means the compiler can check whether you’ve handled all the cases you should be handling; this functionality can prevent bugs that are extremely common in other programming languages).

Perancangan (Programming language design is often thought of in terms of which features you include, but the features you exclude are important too). Fitur (_Rust doesn’t have the null feature that many other languages have_). Posisi (_Null is a value that means there is no value there_). Keadaan (In languages with null, variables can always be in one of two states: null or not-null).

Pemaparan Tony (In his 2009 presentation “Null References: The Billion Dollar Mistake,” Tony Hoare, the inventor of null, had this to say):

> Ini (I call it my billion-dollar mistake. At that time, I was designing the first comprehensive type system for references in an object-oriented language. My goal was to ensure that all use of references should be absolutely safe, with checking performed automatically by the compiler. But I couldn’t resist the temptation to put in a null reference, simply because it was so easy to implement. This has led to innumerable errors, vulnerabilities, and system crashes, which have probably caused a billion dollars of pain and damage in the last forty years).

Perkaranya (`The problem with null values is that if you try to use a null value as a not-null value, you’ll get an error of some kind`). Karena (Because this null or not-null property is pervasive, it’s extremely easy to make this kind of error).

Namun (However, the concept that null is trying to express is still a useful one: A null is a value that is currently invalid or absent for some reason).

Substansi (_The problem isn’t really with the concept but with the particular implementation_). Atas (As such, Rust does not have nulls, but it does have an enum that can encode the concept of a value being present or absent). Meretas (_This enum is `Option<T>`, and it is defined by the standard library as follows_):

```rust
enum Option<T> {
    None,
    Some(T),
}
```

Ragam (_The `Option<T>` enum is so useful that it’s even included in the prelude; you don’t need to bring it into scope explicitly_). Komponen (Its variants are also included in the prelude: You can use `Some` and `None` directly without the `Option::` prefix). Hal (The `Option<T>` enum is still just a regular enum, and `Some(T)` and `None` are still variants of type `Option<T>`).

Sintaks (The `<T>` syntax is a feature of Rust we haven’t talked about yet). Hal (It’s a generic type parameter, and we’ll cover generics in more detail in Chapter 10). Kini (_For now, all you need to know is that `<T>` means that the `Some` variant of the `Option` enum can hold one piece of data of any type, and that each concrete type that gets used in place of `T` makes the overall `Option<T>` type a different type_). Intip (Here are some examples of using `Option` values to hold number types and char types):

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-06-option-examples/src/main.rs:here}}
```

Nilai (_The type of `some_number` is `Option<i32>`_). Kemudian (The type of `some_char` is `Option<char>`, which is a different type). Alat kompilasi (Rust can infer these types because we’ve specified a value inside the `Some` variant). Kepada (`For absent_number, Rust requires us to annotate the overall Option type: The compiler can’t infer the type that the corresponding Some variant will hold by looking only at a None value`). Pada (`Here, we tell Rust that we mean for absent_number to be of type Option<i32>`).

Bila (_When we have a `Some` value, we know that a value is present, and the value is held within the `Some`_). Dan (When we have a `None` value, in some sense it means the same thing as null: We don’t have a valid value). Terus (So, why is having `Option<T>` any better than having null?)

Singkatnya (_In short, because `Option<T>` and `T` (where `T` can be any type) are different types, the compiler won’t let us use an `Option<T>` value as if it were definitely a valid value_). Gambaran (For example, this code won’t compile, because it’s trying to add an `i8` to an `Option<i8>`):

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-07-cant-use-option-directly/src/main.rs:here}}
```

Bila (If we run this code, we get an error message like this one):

```console
{{#include ../listings/ch06-enums-and-pattern-matching/no-listing-07-cant-use-option-directly/output.txt}}
```

Luar (Intense!) Fakta (`In effect, this error message means that Rust doesn’t understand how to add an i8 and an Option<i8>, because they’re different types`). Wujud (`When we have a value of a type like i8 in Rust, the compiler will ensure that we always have a valid value`). Keyakinan (We can proceed confidently without having to check for null before using that value). Saat (Only when we have an `Option<i8>` (or whatever type of value we’re working with) do we have to worry about possibly not having a value, and the compiler will make sure we handle that case before using the value).

Atau (`In other words, you have to convert an Option<T> to a T before you can perform T operations with it`). Umum (_Generally, this helps catch one of the most common issues with null: assuming that something isn’t null when it actually is_).

Lenyap (`Eliminating the risk of incorrectly assuming a not-null value helps you be more confident in your code`). Guna (In order to have a value that can possibly be null, you must explicitly opt in by making the type of that value `Option<T>`). Sejalan (_Then, when you use that value, you are required to explicitly handle the case when the value is null_). Di rentang (`Everywhere that a value has a type that isn’t an Option<T>, you can safely assume that the value isn’t null`). Rancangan (`This was a deliberate design decision for Rust to limit null’s pervasiveness and increase the safety of Rust code`).

Bagaimana (`So how do you get the T value out of a Some variant when you have a value of type Option<T> so that you can use that value?`). Dari (`The Option<T> enum has a large number of methods that are useful in a variety of situations; you can check them out in its documentation`). Fasih (`Becoming familiar with the methods on Option<T> will be extremely useful in your journey with Rust`).

Pada (_In general, in order to use an `Option<T>` value, you want to have code that will handle each variant_). Kemauan (_You want some code that will run only when you have a `Some(T)` value, and this code is allowed to use the inner `T`_). Ada (`You want some other code to run only if you have a None value, and that code doesn’t have a T value available`). Pengkondisian (The `match` expression is a control flow construct that does just this when used with enums: It will run different code depending on which variant of the enum it has, and that code can use the data inside the matching value).

[IpAddr]: ../std/net/enum.IpAddr.html
[option]: ../std/option/enum.Option.html
[docs]: ../std/option/enum.Option.html

{{#quiz quizzes/ch06-01-defining-an-enum.toml}}

