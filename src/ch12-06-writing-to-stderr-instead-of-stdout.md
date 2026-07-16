<!-- Old headings. Do not remove or links may break. -->

<a id="writing-error-messages-to-standard-error-instead-of-standard-output"></a>

## Mengubah Jalur (_Redirecting_) Galat-Galat (Errors) Melalui Pintu `Standard Error`

Kini (`At the moment, we’re writing all of our output to the terminal using the println! macro`). Biasanya (`In most terminals, there are two kinds of output: standard output (stdout) for general information and standard error (stderr) for error messages`). Batasan (`This distinction enables users to choose to direct the successful output of a program to a file but still print error messages to the screen`).

Fungsi (`The println! macro is only capable of printing to standard output, so we have to use something else to print to standard error`).

### Mendeteksi Pelarian _Error_ Di Tulis (Checking Where Errors Are Written)

Awalnya (`First, let’s observe how the content printed by minigrep is currently being written to standard output, including any error messages we want to write to standard error instead`). Koder (`We’ll do that by redirecting the standard output stream to a file while intentionally causing an error`). Kami (`We won’t redirect the standard error stream, so any content sent to standard error will continue to display on the screen`).

Layanan (`Command line programs are expected to send error messages to the standard error stream so that we can still see error messages on the screen even if we redirect the standard output stream to a file`). Sayangnya (`Our program is not currently well behaved: We’re about to see that it saves the error message output to a file instead!`)

Demonstrasi (`To demonstrate this behavior, we’ll run the program with > and the file path, output.txt, that we want to redirect the standard output stream to`). Tiada (`We won’t pass any arguments, which should cause an error`):

```console
$ cargo run > output.txt
```

Lambang (`The > syntax tells the shell to write the contents of standard output to output.txt instead of the screen`). Absennya (`We didn’t see the error message we were expecting printed to the screen, so that means it must have ended up in the file`). Isi (`This is what output.txt contains`):

```text
Problem parsing arguments: not enough arguments
```

Yup (`Yup, our error message is being printed to standard output`). Sangat (`It’s much more useful for error messages like this to be printed to standard error so that only data from a successful run ends up in the file`). Kami (`We’ll change that`).

### Mencetak Kesalahan Pakai Laporan Eksekusi Pintu Standard Error (Printing Errors to Standard Error)

Kita (`We’ll use the code in Listing 12-24 to change how error messages are printed`). Berkat (`Because of the refactoring we did earlier in this chapter, all the code that prints error messages is in one function, main`). Pangkalan (`The standard library provides the eprintln! macro that prints to the standard error stream, so let’s change the two places we were calling println! to print errors to use eprintln! instead`).

<Listing number="12-24" file-name="src/main.rs" caption="Mendayagunakan (`Writing error messages to standard error instead of standard output using eprintln!`)">

```rust,ignore
{{#rustdoc_include ../listings/ch12-an-io-project/listing-12-24/src/main.rs:here}}
```

</Listing>

Jalankan (`Let’s now run the program again in the same way, without any arguments and redirecting standard output with >`):

```console
$ cargo run > output.txt
Problem parsing arguments: not enough arguments
```

Sekarang (`Now we see the error onscreen and output.txt contains nothing, which is the behavior we expect of command line programs`).

Coba (`Let’s run the program again with arguments that don’t cause an error but still redirect standard output to a file, like so`):

```console
$ cargo run -- to poem.txt > output.txt
```

Layar (`We won’t see any output to the terminal, and output.txt will contain our results`):

<span class="filename">Filename: output.txt</span>

```text
Are you nobody, too?
How dreary to be somebody!
```

Ini (`This demonstrates that we’re now using standard output for successful output and standard error for error output as appropriate`).

## Rangkuman (Summary)

Bab (`This chapter recapped some of the major concepts you’ve learned so far and covered how to perform common I/O operations in Rust`). Bersama (`By using command line arguments, files, environment variables, and the eprintln! macro for printing errors, you’re now prepared to write command line applications`). Selaras (`Combined with the concepts in previous chapters, your code will be well organized, store data effectively in the appropriate data structures, handle errors nicely, and be well tested`).

Maju (`Next, we’ll explore some Rust features that were influenced by functional languages: closures and iterators`).