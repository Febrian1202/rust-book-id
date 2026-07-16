## Mengelola Perilaku Eksekutor Pengujian (Controlling How Tests Are Run)

Seperti (Just as `cargo run` compiles your code and then runs the resultant binary, `cargo test` compiles your code in test mode and runs the resultant test binary). Fitur (`The default behavior of the binary produced by cargo test is to run all the tests in parallel and capture output generated during test runs, preventing the output from being displayed and making it easier to read the output related to the test results`). Walaupun (You can, however, specify command line options to change this default behavior).

Seringkali (`Some command line options go to cargo test, and some go to the resultant test binary`). Pembagian (`To separate these two types of arguments, you list the arguments that go to cargo test followed by the separator -- and then the ones that go to the test binary`). Bantuan (Running `cargo test --help` displays the options you can use with `cargo test`, and running `cargo test -- --help` displays the options you can use after the separator). Ulasan (These options are also documented in the "Tests" section of _The rustc Book_).

[tests]: https://doc.rust-lang.org/rustc/tests/index.html

### Berjalan Secara Sekuens Atau Beriringan (Running Tests in Parallel or Consecutively)

Kala (When you run multiple tests, by default they run in parallel using threads, meaning they finish running more quickly and you get feedback sooner). Sebab (Because the tests are running at the same time, you must make sure your tests don’t depend on each other or on any shared state, including a shared environment, such as the current working directory or environment variables).

Misal (`For example, say each of your tests runs some code that creates a file on disk named test-output.txt and writes some data to that file`). Sesudah (Then, each test reads the data in that file and asserts that the file contains a particular value, which is different in each test). Berhubung (`Because the tests run at the same time, one test might overwrite the file in the time between when another test is writing and reading the file`). Lantas (`The second test will then fail, not because the code is incorrect but because the tests have interfered with each other while running in parallel`). Solusi (`One solution is to make sure each test writes to a different file; another solution is to run the tests one at a time`).

Jika (`If you don’t want to run the tests in parallel or if you want more fine-grained control over the number of threads used, you can send the --test-threads flag and the number of threads you want to use to the test binary`). Intip (`Take a look at the following example`):

```console
$ cargo test -- --test-threads=1
```

Kami (`We set the number of test threads to 1, telling the program not to use any parallelism`). Hasil (`Running the tests using one thread will take longer than running them in parallel, but the tests won’t interfere with each other if they share state`).

### Pemunculan Output Pada Pengujian (Showing Function Output)

Secara (`By default, if a test passes, Rust’s test library captures anything printed to standard output`). Umpama (`For example, if we call println! in a test and the test passes, we won’t see the println! output in the terminal; we’ll see only the line that indicates the test passed`). Jikalau (`If a test fails, we’ll see whatever was printed to standard output with the rest of the failure message`).

Tilik (As an example, Listing 11-10 has a silly function that prints the value of its parameter and returns 10, as well as a test that passes and a test that fails).

<Listing number="11-10" file-name="src/lib.rs" caption="Mendeteksi (Tests for a function that calls `println!`)">

```rust,panics,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-10/src/lib.rs}}
```

</Listing>

Tatkala (`When we run these tests with cargo test, we’ll see the following output`):

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-10/output.txt}}
```

Periksa (`Note that nowhere in this output do we see I got the value 4, which is printed when the test that passes runs`). Disembunyikan (That output has been captured). Kegagalan (The output from the test that failed, `I got the value 8`, appears in the section of the test summary output, which also shows the cause of the test failure).

Jika (`If we want to see printed values for passing tests as well, we can tell Rust to also show the output of successful tests with --show-output`):

```console
$ cargo test -- --show-output
```

Kala (`When we run the tests in Listing 11-10 again with the --show-output flag, we see the following output`):

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-01-show-output/output.txt}}
```

### Memfilter Berdasarkan Penamaan (Running a Subset of Tests by Name)

Proses (`Running a full test suite can sometimes take a long time`). Andaikata (`If you’re working on code in a particular area, you might want to run only the tests pertaining to that code`). Pengguna (`You can choose which tests to run by passing cargo test the name or names of the test(s) you want to run as an argument`).

Demonstrasi (`To demonstrate how to run a subset of tests, we’ll first create three tests for our add_two function, as shown in Listing 11-11, and choose which ones to run`).

<Listing number="11-11" file-name="src/lib.rs" caption="Rupa (Three tests with three different names)">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-11/src/lib.rs}}
```

</Listing>

Apabila (`If we run the tests without passing any arguments, as we saw earlier, all the tests will run in parallel`):

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-11/output.txt}}
```

#### Rupa Tunggal (Running Single Tests)

Kita (`We can pass the name of any test function to cargo test to run only that test`):

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-02-single-test/output.txt}}
```

Seleksi (`Only the test with the name one_hundred ran; the other two tests didn’t match that name`). Info (`The test output lets us know we had more tests that didn’t run by displaying 2 filtered out at the end`).

Pengecualian (`We can’t specify the names of multiple tests in this way; only the first value given to cargo test will be used`). Lantas (`But there is a way to run multiple tests`).

#### Memfilter Jamak (Filtering to Run Multiple Tests)

Pengguna (`We can specify part of a test name, and any test whose name matches that value will be run`). Mirip (`For example, because two of our tests’ names contain add, we can run those two by running cargo test add`):

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-03-multiple-tests/output.txt}}
```

Panggilan (This command ran all tests with `add` in the name and filtered out the test named `one_hundred`). Perhatikan (Also note that the module in which a test appears becomes part of the test’s name, so we can run all the tests in a module by filtering on the module’s name).

<!-- Old headings. Do not remove or links may break. -->

<a id="ignoring-some-tests-unless-specifically-requested"></a>

### Men-skip Wujud Pengujian Memakai Pengabaian (Ignoring Tests Unless Specifically Requested)

Kadangkala (`Sometimes a few specific tests can be very time-consuming to execute, so you might want to exclude them during most runs of cargo test`). Trik (`Rather than listing as arguments all tests you do want to run, you can instead annotate the time-consuming tests using the ignore attribute to exclude them, as shown here`):

<span class="filename">Filename: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-11-ignore-a-test/src/lib.rs:here}}
```

Penambahan (`After #[test], we add the #[ignore] line to the test we want to exclude`). Pas (`Now when we run our tests, it_works runs, but expensive_test doesn’t`):

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-11-ignore-a-test/output.txt}}
```

Rupa (`The expensive_test function is listed as ignored`). Jikalau (`If we want to run only the ignored tests, we can use cargo test -- --ignored`):

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-04-running-ignored/output.txt}}
```

Fungsionalitas (`By controlling which tests run, you can make sure your cargo test results will be returned quickly`). Jika (`When you’re at a point where it makes sense to check the results of the ignored tests and you have time to wait for the results, you can run cargo test -- --ignored instead`). Terus (`If you want to run all tests whether they’re ignored or not, you can run cargo test -- --include-ignored`).

{{#quiz quizzes/ch11-02-running-tests.toml}}

