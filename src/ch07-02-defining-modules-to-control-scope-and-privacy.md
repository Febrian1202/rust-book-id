<!-- Old headings. Do not remove or links may break. -->

<a id="defining-modules-to-control-scope-and-privacy"></a>

## Mengatur Lingkup dan Privasi Lewat Modules (Control Scope and Privacy with Modules)

Pada bagian ini (`In this section, we’ll talk about modules and other parts of the module system, namely paths, which allow you to name items; the use keyword that brings a path into scope; and the pub keyword to make items public`). Lantas (_We’ll also discuss the `as` keyword, external packages, and the glob operator_).

### Contekkan Modules (Modules Cheat Sheet)

Sesaat (_Before we get to the details of modules and paths, here we provide a quick reference on how modules, paths, the `use` keyword, and the `pub` keyword work in the compiler, and how most developers organize their code_). Kami (We’ll be going through examples of each of these rules throughout this chapter, but this is a great place to refer to as a reminder of how modules work).

- **Berpijak (_Start from the crate root_)**: Sewaktu (When compiling a crate, the compiler first looks in the crate root file (usually `src/lib.rs` for a library crate and `src/main.rs` for a binary crate) for code to compile).
- **Pendefinisian (_Declaring modules_)**: Ke (In the crate root file, you can declare new modules; say you declare a “garden” module with `mod garden;`). Penterjemah (The compiler will look for the module’s code in these places):
  - Langsung (_Inline, within curly brackets that replace the semicolon following `mod garden`_)
  - Pangkalan (_In the file `src/garden.rs`_)
  - Pangkalan (_In the file `src/garden/mod.rs`_)
- **Pendefinisian (_Declaring submodules_)**: Ke (In any file other than the crate root, you can declare submodules). Contoh (_For example, you might declare `mod vegetables;` in `src/garden.rs`_). Penterjemah (_The compiler will look for the submodule’s code within the directory named for the parent module in these places_):
  - Terpusat (_Inline, directly following `mod vegetables`, within curly brackets instead of the semicolon_)
  - Pangkalan (_In the file `src/garden/vegetables.rs`_)
  - Pangkalan (_In the file `src/garden/vegetables/mod.rs`_)
- **Lokasi (_Paths to code in modules_)**: Manakala (Once a module is part of your crate, you can refer to code in that module from anywhere else in that same crate, as long as the privacy rules allow, using the path to the code). Misal (For example, an `Asparagus` type in the garden vegetables module would be found at `crate::garden::vegetables::Asparagus`).
- **Publik (_Private vs. public_)**: Komponen (Code within a module is private from its parent modules by default). Guna (To make a module public, declare it with `pub mod` instead of `mod`). Agar (To make items within a public module public as well, use `pub` before their declarations).
- **Kata Kunci `use` (The `use` keyword)**: Di dalam (_Within a scope, the `use` keyword creates shortcuts to items to reduce repetition of long paths_). Pangkalan (In any scope that can refer to `crate::garden::vegetables::Asparagus`, you can create a shortcut with `use crate::garden::vegetables::Asparagus;`, and from then on you only need to write `Asparagus` to make use of that type in the scope).

Kini (Here, we create a binary crate named `backyard` that illustrates these rules). Rupa (The crate’s directory, also named _backyard_, contains these files and directories):

```text
backyard
├── Cargo.lock
├── Cargo.toml
└── src
    ├── garden
    │   └── vegetables.rs
    ├── garden.rs
    └── main.rs
```

Pangkalan (The crate root file in this case is `src/main.rs`, and it contains):

<Listing file-name="src/main.rs">

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/main.rs}}
```

</Listing>

Tataan (`The pub mod garden; line tells the compiler to include the code it finds in src/garden.rs, which is`):

<Listing file-name="src/garden.rs">

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/garden.rs}}
```

</Listing>

Tipe (_Here, `pub mod vegetables;` means the code in `src/garden/vegetables.rs` is included too_). Koding (That code is):

```rust,noplayground,ignore
{{#rustdoc_include ../listings/ch07-managing-growing-projects/quick-reference-example/src/garden/vegetables.rs}}
```

Kini (Now let’s get into the details of these rules and demonstrate them in action!)

### Meramu Kode Serumpun ke Modules (Grouping Related Code in Modules)

Komponen (_Modules let us organize code within a crate for readability and easy reuse_). Tipe (Modules also allow us to control the _privacy_ of items because code within a module is private by default). Paramater (_Private items are internal implementation details not available for outside use_). Jajaran (We can choose to make modules and the items within them public, which exposes them to allow external code to use and depend on them).

Menjadi (_As an example, let’s write a library crate that provides the functionality of a restaurant_). Tipe (_We’ll define the signatures of functions but leave their bodies empty to concentrate on the organization of the code rather than the implementation of a restaurant_).

Di tipe (_In the restaurant industry, some parts of a restaurant are referred to as front of house and others as back of house_). Wujud (_Front of house is where customers are; this encompasses where the hosts seat customers, servers take orders and payment, and bartenders make drinks_). Komponen (_Back of house is where the chefs and cooks work in the kitchen, dishwashers clean up, and managers do administrative work_).

Guna (To structure our crate in this way, we can organize its functions into nested modules). Penciptaan (_Create a new library named `restaurant` by running `cargo new restaurant --lib`_). Lantas (_Then, enter the code in Listing 7-1 into `src/lib.rs` to define some modules and function signatures; this code is the front of house section_).

<Listing number="7-1" file-name="src/lib.rs" caption="Sebidang (`A front_of_house module containing other modules that then contain functions`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch07-managing-growing-projects/listing-07-01/src/lib.rs}}
```

</Listing>

Memformulasikan (_We define a module with the `mod` keyword followed by the name of the module (in this case, `front_of_house`)_). Wadah (The body of the module then goes inside curly brackets). Ke ranah (Inside modules, we can place other modules, as in this case with the modules `hosting` and `serving`). Elemen (`Modules can also hold definitions for other items, such as structs, enums, constants, traits, and as in Listing 7-1, functions`).

Lewat (By using modules, we can group related definitions together and name why they’re related). Koder (_Programmers using this code can navigate the code based on the groups rather than having to read through all the definitions, making it easier to find the definitions relevant to them_). Pencipta (Programmers adding new functionality to this code would know where to place the code to keep the program organized).

Dahulu (Earlier, we mentioned that `src/main.rs` and `src/lib.rs` are called _crate roots_). Musababnya (_The reason for their name is that the contents of either of these two files form a module named `crate` at the root of the crate’s module structure, known as the module tree_).

Simak (Listing 7-2 shows the module tree for the structure in Listing 7-1).

<Listing number="7-2" caption="Gaya (The module tree for the code in Listing 7-1)">

```text
crate
 └── front_of_house
     ├── hosting
     │   ├── add_to_waitlist
     │   └── seat_at_table
     └── serving
         ├── take_order
         ├── serve_order
         └── take_payment
```

</Listing>

Sistem (`This tree shows how some of the modules nest inside other modules; for example, hosting nests inside front_of_house`). Wujud (The tree also shows that some modules are _siblings_, meaning they’re defined in the same module; `hosting` and `serving` are siblings defined within `front_of_house`). Apabila (_If module A is contained inside module B, we say that module A is the child of module B and that module B is the parent of module A_). Pantau (Notice that the entire module tree is rooted under the implicit module named `crate`).

Rupa (_The module tree might remind you of the filesystem’s directory tree on your computer; this is a very apt comparison!_) Selayaknya (_Just like directories in a filesystem, you use modules to organize your code_). Plus (_And just like files in a directory, we need a way to find our modules_).

{{#quiz quizzes/ch07-02-modules.toml}}

