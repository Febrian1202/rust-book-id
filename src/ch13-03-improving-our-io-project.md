## Mendongkrak Kinerja Proyek I/O (Improving Our I/O Project)

Berbekal (`With this new knowledge about iterators, we can improve the I/O project in Chapter 12 by using iterators to make places in the code clearer and more concise`). Ayo (`Let’s look at how iterators can improve our implementation of the Config::build function and the search function`).

### Mereduksi Kegunaan Fungsional `clone` Serta Memanfaatkan Sebuah Iterator (Removing a clone Using an Iterator)

Pada (`In Listing 12-6, we added code that took a slice of String values and created an instance of the Config struct by indexing into the slice and cloning the values, allowing the Config struct to own those values`). Tilik (`In Listing 13-17, we’ve reproduced the implementation of the Config::build function as it was in Listing 12-23`).

<Listing number="13-17" file-name="src/main.rs" caption="Pemunculan (`Reproduction of the Config::build function from Listing 12-23`)">

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-12-23-reproduced/src/main.rs:ch13}}
```

</Listing>

Waktu (`At the time, we said not to worry about the inefficient clone calls because we would remove them in the future`). Tepatnya (`Well, that time is now!`)

Kita (`We needed clone here because we have a slice with String elements in the parameter args, but the build function doesn’t own args`). Guna (`To return ownership of a Config instance, we had to clone the values from the query and file_path fields of Config so that the Config instance can own its values`).

Bersama (`With our new knowledge about iterators, we can change the build function to take ownership of an iterator as its argument instead of borrowing a slice`). Koder (`We’ll use the iterator functionality instead of the code that checks the length of the slice and indexes into specific locations`). Hal (`This will clarify what the Config::build function is doing because the iterator will access the values`).

Tatkala (`Once Config::build takes ownership of the iterator and stops using indexing operations that borrow, we can move the String values from the iterator into Config rather than calling clone and making a new allocation`).

#### Menyerap Nilai Iterator (Using the Returned Iterator Directly)

Akses (`Open your I/O project’s src/main.rs file, which should look like this`):

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-12-24-reproduced/src/main.rs:ch13}}
```

Kami (`We’ll first change the start of the main function that we had in Listing 12-24 to the code in Listing 13-18, which this time uses an iterator`). Paramater (`This won’t compile until we update Config::build as well`).

<Listing number="13-18" file-name="src/main.rs" caption="Melimpahkan (`Passing the return value of env::args to Config::build`)">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-18/src/main.rs:here}}
```

</Listing>

Panggilan (`The env::args function returns an iterator!`) Alih-alih (`Rather than collecting the iterator values into a vector and then passing a slice to Config::build, now we’re passing ownership of the iterator returned from env::args to Config::build directly`).

Lantas (`Next, we need to update the definition of Config::build`). Modifikasi (`Let’s change the signature of Config::build to look like Listing 13-19`). Perhatian (`This still won’t compile, because we need to update the function body`).

<Listing number="13-19" file-name="src/main.rs" caption="Mendeklarasikan (`Updating the signature of Config::build to expect an iterator`)">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-19/src/main.rs:here}}
```

</Listing>

Tilik (`The standard library documentation for the env::args function shows that the type of the iterator it returns is std::env::Args, and that type implements the Iterator trait and returns String values`).

Koder (`We’ve updated the signature of the Config::build function so that the parameter args has a generic type with the trait bounds impl Iterator<Item = String> instead of &[String]`). Penggunaan (`This usage of the impl Trait syntax we discussed in the "Using Traits as Parameters" section of Chapter 10 means that args can be any type that implements the Iterator trait and returns String items`).

Karena (`Because we’re taking ownership of args and we’ll be mutating args by iterating over it, we can add the mut keyword into the specification of the args parameter to make it mutable`).

<!-- Old headings. Do not remove or links may break. -->

<a id="using-iterator-trait-methods-instead-of-indexing"></a>

#### Mengandalkan _Iterator Trait Methods_ Bukannya Menambahkan Eksekusi Indexing (Using Iterator Trait Methods)

Berikut (`Next, we’ll fix the body of Config::build`). Sebab (`Because args implements the Iterator trait, we know we can call the next method on it!`) Tilik (`Listing 13-20 updates the code from Listing 12-23 to use the next method`).

<Listing number="13-20" file-name="src/main.rs" caption="Mengganti (`Changing the body of Config::build to use iterator methods`)">

```rust,ignore,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-20/src/main.rs:here}}
```

</Listing>

Ingat (`Remember that the first value in the return value of env::args is the name of the program`). Kami (`We want to ignore that and get to the next value, so first we call next and do nothing with the return value`). Kemudian (`Then, we call next to get the value we want to put in the query field of Config`). Andai (`If next returns Some, we use a match to extract the value`). Jikalau (`If it returns None, it means not enough arguments were given, and we return early with an Err value`). Programer (`We do the same thing for the file_path value`).

<!-- Old headings. Do not remove or links may break. -->

<a id="making-code-clearer-with-iterator-adapters"></a>

### Membersihkan Kode Barisan Pangkalan via _Iterator Adapters_ (Clarifying Code with Iterator Adapters)

Kita (`We can also take advantage of iterators in the search function in our I/O project, which is reproduced here in Listing 13-21 as it was in Listing 12-19`).

<Listing number="13-21" file-name="src/lib.rs" caption="Barisan (`The implementation of the search function from Listing 12-19`)">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-19/src/lib.rs:ch13}}
```

</Listing>

Pengguna (`We can write this code in a more concise way using iterator adapter methods`). Penerapan (`Doing so also lets us avoid having a mutable intermediate results vector`). Fungsionalitas (`The functional programming style prefers to minimize the amount of mutable state to make code clearer`). Penghapusan (`Removing the mutable state might enable a future enhancement to make searching happen in parallel because we wouldn’t have to manage concurrent access to the results vector`). Tilik (`Listing 13-22 shows this change`).

<Listing number="13-22" file-name="src/lib.rs" caption="Pengoperasionalan (`Using iterator adapter methods in the implementation of the search function`)">

```rust,ignore
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-22/src/lib.rs:here}}
```

</Listing>

Ingat (`Recall that the purpose of the search function is to return all lines in contents that contain the query`). Layaknya (`Similar to the filter example in Listing 13-16, this code uses the filter adapter to keep only the lines for which line.contains(query) returns true`). Lantas (`We then collect the matching lines into another vector with collect`). Rupa (`Much simpler!`) Cobalah (`Feel free to make the same change to use iterator methods in the search_case_insensitive function as well`).

Buat (`For a further improvement, return an iterator from the search function by removing the call to collect and changing the return type to impl Iterator<Item = &'a str> so that the function becomes an iterator adapter`). Peringatan (`Note that you’ll also need to update the tests!`) Operasikan (`Search through a large file using your minigrep tool before and after making this change to observe the difference in behavior`). Tipe (`Before this change, the program won’t print any results until it has collected all of the results, but after the change, the results will be printed as each matching line is found because the for loop in the run function is able to take advantage of the laziness of the iterator`).

<!-- Old headings. Do not remove or links may break. -->

<a id="choosing-between-loops-or-iterators"></a>

### Melakukan Pertimbangan Memilih Perulangan Iterators Atau Loops (Choosing Between Loops and Iterators)

Pertanyaan (`The next logical question is which style you should choose in your own code and why: the original implementation in Listing 13-21 or the version using iterators in Listing 13-22 (assuming we’re collecting all the results before returning them rather than returning the iterator)`). Sebagian (`Most Rust programmers prefer to use the iterator style`). Wujud (`It’s a bit tougher to get the hang of at first, but once you get a feel for the various iterator adapters and what they do, iterators can be easier to understand`). Alih-alih (`Instead of fiddling with the various bits of looping and building new vectors, the code focuses on the high-level objective of the loop`). Sistem (`This abstracts away some of the commonplace code so that it’s easier to see the concepts that are unique to this code, such as the filtering condition each element in the iterator must pass`).

Kendati (`But are the two implementations truly equivalent?`) Persepsi (`The intuitive assumption might be that the lower-level loop will be faster`). Ayo (`Let’s talk about performance`).

[impl-trait]: ch10-02-traits.html#traits-as-parameters