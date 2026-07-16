## Penataan Pengujian (Test Organization)

Sebagaimana (`As mentioned at the start of the chapter, testing is a complex discipline, and different people use different terminology and organization`). Komunitas (`The Rust community thinks about tests in terms of two main categories: unit tests and integration tests`). Pengujian (`Unit tests are small and more focused, testing one module in isolation at a time, and can test private interfaces`). Sebaliknya (`Integration tests are entirely external to your library and use your code in the same way any other external code would, using only the public interface and potentially exercising multiple modules per test`).

Manfaat (`Writing both kinds of tests is important to ensure that the pieces of your library are doing what you expect them to, separately and together`).

### Unit Tests

Misi (`The purpose of unit tests is to test each unit of code in isolation from the rest of the code to quickly pinpoint where code is and isn’t working as expected`). Koder (`You’ll put unit tests in the src directory in each file with the code that they’re testing`). Standar (`The convention is to create a module named tests in each file to contain the test functions and to annotate the module with cfg(test)`).

#### Atribut Module `tests` plus Anotasi `#[cfg(test)]`

Pengaplikasian (`The #[cfg(test)] annotation on the tests module tells Rust to compile and run the test code only when you run cargo test, not when you run cargo build`). Manfaat (`This saves compile time when you only want to build the library and saves space in the resultant compiled artifact because the tests are not included`). Koder (`You’ll see that because integration tests go in a different directory, they don’t need the #[cfg(test)] annotation`). Untungnya (`However, because unit tests go in the same files as the code, you’ll use #[cfg(test)] to specify that they shouldn’t be included in the compiled result`).

Ingat (`Recall that when we generated the new adder project in the first section of this chapter, Cargo generated this code for us`):

<span class="filename">Filename: src/lib.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-01/src/lib.rs}}
```

Tilik (`On the automatically generated tests module, the attribute cfg stands for configuration and tells Rust that the following item should only be included given a certain configuration option`). Kasus (`In this case, the configuration option is test, which is provided by Rust for compiling and running tests`). Berkat (`By using the cfg attribute, Cargo compiles our test code only if we actively run the tests with cargo test`). Pangkalan (`This includes any helper functions that might be within this module, in addition to the functions annotated with #[test]`).

<!-- Old headings. Do not remove or links may break. -->

<a id="testing-private-functions"></a>

#### Menguji Privasi dari Sebuah Fungsi (Private Function Tests)

Sering (`There’s debate within the testing community about whether or not private functions should be tested directly, and other languages make it difficult or impossible to test private functions`). Terlepas (`Regardless of which testing ideology you adhere to, Rust’s privacy rules do allow you to test private functions`). Tilik (`Consider the code in Listing 11-12 with the private function internal_adder`).

<Listing number="11-12" file-name="src/lib.rs" caption="Pengoperasian (Testing a private function)">

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-12/src/lib.rs}}
```

</Listing>

Perhatian (`Note that the internal_adder function is not marked as pub`). Sistem (`Tests are just Rust code, and the tests module is just another module`). Sedari (`As we discussed in "Paths for Referring to an Item in the Module Tree", items in child modules can use the items in their ancestor modules`). Pengaplikasian (`In this test, we bring all of the items belonging to the tests module’s parent into scope with use super::*, and then the test can call internal_adder`). Pilihan (`If you don’t think private functions should be tested, there’s nothing in Rust that will compel you to do so`).

### Integration Tests

Pada (`In Rust, integration tests are entirely external to your library`). Eksekusi (`They use your library in the same way any other code would, which means they can only call functions that are part of your library’s public API`). Rupa (`Their purpose is to test whether many parts of your library work together correctly`). Walau (`Units of code that work correctly on their own could have problems when integrated, so test coverage of the integrated code is important as well`). Pertama (`To create integration tests, you first need a tests directory`).

#### Membikin Direktori `tests`

Koder (`We create a tests directory at the top level of our project directory, next to src`). Cargo (`Cargo knows to look for integration test files in this directory`). Kita (`We can then make as many test files as we want, and Cargo will compile each of the files as an individual crate`).

Pembuatan (`Let’s create an integration test`). Pangkalan (`With the code in Listing 11-12 still in the src/lib.rs file, make a tests directory, and create a new file named tests/integration_test.rs`). Bentuk (`Your directory structure should look like this`):

```text
adder
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    └── integration_test.rs
```

Salin (`Enter the code in Listing 11-13 into the tests/integration_test.rs file`).

<Listing number="11-13" file-name="tests/integration_test.rs" caption="Mendeklarasikan (An integration test of a function in the `adder` crate)">

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/listing-11-13/tests/integration_test.rs}}
```

</Listing>

Rupa (`Each file in the tests directory is a separate crate, so we need to bring our library into each test crate’s scope`). Musabab (`For that reason, we add use adder::add_two; at the top of the code, which we didn’t need in the unit tests`).

Lantas (`We don’t need to annotate any code in tests/integration_test.rs with #[cfg(test)]`). Eksekutor (`Cargo treats the tests directory specially and compiles files in this directory only when we run cargo test`). Jalankan (`Run cargo test now`):

```console
{{#include ../listings/ch11-writing-automated-tests/listing-11-13/output.txt}}
```

Rentangan (`The three sections of output include the unit tests, the integration test, and the doc tests`). Apabila (`Note that if any test in a section fails, the following sections will not be run`). Ibarat (`For example, if a unit test fails, there won’t be any output for integration and doc tests, because those tests will only be run if all unit tests are passing`).

Kompilasi (`The first section for the unit tests is the same as we’ve been seeing: one line for each unit test (one named internal that we added in Listing 11-12) and then a summary line for the unit tests`).

Bagian (`The integration tests section starts with the line Running tests/integration_test.rs`). Eksekusi (`Next, there is a line for each test function in that integration test and a summary line for the results of the integration test just before the Doc-tests adder section starts`).

Tiap (`Each integration test file has its own section, so if we add more files in the tests directory, there will be more integration test sections`).

Programer (`We can still run a particular integration test function by specifying the test function’s name as an argument to cargo test`). Cara (`To run all the tests in a particular integration test file, use the --test argument of cargo test followed by the name of the file`):

```console
{{#include ../listings/ch11-writing-automated-tests/output-only-05-single-integration/output.txt}}
```

Panggilan (This command runs only the tests in the `tests/integration_test.rs` file).

#### Fitur Submodul dalam Pengujian Terintegrasi (Submodules in Integration Tests)

Manakala (`As you add more integration tests, you might want to make more files in the tests directory to help organize them; for example, you can group the test functions by the functionality they’re testing`). Mengingat (`As mentioned earlier, each file in the tests directory is compiled as its own separate crate, which is useful for creating separate scopes to more closely imitate the way end users will be using your crate`). Kendati (`However, this means files in the tests directory don’t share the same behavior as files in src do, as you learned in Chapter 7 regarding how to separate code into modules and files`).

Sifat (`The different behavior of tests directory files is most noticeable when you have a set of helper functions to use in multiple integration test files, and you try to follow the steps in the "Separating Modules into Different Files" section of Chapter 7 to extract them into a common module`). Umpama (`For example, if we create tests/common.rs and place a function named setup in it, we can add some code to setup that we want to call from multiple test functions in multiple test files`):

<span class="filename">Filename: tests/common.rs</span>

```rust,noplayground
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-12-shared-test-code-problem/tests/common.rs}}
```

Ketika (`When we run the tests again, we’ll see a new section in the test output for the common.rs file, even though this file doesn’t contain any test functions nor did we call the setup function from anywhere`):

```console
{{#include ../listings/ch11-writing-automated-tests/no-listing-12-shared-test-code-problem/output.txt}}
```

Tilik (`Having common appear in the test results with running 0 tests displayed for it is not what we wanted`). Kita (`We just wanted to share some code with the other integration test files`). Mengatasi (`To avoid having common appear in the test output, instead of creating tests/common.rs, we’ll create tests/common/mod.rs`). Parameter (`The project directory now looks like this`):

```text
├── Cargo.lock
├── Cargo.toml
├── src
│   └── lib.rs
└── tests
    ├── common
    │   └── mod.rs
    └── integration_test.rs
```

Ini (`This is the older naming convention that Rust also understands that we mentioned in "Alternate File Paths" in Chapter 7`). Sistem (`Naming the file this way tells Rust not to treat the common module as an integration test file`). Manakala (`When we move the setup function code into tests/common/mod.rs and delete the tests/common.rs file, the section in the test output will no longer appear`). Parameter (`Files in subdirectories of the tests directory don’t get compiled as separate crates or have sections in the test output`).

Tatkala (`After we’ve created tests/common/mod.rs, we can use it from any of the integration test files as a module`). Misalnya (`Here’s an example of calling the setup function from the it_adds_two test in tests/integration_test.rs`):

<span class="filename">Filename: tests/integration_test.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch11-writing-automated-tests/no-listing-13-fix-shared-test-code-problem/tests/integration_test.rs}}
```

Perhatikan (`Note that the mod common; declaration is the same as the module declaration we demonstrated in Listing 7-21`). Lantas (`Then, in the test function, we can call the common::setup() function`).

#### Eksekusi Integration Tests Demi Crates Bertipe Eksekutor Biner (Integration Tests for Binary Crates)

Andaikata (`If our project is a binary crate that only contains a src/main.rs file and doesn’t have a src/lib.rs file, we can’t create integration tests in the tests directory and bring functions defined in the src/main.rs file into scope with a use statement`). Eksklusif (`Only library crates expose functions that other crates can use; binary crates are meant to be run on their own`).

Musabab (`This is one of the reasons Rust projects that provide a binary have a straightforward src/main.rs file that calls logic that lives in the src/lib.rs file`). Penerapan (`Using that structure, integration tests can test the library crate with use to make the important functionality available`). Apabila (`If the important functionality works, the small amount of code in the src/main.rs file will work as well, and that small amount of code doesn’t need to be tested`).

## Rangkuman (Summary)

Modul (`Rust’s testing features provide a way to specify how code should function to ensure that it continues to work as you expect, even as you make changes`). Isolasi (`Unit tests exercise different parts of a library separately and can test private implementation details`). Pangkalan (`Integration tests check that many parts of the library work together correctly, and they use the library’s public API to test the code in the same way external code will use it`). Walau (`Even though Rust’s type system and ownership rules help prevent some kinds of bugs, tests are still important to reduce logic bugs having to do with how your code is expected to behave`).

Sistem (`Let’s combine the knowledge you learned in this chapter and in previous chapters to work on a project!`)

[paths]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html
[separating-modules-into-files]: ch07-05-separating-modules-into-different-files.html
[alt-paths]: ch07-05-separating-modules-into-different-files.html#alternate-file-paths

{{#quiz quizzes/ch11-03-test-organization.toml}}

