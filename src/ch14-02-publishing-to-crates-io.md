## Mempublikasikan Crate ke Crates.io

Koder (`We’ve used packages from crates.io as dependencies of our project, but you can also share your code with other people by publishing your own packages`). Jajaran (`The crate registry at crates.io distributes the source code of your packages, so it primarily hosts code that is open source`).

Mesin (`Rust and Cargo have features that make your published package easier for people to find and use`). Nanti (`We’ll talk about some of these features next and then explain how to publish a package`).

### Merangkai Komentar Tipe Dokumentasi Bermanfaat (Making Useful Documentation Comments)

Manfaat (`Accurately documenting your packages will help other users know how and when to use them, so it’s worth investing the time to write documentation`). Pangkalan (`In Chapter 3, we discussed how to comment Rust code using two slashes, //`). Sistem (`Rust also has a particular kind of comment for documentation, known conveniently as a documentation comment, that will generate HTML documentation`). Penampil (`The HTML displays the contents of documentation comments for public API items intended for programmers interested in knowing how to use your crate as opposed to how your crate is implemented`).

Koder (`Documentation comments use three slashes, ///, instead of two and support Markdown notation for formatting the text`). Peletakan (`Place documentation comments just before the item they’re documenting`). Tilik (`Listing 14-1 shows documentation comments for an add_one function in a crate named my_crate`).

<Listing number="14-1" file-name="src/lib.rs" caption="Menspesifikasikan (`A documentation comment for a function`)">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-01/src/lib.rs}}
```

</Listing>

Sini (`Here, we give a description of what the add_one function does, start a section with the heading Examples, and then provide code that demonstrates how to use the add_one function`). Koder (`We can generate the HTML documentation from this documentation comment by running cargo doc`). Alat (`This command runs the rustdoc tool distributed with Rust and puts the generated HTML documentation in the target/doc directory`).

Praktisnya (`For convenience, running cargo doc --open will build the HTML for your current crate’s documentation (as well as the documentation for all of your crate’s dependencies) and open the result in a web browser`). Pindah (`Navigate to the add_one function and you’ll see how the text in the documentation comments is rendered, as shown in Figure 14-1`).

<img alt="Rendered HTML documentation for the `add_one` function of `my_crate`" src="img/trpl14-01.png" class="center" />

<span class="caption">Gambar 14-1: Representasi (`The HTML documentation for the add_one function`)</span>

#### Babakan Rutin (`Commonly Used Sections`)

Koder (`We used the # Examples Markdown heading in Listing 14-1 to create a section in the HTML with the title “Examples.”`) Berikut (`Here are some other sections that crate authors commonly use in their documentation`):

- **Panics**: Mengarah (`These are the scenarios in which the function being documented could panic`). Koder (`Callers of the function who don’t want their programs to panic should make sure they don’t call the function in these situations`).
- **Errors**: Jika (`If the function returns a Result, describing the kinds of errors that might occur and what conditions might cause those errors to be returned can be helpful to callers so that they can write code to handle the different kinds of errors in different ways`).
- **Safety**: Andaikata (`If the function is unsafe to call (we discuss unsafety in Chapter 20), there should be a section explaining why the function is unsafe and covering the invariants that the function expects callers to uphold`).

Biarpun (`Most documentation comments don’t need all of these sections, but this is a good checklist to remind you of the aspects of your code users will be interested in knowing about`).

#### Dokumentasi Komentar Sebagai Sarana Uji (Documentation Comments as Tests)

Pembuatan (`Adding example code blocks in your documentation comments can help demonstrate how to use your library and has an additional bonus: Running cargo test will run the code examples in your documentation as tests!`) Memang (`Nothing is better than documentation with examples`). Namun (`But nothing is worse than examples that don’t work because the code has changed since the documentation was written`). Umpamanya (`If we run cargo test with the documentation for the add_one function from Listing 14-1, we will see a section in the test results that looks like this`):

<!-- manual-regeneration
cd listings/ch14-more-about-cargo/listing-14-01/
cargo test
copy just the doc-tests section below
-->

```text
   Doc-tests my_crate

running 1 test
test src/lib.rs - add_one (line 5) ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.27s
```

Kini (`Now, if we change either the function or the example so that the assert_eq! in the example panics, and run cargo test again, we’ll see that the doc tests catch that the example and the code are out of sync with each other!`)

<!-- Old headings. Do not remove or links may break. -->

<a id="commenting-contained-items"></a>

#### Mengomentari Ragam Elemen yang Terkandung di Dalam (Contained Item Comments)

Tipe (`The style of doc comment //! adds documentation to the item that contains the comments rather than to the items following the comments`). Jamaknya (`We typically use these doc comments inside the crate root file (src/lib.rs by convention) or inside a module to document the crate or the module as a whole`).

Misal (`For example, to add documentation that describes the purpose of the my_crate crate that contains the add_one function, we add documentation comments that start with //! to the beginning of the src/lib.rs file, as shown in Listing 14-2`).

<Listing number="14-2" file-name="src/lib.rs" caption="Mendeklarasikan (`The documentation for the my_crate crate as a whole`)">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-02/src/lib.rs:here}}
```

</Listing>

Sadar (`Notice there isn’t any code after the last line that begins with //!`). Lantaran (`Because we started the comments with //! instead of ///, we’re documenting the item that contains this comment rather than an item that follows this comment`). Pada (`In this case, that item is the src/lib.rs file, which is the crate root`). Barisan (`These comments describe the entire crate`).

Saat (`When we run cargo doc --open, these comments will display on the front page of the documentation for my_crate above the list of public items in the crate, as shown in Figure 14-2`).

Rupa (`Documentation comments within items are useful for describing crates and modules especially`). Penggunaan (`Use them to explain the overall purpose of the container to help your users understand the crate’s organization`).

<img alt="Rendered HTML documentation with a comment for the crate as a whole" src="img/trpl14-02.png" class="center" />

<span class="caption">Gambar 14-2: Bentuk (`The rendered documentation for my_crate, including the comment describing the crate as a whole`)</span>

<!-- Old headings. Do not remove or links may break. -->

<a id="exporting-a-convenient-public-api-with-pub-use"></a>

### Meretas Keluar Suatu API Lintas Akses Sederhana (Exporting a Convenient Public API)

Struktur (`The structure of your public API is a major consideration when publishing a crate`). Pengguna (`People who use your crate are less familiar with the structure than you are and might have difficulty finding the pieces they want to use if your crate has a large module hierarchy`).

Di (`In Chapter 7, we covered how to make items public using the pub keyword, and how to bring items into a scope with the use keyword`). Walau (`However, the structure that makes sense to you while you’re developing a crate might not be very convenient for your users`). Khayal (`You might want to organize your structs in a hierarchy containing multiple levels, but then people who want to use a type you’ve defined deep in the hierarchy might have trouble finding out that type exists`). Barangkali (`They might also be annoyed at having to enter use my_crate::some_module::another_module::UsefulType; rather than use my_crate::UsefulType;`).

Menariknya (`The good news is that if the structure isn’t convenient for others to use from another library, you don’t have to rearrange your internal organization: Instead, you can re-export items to make a public structure that’s different from your private structure by using pub use`). Teknik (`Re-exporting takes a public item in one location and makes it public in another location, as if it were defined in the other location instead`).

Umpamanya (`For example, say we made a library named art for modeling artistic concepts`). Pangkalan (`Within this library are two modules: a kinds module containing two enums named PrimaryColor and SecondaryColor and a utils module containing a function named mix, as shown in Listing 14-3`).

<Listing number="14-3" file-name="src/lib.rs" caption="Modul (`An art library with items organized into kinds and utils modules`)">

```rust,noplayground,test_harness
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-03/src/lib.rs:here}}
```

</Listing>

Tilik (`Figure 14-3 shows what the front page of the documentation for this crate generated by cargo doc would look like`).

<img alt="Rendered documentation for the `art` crate that lists the `kinds` and `utils` modules" src="img/trpl14-03.png" class="center" />

<span class="caption">Gambar 14-3: Tampilan (`The front page of the documentation for art that lists the kinds and utils modules`)</span>

Catat (`Note that the PrimaryColor and SecondaryColor types aren’t listed on the front page, nor is the mix function`). Kita (`We have to click kinds and utils to see them`).

Ragam (`Another crate that depends on this library would need use statements that bring the items from art into scope, specifying the module structure that’s currently defined`). Simulasi (`Listing 14-4 shows an example of a crate that uses the PrimaryColor and mix items from the art crate`).

<Listing number="14-4" file-name="src/main.rs" caption="Mendayagunakan (`A crate using the art crate’s items with its internal structure exported`)">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-04/src/main.rs}}
```

</Listing>

Penyusun (`The author of the code in Listing 14-4, which uses the art crate, had to figure out that PrimaryColor is in the kinds module and mix is in the utils module`). Struktur (`The module structure of the art crate is more relevant to developers working on the art crate than to those using it`). Sistem (`The internal structure doesn’t contain any useful information for someone trying to understand how to use the art crate, but rather causes confusion because developers who use it have to figure out where to look, and must specify the module names in the use statements`).

Demi (`To remove the internal organization from the public API, we can modify the art crate code in Listing 14-3 to add pub use statements to re-export the items at the top level, as shown in Listing 14-5`).

<Listing number="14-5" file-name="src/lib.rs" caption="Menyematkan (`Adding pub use statements to re-export items`)">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-05/src/lib.rs:here}}
```

</Listing>

Model (`The API documentation that cargo doc generates for this crate will now list and link re-exports on the front page, as shown in Figure 14-4, making the PrimaryColor and SecondaryColor types and the mix function easier to find`).

<img alt="Rendered documentation for the `art` crate with the re-exports on the front page" src="img/trpl14-04.png" class="center" />

<span class="caption">Gambar 14-4: Antarmuka (`The front page of the documentation for art that lists the re-exports`)</span>

Para (`The art crate users can still see and use the internal structure from Listing 14-3 as demonstrated in Listing 14-4, or they can use the more convenient structure in Listing 14-5, as shown in Listing 14-6`).

<Listing number="14-6" file-name="src/main.rs" caption="Pemrograman (`A program using the re-exported items from the art crate`)">

```rust,ignore
{{#rustdoc_include ../listings/ch14-more-about-cargo/listing-14-06/src/main.rs:here}}
```

</Listing>

Manakala (`In cases where there are many nested modules, re-exporting the types at the top level with pub use can make a significant difference in the experience of people who use the crate`). Alternatif (`Another common use of pub use is to re-export definitions of a dependency in the current crate to make that crate's definitions part of your crate’s public API`).

Meretas (`Creating a useful public API structure is more an art than a science, and you can iterate to find the API that works best for your users`). Tipe (`Choosing pub use gives you flexibility in how you structure your crate internally and decouples that internal structure from what you present to your users`). Intip (`Look at some of the code of crates you’ve installed to see if their internal structure differs from their public API`).

### Mendaftarkan Pengguna Pangkalan Data pada Crates.io (Setting Up a Crates.io Account)

Sebelum (`Before you can publish any crates, you need to create an account on crates.io and get an API token`). Guna (`To do so, visit the home page at crates.io and log in via a GitHub account`). Parameter (`(The GitHub account is currently a requirement, but the site might support other ways of creating an account in the future.)`) Sesudah (`Once you’re logged in, visit your account settings at https://crates.io/me/ and retrieve your API key`). Kemudian (`Then, run the cargo login command and paste your API key when prompted, like this`):

```console
$ cargo login
abcdefghijklmnopqrstuvwxyz012345
```

Eksekutor (`This command will inform Cargo of your API token and store it locally in ~/.cargo/credentials.toml`). Jaga (`Note that this token is a secret: Do not share it with anyone else`). Bila (`If you do share it with anyone for any reason, you should revoke it and generate a new token on crates.io`).

### Penambahan Tipe Metadata Demi Meretas Sebuah Crate (Adding Metadata to a New Crate)

Andaikan (`Let’s say you have a crate you want to publish`). Di (`Before publishing, you’ll need to add some metadata in the [package] section of the crate’s Cargo.toml file`).

Komponen (`Your crate will need a unique name`). Saat (`While you’re working on a crate locally, you can name a crate whatever you’d like`). Namun (`However, crate names on crates.io are allocated on a first-come, first-served basis`). Begitu (`Once a crate name is taken, no one else can publish a crate with that name`). Sebelum (`Before attempting to publish a crate, search for the name you want to use`). Jika (`If the name has been used, you will need to find another name and edit the name field in the Cargo.toml file under the [package] section to use the new name for publishing, like so`):

<span class="filename">Filename: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
```

Kendati (`Even if you’ve chosen a unique name, when you run cargo publish to publish the crate at this point, you’ll get a warning and then an error`):

<!-- manual-regeneration
Create a new package with an unregistered name, making no further modifications
  to the generated package, so it is missing the description and license fields.
cargo publish
copy just the relevant lines below
-->

```console
$ cargo publish
    Updating crates.io index
warning: manifest has no description, license, license-file, documentation, homepage or repository.
See https://doc.rust-lang.org/cargo/reference/manifest.html#package-metadata for more info.
--snip--
error: failed to publish to registry at https://crates.io

Caused by:
  the remote server responded with an error (status 400 Bad Request): missing or empty metadata fields: description, license. Please see https://doc.rust-lang.org/cargo/reference/manifest.html for more information on configuring these fields
```

Lapor (`This results in an error because you’re missing some crucial information: A description and license are required so that people will know what your crate does and under what terms they can use it`). Pangkalan (`In Cargo.toml, add a description that's just a sentence or two, because it will appear with your crate in search results`). Demi (`For the license field, you need to give a license identifier value`). Alat (`The Linux Foundation’s Software Package Data Exchange (SPDX) lists the identifiers you can use for this value`). Misal (`For example, to specify that you’ve licensed your crate using the MIT License, add the MIT identifier`):

<span class="filename">Filename: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
license = "MIT"
```

Andai (`If you want to use a license that doesn’t appear in the SPDX, you need to place the text of that license in a file, include the file in your project, and then use license-file to specify the name of that file instead of using the license key`).

Bahasan (`Guidance on which license is appropriate for your project is beyond the scope of this book`). Komunitas (`Many people in the Rust community license their projects in the same way as Rust by using a dual license of MIT OR Apache-2.0`). Rupa (`This practice demonstrates that you can also specify multiple license identifiers separated by OR to have multiple licenses for your project`).

Bermodalkan (`With a unique name, the version, your description, and a license added, the Cargo.toml file for a project that is ready to publish might look like this`):

<span class="filename">Filename: Cargo.toml</span>

```toml
[package]
name = "guessing_game"
version = "0.1.0"
edition = "2024"
description = "A fun game where you guess what number the computer has chosen."
license = "MIT OR Apache-2.0"

[dependencies]
```

Panduan (`Cargo’s documentation describes other metadata you can specify to ensure that others can discover and use your crate more easily`).

### Melontarkan Publikasi Ke Pangkalan Data Crates.io (Publishing to Crates.io)

Usai (`Now that you’ve created an account, saved your API token, chosen a name for your crate, and specified the required metadata, you’re ready to publish!`) Eksekusi (`Publishing a crate uploads a specific version to crates.io for others to use`).

Awas (`Be careful, because a publish is permanent`). Mustahil (`The version can never be overwritten, and the code cannot be deleted except in certain circumstances`). Salah (`One major goal of Crates.io is to act as a permanent archive of code so that builds of all projects that depend on crates from crates.io will continue to work`). Larangan (`Allowing version deletions would make fulfilling that goal impossible`). Namun (`However, there is no limit to the number of crate versions you can publish`).

Jalankan (`Run the cargo publish command again`). Sempurna (`It should succeed now`):

<!-- manual-regeneration
go to some valid crate, publish a new version
cargo publish
copy just the relevant lines below
-->

```console
$ cargo publish
    Updating crates.io index
   Packaging guessing_game v0.1.0 (file:///projects/guessing_game)
    Packaged 6 files, 1.2KiB (895.0B compressed)
   Verifying guessing_game v0.1.0 (file:///projects/guessing_game)
   Compiling guessing_game v0.1.0
(file:///projects/guessing_game/target/package/guessing_game-0.1.0)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.19s
   Uploading guessing_game v0.1.0 (file:///projects/guessing_game)
    Uploaded guessing_game v0.1.0 to registry `crates-io`
note: waiting for `guessing_game v0.1.0` to be available at registry
`crates-io`.
You may press ctrl-c to skip waiting; the crate should be available shortly.
   Published guessing_game v0.1.0 at registry `crates-io`
```

Sip (`Congratulations! You’ve now shared your code with the Rust community, and anyone can easily add your crate as a dependency of their project`).

### Mempublikasikan Ulang Teruntuk Versi Lebih Fresh (Publishing a New Version of an Existing Crate)

Kala (`When you’ve made changes to your crate and are ready to release a new version, you change the version value specified in your Cargo.toml file and republish`). Pedoman (`Use the Semantic Versioning rules to decide what an appropriate next version number is, based on the kinds of changes you’ve made`). Lantas (`Then, run cargo publish to upload the new version`).

<!-- Old headings. Do not remove or links may break. -->

<a id="removing-versions-from-cratesio-with-cargo-yank"></a>
<a id="deprecating-versions-from-cratesio-with-cargo-yank"></a>

### Pencabutan / Menarik Rupa Tipe Versi Melalui Ekosistem Crates.io (Deprecating Versions from Crates.io)

Meskipun (`Although you can’t remove previous versions of a crate, you can prevent any future projects from adding them as a new dependency`). Sangat (`This is useful when a crate version is broken for one reason or another`). Di (`In such situations, Cargo supports yanking a crate version`).

Opsi (`Yanking a version prevents new projects from depending on that version while allowing all existing projects that depend on it to continue`). Pada (`Essentially, a yank means that all projects with a Cargo.lock will not break, and any future Cargo.lock files generated will not use the yanked version`).

Sistem (`To yank a version of a crate, in the directory of the crate that you’ve previously published, run cargo yank and specify which version you want to yank`). Misal (`For example, if we’ve published a crate named guessing_game version 1.0.1 and we want to yank it, then we’d run the following in the project directory for guessing_game`):

<!-- manual-regeneration:
cargo yank carol-test --version 2.1.0
cargo yank carol-test --version 2.1.0 --undo
-->

```console
$ cargo yank --vers 1.0.1
    Updating crates.io index
        Yank guessing_game@1.0.1
```

Bersama (`By adding --undo to the command, you can also undo a yank and allow projects to start depending on a version again`):

```console
$ cargo yank --vers 1.0.1 --undo
    Updating crates.io index
      Unyank guessing_game@1.0.1
```

Operasional (`A yank does not delete any code`). Malahan (`It cannot, for example, delete accidentally uploaded secrets`). Bila (`If that happens, you must reset those secrets immediately`).

[spdx]: https://spdx.org/licenses/
[semver]: https://semver.org/

{{#quiz quizzes/ch14-02-publishing-to-crates-io-sec1.toml}}

{{#quiz quizzes/ch14-02-publishing-to-crates-io-sec2.toml}}

