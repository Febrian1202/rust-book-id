<!-- Old headings. Do not remove or links may break. -->
<a id="developing-the-librarys-functionality-with-test-driven-development"></a>

## Menambahkan Fungsionalitas dengan _Test Driven Development_ (Test-Driven Development)

Kini (`Now that we have the search logic in src/lib.rs separate from the main function, it’s much easier to write tests for the core functionality of our code`). Pemanggilan (`We can call functions directly with various arguments and check return values without having to call our binary from the command line`).

Di (`In this section, we’ll add the searching logic to the minigrep program using the test-driven development (TDD) process with the following steps`):

1. Buat (`Write a test that fails and run it to make sure it fails for the reason you expect`).
2. Tulis (`Write or modify just enough code to make the new test pass`).
3. Rombak (`Refactor the code you just added or changed and make sure the tests continue to pass`).
4. Eksekusi (`Repeat from step 1!`)

Meskipun (`Though it’s just one of many ways to write software, TDD can help drive code design`). Penulisan (`Writing the test before you write the code that makes the test pass helps maintain high test coverage throughout the process`).

Kita (`We’ll test-drive the implementation of the functionality that will actually do the searching for the query string in the file contents and produce a list of lines that match the query`). Koder (`We’ll add this functionality in a function called search`).

### Meretas Uji Kegagalan (Writing a Failing Test)

Di (`In src/lib.rs, we’ll add a tests module with a test function, as we did in Chapter 11`). Fungsi (`The test function specifies the behavior we want the search function to have: It will take a query and the text to search, and it will return only the lines from the text that contain the query`). Tilik (`Listing 12-15 shows this test`).

<Listing number="12-15" file-name="src/lib.rs" caption="Mencipta (`Creating a failing test for the search function for the functionality we wish we had`)">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-15/src/lib.rs:here}}
```

</Listing>

Sistem (`This test searches for the string "duct"`). Eksekutor (`The text we’re searching is three lines, only one of which contains "duct" (note that the backslash after the opening double quote tells Rust not to put a newline character at the beginning of the contents of this string literal)`). Konfirmasi (`We assert that the value returned from the search function contains only the line we expect`).

Andai (`If we run this test, it will currently fail because the unimplemented! macro panics with the message “not implemented”`). Melandasi (`In accordance with TDD principles, we’ll take a small step of adding just enough code to get the test to not panic when calling the function by defining the search function to always return an empty vector, as shown in Listing 12-16`). Selanjutnya (`Then, the test should compile and fail because an empty vector doesn’t match a vector containing the line "safe, fast, productive."`).

<Listing number="12-16" file-name="src/lib.rs" caption="Menspesifikasikan (`Defining just enough of the search function so that calling it won’t panic`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-16/src/lib.rs:here}}
```

</Listing>

Kini (`Now let’s discuss why we need to define an explicit lifetime 'a in the signature of search and use that lifetime with the contents argument and the return value`). Ingat (`Recall in Chapter 10 that the lifetime parameters specify which argument lifetime is connected to the lifetime of the return value`). Kasus (`In this case, we indicate that the returned vector should contain string slices that reference slices of the argument contents (rather than the argument query)`).

Artinya (`In other words, we tell Rust that the data returned by the search function will live as long as the data passed into the search function in the contents argument`). Ini (`This is important!`) Memori (`The data referenced by a slice needs to be valid for the reference to be valid; if the compiler assumes we’re making string slices of query rather than contents, it will do its safety checking incorrectly`).

Jikalau (`If we forget the lifetime annotations and try to compile this function, we’ll get this error`):

```console
{{#include ../listings/ch12-an-io-project/output-only-02-missing-lifetimes/output.txt}}
```

Kompilator (`Rust can’t know which of the two parameters we need for the output, so we need to tell it explicitly`). Tilik (`Note that the help text suggests specifying the same lifetime parameter for all the parameters and the output type, which is incorrect!`) Lantaran (`Because contents is the parameter that contains all of our text and we want to return the parts of that text that match, we know contents is the only parameter that should be connected to the return value using the lifetime syntax`).

Bahasa (`Other programming languages don’t require you to connect arguments to return values in the signature, but this practice will get easier over time`). Membaca (`You might want to compare this example with the examples in the "Validating References with Lifetimes" section in Chapter 10`).

### Mencatut Barisan Koding Agar Mulus Ujian (Writing Code to Pass the Test)

Kini (`Currently, our test is failing because we always return an empty vector`). Demi (`To fix that and implement search, our program needs to follow these steps`):

1. Berputar (`Iterate through each line of the contents`).
2. Memverifikasi (`Check whether the line contains our query string`).
3. Kalau (`If it does, add it to the list of values we’re returning`).
4. Jikalau (`If it doesn’t, do nothing`).
5. Menyedot (`Return the list of results that match`).

Langkah (`Let’s work through each step, starting with iterating through lines`).

#### Repetisi Di Barisan Menumpang Metode `lines` (Iterating Through Lines with the lines Method)

Rust (`Rust has a helpful method to handle line-by-line iteration of strings, conveniently named lines, that works as shown in Listing 12-17`). Awasi (`Note that this won’t compile yet`).

<Listing number="12-17" file-name="src/lib.rs" caption="Berputar (`Iterating through each line in contents`)">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-17/src/lib.rs:here}}
```

</Listing>

Tipe (`The lines method returns an iterator`). Bab (`We’ll talk about iterators in depth in Chapter 13`). Tetapi (`But recall that you saw this way of using an iterator in Listing 3-5, where we used a for loop with an iterator to run some code on each item in a collection`).

#### Eksplorasi Tiap Barisan Per-Query (Searching Each Line for the Query)

Kelak (`Next, we’ll check whether the current line contains our query string`). Untungnya (`Fortunately, strings have a helpful method named contains that does this for us!`) Bubuhkan (`Add a call to the contains method in the search function, as shown in Listing 12-18`). Belum (`Note that this still won’t compile yet`).

<Listing number="12-18" file-name="src/lib.rs" caption="Mengokupasi (`Adding functionality to see whether the line contains the string in query`)">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-18/src/lib.rs:here}}
```

</Listing>

Saat (`At the moment, we’re building up functionality`). Agar (`To get the code to compile, we need to return a value from the body as we indicated we would in the function signature`).

#### Menyimpan Laris Keselarasan (Storing Matching Lines)

Menuntaskan (`To finish this function, we need a way to store the matching lines that we want to return`). Guna (`For that, we can make a mutable vector before the for loop and call the push method to store a line in the vector`). Selepas (`After the for loop, we return the vector, as shown in Listing 12-19`).

<Listing number="12-19" file-name="src/lib.rs" caption="Memposisikan (`Storing the lines that match so that we can return them`)">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-19/src/lib.rs:here}}
```

</Listing>

Terkini (`Now the search function should return only the lines that contain query, and our test should pass`). Eksekusi (`Let’s run the test`):

```console
{{#include ../listings/ch12-an-io-project/listing-12-19/output.txt}}
```

Selamat (`Our test passed, so we know it works!`)

Di (`At this point, we could consider opportunities for refactoring the implementation of the search function while keeping the tests passing to maintain the same functionality`). Struktur (`The code in the search function isn’t too bad, but it doesn’t take advantage of some useful features of iterators`). Kembali (`We’ll return to this example in Chapter 13, where we’ll explore iterators in detail, and look at how to improve it`).

Sekarang (`Now the entire program should work!`) Jajal (`Let’s try it out, first with a word that should return exactly one line from the Emily Dickinson poem: frog`).

```console
{{#include ../listings/ch12-an-io-project/no-listing-02-using-search-in-run/output.txt}}
```

Keren (`Cool!`) Terus (`Now let’s try a word that will match multiple lines, like body`):

```console
{{#include ../listings/ch12-an-io-project/output-only-03-multiple-matches/output.txt}}
```

Pamungkasnya (`And finally, let’s make sure that we don’t get any lines when we search for a word that isn’t anywhere in the poem, such as monomorphization`):

```console
{{#include ../listings/ch12-an-io-project/output-only-04-no-matches/output.txt}}
```

Menawan (`Excellent!`) Rancang (`We’ve built our own mini version of a classic tool and learned a lot about how to structure applications`). Kami (`We’ve also learned a bit about file input and output, lifetimes, testing, and command line parsing`).

Penutup (`To round out this project, we’ll briefly demonstrate how to work with environment variables and how to print to standard error, both of which are useful when you’re writing command line programs`).

[validating-references-with-lifetimes]: ch10-03-lifetime-syntax.html#validating-references-with-lifetimes
[ch11-anatomy]: ch11-01-writing-tests.html#the-anatomy-of-a-test-function
[ch10-lifetimes]: ch10-03-lifetime-syntax.html
[ch3-iter]: ch03-05-control-flow.html#looping-through-a-collection-with-for
[ch13-iterators]: ch13-02-iterators.html