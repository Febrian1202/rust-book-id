## Memisah-misahkan Modul Pada Ragam File Berlainan (Separating Modules into Different Files)

Berdasarkan (_So far, all the examples in this chapter defined multiple modules in one file_). Kala (When modules get large, you might want to move their definitions to a separate file to make the code easier to navigate).

Tilik (_For example, let’s start from the code in Listing 7-17 that had multiple restaurant modules_). Rupa (We’ll extract modules into files instead of having all the modules defined in the crate root file). Di (In this case, the crate root file is `src/lib.rs`, but this procedure also works with binary crates whose crate root file is `src/main.rs`).

Sedari (_First, we’ll extract the `front_of_house` module to its own file_). Pemisahan (Remove the code inside the curly brackets for the `front_of_house` module, leaving only the `mod front_of_house;` declaration, so that `src/lib.rs` contains the code shown in Listing 7-21). Pastikan (`Note that this won’t compile until we create the src/front_of_house.rs file in Listing 7-22`).

<Listing number="7-21" file-name="src/lib.rs" caption="Mendeklarasikan (_Declaring the `front_of_house` module whose body will be in src/front_of_house.rs_)">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-21-and-22/src/lib.rs}}
```

</Listing>

Kemudian (_Next, place the code that was in the curly brackets into a new file named `src/front_of_house.rs`, as shown in Listing 7-22_). Piranti (The compiler knows to look in this file because it came across the module declaration in the crate root with the name `front_of_house`).

<Listing number="7-22" file-name="src/front_of_house.rs" caption="Tataan (Definitions inside the `front_of_house` module in `src/front_of_house.rs`)">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-21-and-22/src/front_of_house.rs}}
```

</Listing>

Awas (_Note that you only need to load a file using a `mod` declaration once in your module tree_). Sistem (`Once the compiler knows the file is part of the project (and knows where in the module tree the code resides because of where you’ve put the mod statement), other files in your project should refer to the loaded file’s code using a path to where it was declared, as covered in the "Paths for Referring to an Item in the Module Tree" section`). Padanan (`In other words, mod is not an “include” operation that you may have seen in other programming languages`).

Kelak (Next, we’ll extract the `hosting` module to its own file). Rentang (The process is a bit different because `hosting` is a child module of `front_of_house`, not of the root module). Koder (We’ll place the file for `hosting` in a new directory that will be named for its ancestors in the module tree, in this case `src/front_of_house`).

Berawal (To start moving `hosting`, we change `src/front_of_house.rs` to contain only the declaration of the `hosting` module):

<Listing file-name="src/front_of_house.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-02-extracting-hosting/src/front_of_house.rs}}
```

</Listing>

Sesudah (Then, we create a `src/front_of_house` directory and a `hosting.rs` file to contain the definitions made in the `hosting` module):

<Listing file-name="src/front_of_house/hosting.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/no-listing-02-extracting-hosting/src/front_of_house/hosting.rs}}
```

</Listing>

Bila (If we instead put `hosting.rs` in the `src` directory, the compiler would expect the `hosting.rs` code to be in a `hosting` module declared in the crate root and not declared as a child of the `front_of_house` module). Tipe (`The compiler’s rules for which files to check for which modules’ code mean the directories and files more closely match the module tree`).

> ### Variasi Lokasi Jalur Berkas (Alternate File Paths)
>
> Penelaahan (_So far we’ve covered the most idiomatic file paths the Rust compiler uses, but Rust also supports an older style of file path_). Sebagai (_For a module named `front_of_house` declared in the crate root, the compiler will look for the module’s code in_):
>
> - `src/front_of_house.rs` (apa yang telah digarap/di bahas / what we covered)
> - `src/front_of_house/mod.rs` (tipe model jadul namun masih aktif digunakan / older style, still supported path)
>
> Buat (_For a module named `hosting` that is a submodule of `front_of_house`, the compiler will look for the module’s code in_):
>
> - `src/front_of_house/hosting.rs` (apa yang telah dibahas/what we covered)
> - `src/front_of_house/hosting/mod.rs` (model lama, masih sanggup mensokong / older style, still supported path)
>
> Rupa (`If you use both styles for the same module, you’ll get a compiler error`). Model (`Using a mix of both styles for different modules in the same project is allowed but might be confusing for people navigating your project`).
>
> Kekurangan (`The main downside to the style that uses files named mod.rs is that your project can end up with many files named mod.rs, which can get confusing when you have them open in your editor at the same time`).

Program (`We’ve moved each module’s code to a separate file, and the module tree remains the same`). Komponen (The function calls in `eat_at_restaurant` will work without any modification, even though the definitions live in different files). Fasilitas (_This technique lets you move modules to new files as they grow in size_).

Pengawasan (_Note that the `pub use crate::front_of_house::hosting` statement in `src/lib.rs` also hasn’t changed, nor does `use` have any impact on what files are compiled as part of the crate_). Paramater (The `mod` keyword declares modules, and Rust looks in a file with the same name as the module for the code that goes into that module).

## Rangkuman (Summary)

Fitur (`Rust lets you split a package into multiple crates and a crate into modules so that you can refer to items defined in one module from another module`). Rupa (_You can do this by specifying absolute or relative paths_). Tipe (`These paths can be brought into scope with a use statement so that you can use a shorter path for multiple uses of the item in that scope`). Batasan (`Module code is private by default, but you can make definitions public by adding the pub keyword`).

Pergeseran (In the next chapter, we’ll look at some collection data structures in the standard library that you can use in your neatly organized code).

[paths]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html

{{#quiz quizzes/ch07-05-files.toml}}

