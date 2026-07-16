## Cara Menulis Pengujian (How to Write Tests)

Tipe (`Tests are Rust functions that verify that the non-test code is functioning in the expected manner`). Bentuk (`The bodies of test functions typically perform these three actions`):

- Setup (`Set up any needed data or state`).
- Eksekusi (`Run the code you want to test`).
- Kepastian (`Assert that the results are what you expect`).

Tilik (`Let’s look at the features Rust provides specifically for writing tests that take these actions, which include the test attribute, a few macros, and the should_panic attribute`).

<!-- Old headings. Do not remove or links may break. -->

<a id="the-anatomy-of-a-test-function"></a>

### Menata Struktur Fungsi Pengujian (Structuring Test Functions)

Hal (At its simplest, a test in Rust is a function that’s annotated with the `test` attribute). Pengenalan (Attributes are metadata about pieces of Rust code; one example is the `derive` attribute we used with structs in Chapter 5). Guna (To change a function into a test function, add `#[test]` on the line before `fn`). Saat (`When you run your tests with the cargo test command, Rust builds a test runner binary that runs the annotated functions and reports on whether each test function passes or fails`).

Tatkala (Whenever we make a new library project with Cargo, a test module with a test function in it is automatically generated for us). Ini (`This module gives you a template for writing your tests so that you don’t have to look up the exact structure and syntax every time you start a new project`). Anda (`You can add as many additional test functions and as many test modules as you want!`)

Bongkar (`We’ll explore some aspects of how tests work by experimenting with the template test before we actually test any code`). Kelak (Then, we’ll write some real-world tests that call some code that we’ve written and assert that its behavior is correct).

Gagas (`Let’s create a new library project called adder that will add two numbers`):

```console
$ cargo new adder --lib
     Created library `adder` project
$ cd adder
```

Tatanan (The contents of the `src/lib.rs` file in your `adder` library should look like Listing 11-1).

<Listing number="11-1" file-name="src/lib.rs" caption="Sistem (The code generated automatically by `cargo new`)">

<!-- manual-regeneration
cd listings/ch11-writing-automated-tests
rm -rf listing-11-01
cargo new listing-11-01 --lib --name adder
cd listing-11-01
echo "$ cargo test" > output.txt
RUSTFLAGS="-A unused_variables -A dead_code" RUST_TEST_THREADS=1 cargo test >> output.txt 2>&1
git diff output.txt # commit any relevant changes; discard irrelevant ones
cd ../../..
-->

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-01/src/lib.rs}}
```

</Listing>

Awalan (The file starts with an example `add` function so that we have something to test).

Sembari (`For now, let’s focus solely on the it_works function`). Tilik (`Note the #[test] annotation: This attribute indicates this is a test function, so the test runner knows to treat this function as a test`). Kami (`We might also have non-test functions in the tests module to help set up common scenarios or perform common operations, so we always need to indicate which functions are tests`).

Contoh (The example function body uses the `assert_eq!` macro to assert that `result`, which contains the result of calling `add` with 2 and 2, equals 4). Ini (This assertion serves as an example of the format for a typical test). Coba (Let’s run it to see that this test passes).

Eksekutor (The `cargo test` command runs all tests in our project, as shown in Listing 11-2).

<Listing number="11-2" caption="Memantulkan (The output from running the automatically generated test)">

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-01/output.txt}}
```

</Listing>

Telah (Cargo compiled and ran the test). Ada (We see the line `running 1 test`). Kemudian (The next line shows the name of the generated test function, called `tests::it_works`, and that the result of running that test is `ok`). Lantas (The overall summary `test result: ok.` means that all the tests passed, and the portion that reads `1 passed; 0 failed` totals the number of tests that passed or failed).

Bisa (`It’s possible to mark a test as ignored so that it doesn’t run in a particular instance; we’ll cover that in the "Ignoring Tests Unless Specifically Requested" section later in this chapter`). Karena (`Because we haven’t done that here, the summary shows 0 ignored`). Modifikator (`We can also pass an argument to the cargo test command to run only tests whose name matches a string; this is called filtering, and we’ll cover it in the "Running a Subset of Tests by Name" section`). Di (`Here, we haven’t filtered the tests being run, so the end of the summary shows 0 filtered out`).

Indikator (`The 0 measured statistic is for benchmark tests that measure performance`). Untuk (`Benchmark tests are, as of this writing, only available in nightly Rust`). Lihat (`See the documentation about benchmark tests to learn more`).

Bagian (The next part of the test output starting at `Doc-tests adder` is for the results of any documentation tests). Meskipun (`We don’t have any documentation tests yet, but Rust can compile any code examples that appear in our API documentation`). Manfaat (`This feature helps keep your docs and your code in sync!`) Kupasan (`We’ll discuss how to write documentation tests in the "Documentation Comments as Tests" section of Chapter 14`). Sejenak (`For now, we’ll ignore the Doc-tests output`).

Modifikasi (`Let’s start to customize the test to our own needs`). Perubahan (`First, change the name of the it_works function to a different name, such as exploration, like so`):

<span class="filename">Filename: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-01-changing-test-name/src/lib.rs}}
```

Eksekusi (`Then, run cargo test again`). Saat (The output now shows `exploration` instead of `it_works`):

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-01-changing-test-name/output.txt}}
```

Selanjutnya (`Now we’ll add another test, but this time we’ll make a test that fails!`) Pemicu (`Tests fail when something in the test function panics`). Tiap (`Each test is run in a new thread, and when the main thread sees that a test thread has died, the test is marked as failed`). Berdasarkan (`In Chapter 9, we talked about how the simplest way to panic is to call the panic! macro`). Sisipan (`Enter the new test as a function named another, so your src/lib.rs file looks like Listing 11-3`).

<Listing number="11-3" file-name="src/lib.rs" caption="Mensisipkan (Adding a second test that will fail because we call the `panic!` macro)">

```rust,panics,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-03/src/lib.rs}}
```

</Listing>

Jalankan (Run the tests again using `cargo test`). Keluaran (The output should look like Listing 11-4, which shows that our `exploration` test passed and `another` failed).

<Listing number="11-4" caption="Rentang (Test results when one test passes and one test fails)">

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-03/output.txt}}
```

</Listing>

<!-- manual-regeneration
rg panicked listings/ch11-writing-automated-tests/listing-11-03/output.txt
check the line number of the panic matches the line number in the following paragraph
 -->

Bukan (Instead of `ok`, the line `test tests::another` shows `FAILED`). Dua (Two new sections appear between the individual results and the summary: The first displays the detailed reason for each test failure). Pada (In this case, we get the details that `tests::another` failed because it panicked with the message `Make this test fail` on line 17 in the `src/lib.rs` file). Lantas (The next section lists just the names of all the failing tests, which is useful when there are lots of tests and lots of detailed failing test output). Kita (We can use the name of a failing test to run just that test to debug it more easily; we’ll talk more about ways to run tests in the "Controlling How Tests Are Run" section).

Adapun (The summary line displays at the end: Overall, our test result is `FAILED`). Kami (We had one test pass and one test fail).

Kini (Now that you’ve seen what the test results look like in different scenarios, let’s look at some macros other than `panic!` that are useful in tests).

<!-- Old headings. Do not remove or links may break. -->

<a id="checking-results-with-the-assert-macro"></a>

### Melakukan Verifikasi Melalui `assert!` (Checking Results with assert!)

Makro (The `assert!` macro, provided by the standard library, is useful when you want to ensure that some condition in a test evaluates to `true`). Memberikan (`We give the assert! macro an argument that evaluates to a Boolean`). Jikalau (`If the value is true, nothing happens and the test passes`). Kebalikan (`If the value is false, the assert! macro calls panic! to cause the test to fail`). Penggunaan (Using the `assert!` macro helps us check that our code is functioning in the way we intend).

Menilik (In Chapter 5, Listing 5-15, we used a `Rectangle` struct and a `can_hold` method, which are repeated here in Listing 11-5). Simpan (Let’s put this code in the `src/lib.rs` file, then write some tests for it using the `assert!` macro).

<Listing number="11-5" file-name="src/lib.rs" caption="Sistem (The `Rectangle` struct and its `can_hold` method from Chapter 5)">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-05/src/lib.rs}}
```

</Listing>

Tipe (The `can_hold` method returns a Boolean, which means it’s a perfect use case for the `assert!` macro). Dalam (In Listing 11-6, we write a test that exercises the `can_hold` method by creating a `Rectangle` instance that has a width of 8 and a height of 7 and asserting that it can hold another `Rectangle` instance that has a width of 5 and a height of 1).

<Listing number="11-6" file-name="src/lib.rs" caption="Tipe (A test for `can_hold` that checks whether a larger rectangle can indeed hold a smaller rectangle)">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-06/src/lib.rs:here}}
```

</Listing>

Awas (Note the `use super::*;` line inside the `tests` module). Paramater (The `tests` module is a regular module that follows the usual visibility rules we covered in Chapter 7 in the "Paths for Referring to an Item in the Module Tree" section). Sehubungan (Because the `tests` module is an inner module, we need to bring the code under test in the outer module into the scope of the inner module). Koder (We use a glob here, so anything we define in the outer module is available to this `tests` module).

Paramater (We’ve named our test `larger_can_hold_smaller`, and we’ve created the two `Rectangle` instances that we need). Selepas (Then, we called the `assert!` macro and passed it the result of calling `larger.can_hold(&smaller)`). Wujud (This expression is supposed to return `true`, so our test should pass). Ayo (Let’s find out!)

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-06/output.txt}}
```

Tepat! (It does pass! Let’s add another test, this time asserting that a smaller rectangle cannot hold a larger rectangle):

<span class="filename">Filename: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-02-adding-another-rectangle-test/src/lib.rs:here}}
```

Mengingat (Because the correct result of the `can_hold` function in this case is `false`, we need to negate that result before we pass it to the `assert!` macro). Implikasi (As a result, our test will pass if `can_hold` returns `false`):

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-02-adding-another-rectangle-test/output.txt}}
```

Sukses (`Two tests that pass!`) Ayo (`Now let’s see what happens to our test results when we introduce a bug in our code`). Kita (We’ll change the implementation of the `can_hold` method by replacing the greater-than sign (`>`) with a less-than sign (`<`) when it compares the widths):

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-03-introducing-a-bug/src/lib.rs:here}}
```

Kini (Running the tests now produces the following):

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-03-introducing-a-bug/output.txt}}
```

Lapor (Our tests caught the bug!) Karena (Because `larger.width` is `8` and `smaller.width` is `5`, the comparison of the widths in `can_hold` now returns `false`: 8 is not less than 5).

<!-- Old headings. Do not remove or links may break. -->

<a id="testing-equality-with-the-assert_eq-and-assert_ne-macros"></a>

### Menimbang Kesetaraan Lewat `assert_eq!` & `assert_ne!` (Testing Equality with assert_eq! and assert_ne!)

Suatu (`A common way to verify functionality is to test for equality between the result of the code under test and the value you expect the code to return`). Koder (You could do this by using the `assert!` macro and passing it an expression using the `==` operator). Walau (However, this is such a common test that the standard library provides a pair of macros—`assert_eq!` and `assert_ne!`—to perform this test more conveniently). Dua (`These macros compare two arguments for equality or inequality, respectively`). Pun (They’ll also print the two values if the assertion fails, which makes it easier to see _why_ the test failed; conversely, the `assert!` macro only indicates that it got a `false` value for the `==` expression, without printing the values that led to the `false` value).

Di (In Listing 11-7, we write a function named `add_two` that adds `2` to its parameter, and then we test this function using the `assert_eq!` macro).

<Listing number="11-7" file-name="src/lib.rs" caption="Mensimulasikan (Testing the function `add_two` using the `assert_eq!` macro)">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-07/src/lib.rs}}
```

</Listing>

Jalankan (Let’s check that it passes!)

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-07/output.txt}}
```

Membuat (We create a variable named `result` that holds the result of calling `add_two(2)`). Lantas (Then, we pass `result` and `4` as the arguments to the `assert_eq!` macro). Rupa (The output line for this test is `test tests::it_adds_two ... ok`, and the `ok` text indicates that our test passed!)

Coba (`Let’s introduce a bug into our code to see what assert_eq! looks like when it fails`). Ubah (`Change the implementation of the add_two function to instead add 3`):

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-04-bug-in-add-two/src/lib.rs:here}}
```

Cek (Run the tests again):

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-04-bug-in-add-two/output.txt}}
```

Test (Our test caught the bug!) Rupa (The `tests::it_adds_two` test failed, and the message tells us that the assertion that failed was `left == right` and what the `left` and `right` values are). Info (`This message helps us start debugging: The left argument, where we had the result of calling add_two(2), was 5, but the right argument was 4`). Koder (`You can imagine that this would be especially helpful when we have a lot of tests going on`).

Perhatikan (`Note that in some languages and test frameworks, the parameters to equality assertion functions are called expected and actual, and the order in which we specify the arguments matters`). Uniknya (`However, in Rust, they’re called left and right, and the order in which we specify the value we expect and the value the code produces doesn’t matter`). Bisa (`We could write the assertion in this test as assert_eq!(4, result), which would result in the same failure message that displays assertion left == right failed`).

Paramater (`The assert_ne! macro will pass if the two values we give it are not equal and will fail if they are equal`). Hal (`This macro is most useful for cases when we’re not sure what a value will be, but we know what the value definitely shouldn’t be`). Misalnya (`For example, if we’re testing a function that is guaranteed to change its input in some way, but the way in which the input is changed depends on the day of the week that we run our tests, the best thing to assert might be that the output of the function is not equal to the input`).

Teknisnya (`Under the surface, the assert_eq! and assert_ne! macros use the operators == and !=, respectively`). Kala (`When the assertions fail, these macros print their arguments using debug formatting, which means the values being compared must implement the PartialEq and Debug traits`). Tipe (`All primitive types and most of the standard library types implement these traits`). Buat (`For structs and enums that you define yourself, you’ll need to implement PartialEq to assert equality of those types`). Dan (`You’ll also need to implement Debug to print the values when the assertion fails`). Sifat (`Because both traits are derivable traits, as mentioned in Listing 5-12 in Chapter 5, this is usually as straightforward as adding the #[derive(PartialEq, Debug)] annotation to your struct or enum definition`). Tilik (`See Appendix C, "Derivable Traits," for more details about these and other derivable traits`).

### Pesan Khusus Kustomisasi Waktu Kegagalan (Adding Custom Failure Messages)

Pengguna (You can also add a custom message to be printed with the failure message as optional arguments to the `assert!`, `assert_eq!`, and `assert_ne!` macros). Segala (Any arguments specified after the required arguments are passed along to the `format!` macro (discussed in "Concatenating with `+` or `format!`" in Chapter 8), so you can pass a format string that contains `{}` placeholders and values to go in those placeholders). Pesan (Custom messages are useful for documenting what an assertion means; when a test fails, you’ll have a better idea of what the problem is with the code).

Umpamanya (`For example, let’s say we have a function that greets people by name and we want to test that the name we pass into the function appears in the output`):

<span class="filename">Filename: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-05-greeter/src/lib.rs}}
```

Proyek (The requirements for this program haven’t been agreed upon yet, and we’re pretty sure the `Hello` text at the beginning of the greeting will change). Kami (We decided we don’t want to have to update the test when the requirements change, so instead of checking for exact equality to the value returned from the `greeting` function, we’ll just assert that the output contains the text of the input parameter).

Kini (Now let’s introduce a bug into this code by changing `greeting` to exclude `name` to see what the default test failure looks like):

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-06-greeter-with-bug/src/lib.rs:here}}
```

Laporan (Running this test produces the following):

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-06-greeter-with-bug/output.txt}}
```

Keluaran (This result just indicates that the assertion failed and which line the assertion is on). Tipe (A more useful failure message would print the value from the `greeting` function). Tambahkan (Let’s add a custom failure message composed of a format string with a placeholder filled in with the actual value we got from the `greeting` function):

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-07-custom-failure-message/src/lib.rs:here}}
```

Sekarang (Now when we run the test, we’ll get a more informative error message):

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-07-custom-failure-message/output.txt}}
```

Hasilnya (We can see the value we actually got in the test output, which would help us debug what happened instead of what we were expecting to happen).

### Mengawasi Panics Menggunakan `should_panic` (Checking for Panics with should_panic)

Selain (In addition to checking return values, it’s important to check that our code handles error conditions as we expect). Misal (`For example, consider the Guess type that we created in Chapter 9, Listing 9-13`). Sistem (`Other code that uses Guess depends on the guarantee that Guess instances will contain only values between 1 and 100`). Programer (`We can write a test that ensures that attempting to create a Guess instance with a value outside that range panics`).

Maka (`We do this by adding the attribute should_panic to our test function`). Evaluasi (`The test passes if the code inside the function panics; the test fails if the code inside the function doesn’t panic`).

Tilik (Listing 11-8 shows a test that checks that the error conditions of `Guess::new` happen when we expect them to).

<Listing number="11-8" file-name="src/lib.rs" caption="Membuktikan (Testing that a condition will cause a `panic!`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-08/src/lib.rs}}
```

</Listing>

Letak (We place the `#[should_panic]` attribute after the `#[test]` attribute and before the test function it applies to). Simak (Let’s look at the result when this test passes):

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-08/output.txt}}
```

Cakep (`Looks good!`) Rupa (`Now let’s introduce a bug in our code by removing the condition that the new function will panic if the value is greater than 100`):

```rust,not_desired_behavior,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-08-guess-with-bug/src/lib.rs:here}}
```

Kala (When we run the test in Listing 11-8, it will fail):

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-08-guess-with-bug/output.txt}}
```

Info (We don’t get a very helpful message in this case, but when we look at the test function, we see that it’s annotated with `#[should_panic]`). Kesimpulan (The failure we got means that the code in the test function did not cause a panic).

Perlu (`Tests that use should_panic can be imprecise`). Sebuah (`A should_panic test would pass even if the test panics for a different reason from the one we were expecting`). Solusi (`To make should_panic tests more precise, we can add an optional expected parameter to the should_panic attribute`). Uji (`The test harness will make sure that the failure message contains the provided text`). Pengandaian (`For example, consider the modified code for Guess in Listing 11-9 where the new function panics with different messages depending on whether the value is too small or too large`).

<Listing number="11-9" file-name="src/lib.rs" caption="Rentangan (Testing for a `panic!` with a panic message containing a specified substring)">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-09/src/lib.rs:here}}
```

</Listing>

Sistem (This test will pass because the value we put in the `should_panic` attribute’s `expected` parameter is a substring of the message that the `Guess::new` function panics with). Koder (We could have specified the entire panic message that we expect, which in this case would be `Guess value must be less than or equal to 100, got 200`). Aturan (What you choose to specify depends on how much of the panic message is unique or dynamic and how precise you want your test to be). Di (In this case, a substring of the panic message is enough to ensure that the code in the test function executes the `else if value > 100` case).

Agar (`To see what happens when a should_panic test with an expected message fails, let’s again introduce a bug into our code by swapping the bodies of the if value < 1 and the else if value > 100 blocks`):

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-09-guess-with-panic-msg-bug/src/lib.rs:here}}
```

Kali ini (This time when we run the `should_panic` test, it will fail):

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-09-guess-with-panic-msg-bug/output.txt}}
```

Meskipun (The failure message indicates that this test did indeed panic as we expected, but the panic message did not include the expected string `less than or equal to 100`). Munculan (The panic message that we _did_ get in this case was `Guess value must be greater than or equal to 1, got 200`). Lantas (Now we can start figuring out where our bug is!)

### Eksekutor Test Memakai `Result<T, E>` (Using Result<T, E> in Tests)

Semua (All of our tests so far panic when they fail). Alat (We can also write tests that use `Result<T, E>`!) Ini (Here’s the test from Listing 11-1, rewritten to use `Result<T, E>` and return an `Err` instead of panicking):

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-10-result-in-tests/src/lib.rs:here}}
```

Fungsi (`The it_works function now has the Result<(), String> return type`). Pada (`In the body of the function, rather than calling the assert_eq! macro, we return Ok(()) when the test passes and an Err with a String inside when the test fails`).

Praktisnya (`Writing tests so that they return a Result<T, E> enables you to use the question mark operator in the body of tests, which can be a convenient way to write tests that should fail if any operation within them returns an Err variant`).

Hati-hati (You can’t use the `#[should_panic]` annotation on tests that use `Result<T, E>`). Cara (To assert that an operation returns an `Err` variant, _don’t_ use the question mark operator on the `Result<T, E>` value). Gantinya (Instead, use `assert!(value.is_err())`).

Telah (`Now that you know several ways to write tests, let’s look at what is happening when we run our tests and explore the different options we can use with cargo test`).

[concatenating]: ch08-02-strings.html#concatenating-with--or-format
[bench]: ../unstable-book/library-features/test.html
[ignoring]: ch11-02-running-tests.html#ignoring-tests-unless-specifically-requested
[subset]: ch11-02-running-tests.html#running-a-subset-of-tests-by-name
[controlling-how-tests-are-run]: ch11-02-running-tests.html#controlling-how-tests-are-run
[derivable-traits]: appendix-03-derivable-traits.html
[doc-comments]: ch14-02-publishing-to-crates-io.html#documentation-comments-as-tests
[paths-for-referring-to-an-item-in-the-module-tree]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html

{{#quiz quizzes/ch11-01-writing-tests.toml}}

