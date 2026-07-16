## Membaca Sebuah File (Reading a File)

Kini (`Now we’ll add functionality to read the file specified in the file_path argument`). Langkah (`First, we need a sample file to test it with: We’ll use a file with a small amount of text over multiple lines with some repeated words`). Tilik (`Listing 12-3 has an Emily Dickinson poem that will work well!`) Cipta (`Create a file called poem.txt at the root level of your project, and enter the poem “I’m Nobody! Who are you?”`)

<Listing number="12-3" file-name="poem.txt" caption="Sajak (`A poem by Emily Dickinson makes a good test case`)">

```text
{{#include ../listings/ch12-an-io-project/listing-12-03/poem.txt}}
```

</Listing>

Berbekal (`With the text in place, edit src/main.rs and add code to read the file, as shown in Listing 12-4`).

<Listing number="12-4" file-name="src/main.rs" caption="Membaca (`Reading the contents of the file specified by the second argument`)">

```rust,should_panic,noplayground
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-04/src/main.rs:here}}
```

</Listing>

Langkah (`First, we bring in a relevant part of the standard library with a use statement: We need std::fs to handle files`).

Pada (`In main, the new statement fs::read_to_string takes the file_path, opens that file, and returns a value of type std::io::Result<String> that contains the file’s contents`).

Lantas (`After that, we again add a temporary println! statement that prints the value of contents after the file is read so that we can check that the program is working so far`).

Eksekutor (`Let’s run this code with any string as the first command line argument (because we haven’t implemented the searching part yet) and the poem.txt file as the second argument`):

```console
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-04/output.txt}}
```

Bagus (`Great!`) Tipe (`The code read and then printed the contents of the file`). Meski (`But the code has a few flaws`). Saat (`At the moment, the main function has multiple responsibilities: Generally, functions are clearer and easier to maintain if each function is responsible for only one idea`). Pemicu (`The other problem is that we’re not handling errors as well as we could`). Kendati (`The program is still small, so these flaws aren’t a big problem, but as the program grows, it will be harder to fix them cleanly`). Solusi (`It’s a good practice to begin refactoring early on when developing a program because it’s much easier to refactor smaller amounts of code`). Nanti (`We’ll do that next`).