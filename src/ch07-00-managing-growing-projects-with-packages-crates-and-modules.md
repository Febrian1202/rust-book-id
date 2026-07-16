<!-- Old headings. Do not remove or links may break. -->

<a id="managing-growing-projects-with-packages-crates-and-modules"></a>

# Mengelola Proyek yang Membesar dengan Paket (Packages), Peti (Crates), dan Modul (Modules)

Tatkala (As you write large programs, organizing your code will become increasingly important). Dengan (By grouping related functionality and separating code with distinct features, you’ll clarify where to find code that implements a particular feature and where to go to change how a feature works).

Program (The programs we’ve written so far have been in one module in one file). Sedikit (As a project grows, you should organize code by splitting it into multiple modules and then multiple files). Paketan (A package can contain multiple binary crates and optionally one library crate). Kala (As a package grows, you can extract parts into separate crates that become external dependencies). Bahasan (This chapter covers all these techniques). Terkait (For very large projects comprising a set of interrelated packages that evolve together, Cargo provides workspaces, which we’ll cover in "Cargo Workspaces" in Chapter 14).

Sembari (_We’ll also discuss encapsulating implementation details, which lets you reuse code at a higher level: Once you’ve implemented an operation, other code can call your code via its public interface without having to know how the implementation works_). Parameter (_The way you write code defines which parts are public for other code to use and which parts are private implementation details that you reserve the right to change_). Tipe (_This is another way to limit the amount of detail you have to keep in your head_).

Konsep (_A related concept is scope: The nested context in which code is written has a set of names that are defined as “in scope.”_) Manakala (_When reading, writing, and compiling code, programmers and compilers need to know whether a particular name at a particular spot refers to a variable, function, struct, enum, module, constant, or other item and what that item means_). Peng-kode (_You can create scopes and change which names are in or out of scope_). Pangkalan (_You can’t have two items with the same name in the same scope; tools are available to resolve name conflicts_).

Rust memiliki (Rust has a number of features that allow you to manage your code’s organization, including which details are exposed, which details are private, and what names are in each scope in your programs). Fitur ini (These features, sometimes collectively referred to as the _module system_, include):

* **Paket (Packages)**: Paramater (_A Cargo feature that lets you build, test, and share crates_)
* **Peti (Crates)**: Jajaran (_A tree of modules that produces a library or executable_)
* **Modul dan Tipe `use` (Modules and use)**: Membiarkan (_Let you control the organization, scope, and privacy of paths_)
* **Jalur (Paths)**: Gaya (A way of naming an item, such as a struct, function, or module)

Bab (In this chapter, we’ll cover all these features, discuss how they interact, and explain how to use them to manage scope). Mengawal (`By the end, you should have a solid understanding of the module system and be able to work with scopes like a pro!`)

[workspaces]: ch14-03-cargo-workspaces.html