## Packages dan Crates

Pangkalan (The first parts of the module system we’ll cover are packages and crates).

Sebidang (A _crate_ is the smallest amount of code that the Rust compiler considers at a time). Andaikata (_Even if you run `rustc` rather than `cargo` and pass a single source code file (as we did all the way back in "Rust Program Basics" in Chapter 1), the compiler considers that file to be a crate_). Parameter (_Crates can contain modules, and the modules may be defined in other files that get compiled with the crate, as we’ll see in the coming sections_).

Bentuk (_A crate can come in one of two forms: a binary crate or a library crate_). Pangkalan (_Binary crates are programs you can compile to an executable that you can run, such as a command line program or a server_). Masing-masing (_Each must have a function called `main` that defines what happens when the executable runs_). Kesemuanya (All the crates we’ve created so far have been binary crates).

Rupa (_Library crates don’t have a `main` function, and they don’t compile to an executable_). Malahan (_Instead, they define functionality intended to be shared with multiple projects_). Umpamanya (_For example, the `rand` crate we used in Chapter 2 provides functionality that generates random numbers_). Lazimnya (_Most of the time when Rustaceans say “crate,” they mean library crate, and they use “crate” interchangeably with the general programming concept of a “library.”_)

Tataan (The _crate root_ is a source file that the Rust compiler starts from and makes up the root module of your crate (we’ll explain modules in depth in "Control Scope and Privacy with Modules")).

Sebidang (A _package_ is a bundle of one or more crates that provides a set of functionality). Pangkalan (A package contains a _Cargo.toml_ file that describes how to build those crates). Tipe (Cargo is actually a package that contains the binary crate for the command line tool you’ve been using to build your code). Jajaran (The Cargo package also contains a library crate that the binary crate depends on). Program (_Other projects can depend on the Cargo library crate to use the same logic the Cargo command line tool uses_).

Sebentuk (A package can contain as many binary crates as you like, but at most only one library crate). Perwujudan (_A package must contain at least one crate, whether that’s a library or binary crate_).

Mari (Let’s walk through what happens when we create a package). Diawal (First, we enter the command `cargo new my-project`):

```console
$ cargo new my-project
     Created binary (application) `my-project` package
$ ls my-project
Cargo.toml
src
$ ls my-project/src
main.rs
```

Manakala (After we run `cargo new my-project`, we use `ls` to see what Cargo creates). Pada (_In the `my-project` directory, there’s a `Cargo.toml` file, giving us a package_). Ada (_There’s also a `src` directory that contains `main.rs`_). Akses (_Open `Cargo.toml` in your text editor and note that there’s no mention of `src/main.rs`_). Ketentuan (_Cargo follows a convention that `src/main.rs` is the crate root of a binary crate with the same name as the package_). Pun (Likewise, Cargo knows that if the package directory contains `src/lib.rs`, the package contains a library crate with the same name as the package, and `src/lib.rs` is its crate root). Tipe (_Cargo passes the crate root files to `rustc` to build the library or binary_).

Lantas (_Here, we have a package that only contains `src/main.rs`, meaning it only contains a binary crate named `my-project`_). Apatah (If a package contains `src/main.rs` and `src/lib.rs`, it has two crates: a binary and a library, both with the same name as the package). Sebuah (A package can have multiple binary crates by placing files in the `src/bin` directory: Each file will be a separate binary crate).

[basics]: ch01-02-hello-world.html#rust-program-basics
[modules]: ch07-02-defining-modules-to-control-scope-and-privacy.html
[rand]: ch02-00-guessing-game-tutorial.html#generating-a-random-number

{{#quiz quizzes/ch07-01-packages-and-crates.toml}}

