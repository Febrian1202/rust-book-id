## Apendiks A: Kata Kunci (Keywords)

Berikut (`The following lists contain keywords that are reserved for current or future use by the Rust language`). Sebagaimana (`As such, they cannot be used as identifiers (except as raw identifiers, as we discuss in the "Raw Identifiers" section)`). Kata (`Identifiers are names of functions, variables, parameters, struct fields, modules, crates, constants, macros, static values, attributes, types, traits, or lifetimes`).

[raw-identifiers]: #raw-identifiers

### Kata Kunci yang Saat Ini Digunakan (Keywords Currently in Use)

Ini (`The following is a list of keywords currently in use, with their functionality described`).

- **`as`**: Berfungsi (`Perform primitive casting, disambiguate the specific trait containing an item, or rename items in use statements.`)
- **`async`**: Memberikan (`Return a Future instead of blocking the current thread.`)
- **`await`**: Menghentikan (`Suspend execution until the result of a Future is ready.`)
- **`break`**: Menyudahi (`Exit a loop immediately.`)
- **`const`**: Mendeklarasikan (`Define constant items or constant raw pointers.`)
- **`continue`**: Melompat (`Continue to the next loop iteration.`)
- **`crate`**: Dalam (`In a module path, refers to the crate root.`)
- **`dyn`**: Dinamika (`Dynamic dispatch to a trait object.`)
- **`else`**: Cadangan (`Fallback for if and if let control flow constructs.`)
- **`enum`**: Mendefinisikan (`Define an enumeration.`)
- **`extern`**: Mengaitkan (`Link an external function or variable.`)
- **`false`**: Tipe (`Boolean false literal.`)
- **`fn`**: Mencanangkan (`Define a function or the function pointer type.`)
- **`for`**: Berulang (`Loop over items from an iterator, implement a trait, or specify a higher ranked lifetime.`)
- **`if`**: Percabangan (`Branch based on the result of a conditional expression.`)
- **`impl`**: Mengimplementasikan (`Implement inherent or trait functionality.`)
- **`in`**: Komponen (`Part of for loop syntax.`)
- **`let`**: Mengikat (`Bind a variable.`)
- **`loop`**: Berulang (`Loop unconditionally.`)
- **`match`**: Memadankan (`Match a value to patterns.`)
- **`mod`**: Mendeklarasikan (`Define a module.`)
- **`move`**: Menugaskan (`Make a closure take ownership of all its captures.`)
- **`mut`**: Menandakan (`Denote mutability in references, raw pointers, or pattern bindings.`)
- **`pub`**: Menandakan (`Denote public visibility in struct fields, impl blocks, or modules.`)
- **`ref`**: Mengikat (`Bind by reference.`)
- **`return`**: Mengembalikan (`Return from function.`)
- **`Self`**: Alias (`A type alias for the type we are defining or implementing.`)
- **`self`**: Subjek (`Method subject or current module.`)
- **`static`**: Variabel (`Global variable or lifetime lasting the entire program execution.`)
- **`struct`**: Mendeklarasikan (`Define a structure.`)
- **`super`**: Induk (`Parent module of the current module.`)
- **`trait`**: Mendeklarasikan (`Define a trait.`)
- **`true`**: Tipe (`Boolean true literal.`)
- **`type`**: Mendeklarasikan (`Define a type alias or associated type.`)
- **`union`**: Mendeklarasikan (`Define a union; is a keyword only when used in a union declaration.`)
- **`unsafe`**: Menandakan (`Denote unsafe code, functions, traits, or implementations.`)
- **`use`**: Membawa (`Bring symbols into scope.`)
- **`where`**: Menandakan (`Denote clauses that constrain a type.`)
- **`while`**: Berulang (`Loop conditionally based on the result of an expression.`)

[union]: ../reference/items/unions.html

### Kata Kunci yang Direservasi untuk Masa Depan (Keywords Reserved for Future Use)

Kata (`The following keywords do not yet have any functionality but are reserved by Rust for potential future use`):

- `abstract`
- `become`
- `box`
- `do`
- `final`
- `gen`
- `macro`
- `override`
- `priv`
- `try`
- `typeof`
- `unsized`
- `virtual`
- `yield`

### Pengidentifikasi Mentah (Raw Identifiers)

_Raw identifiers_ adalah (`Raw identifiers are the syntax that lets you use keywords where they wouldn’t normally be allowed`). Koder (`You use a raw identifier by prefixing a keyword with r#`).

Misal (`For example, match is a keyword`). Andai (`If you try to compile the following function that uses match as its name`):

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
fn match(needle: &str, haystack: &str) -> bool {
    haystack.contains(needle)
}
```

kelak (`you’ll get this error`):

```text
error: expected identifier, found keyword `match`
 --> src/main.rs:4:4
  |
4 | fn match(needle: &str, haystack: &str) -> bool {
  |    ^^^^^ expected identifier, found keyword
```

Pesan (`The error shows that you can’t use the keyword match as the function identifier`). Guna (`To use match as a function name, you need to use the raw identifier syntax, like this`):

<span class="filename">Filename: src/main.rs</span>

```rust
fn r#match(needle: &str, haystack: &str) -> bool {
    haystack.contains(needle)
}

fn main() {
    assert!(r#match("foo", "foobar"));
}
```

Skrip (`This code will compile without any errors`). Catat (`Note the r# prefix on the function name in its definition as well as where the function is called in main`).

Fitur (`Raw identifiers allow you to use any word you choose as an identifier, even if that word happens to be a reserved keyword`). Kebebasan (`This gives us more freedom to choose identifier names, as well as lets us integrate with programs written in a language where these words aren’t keywords`). Turut (`In addition, raw identifiers allow you to use libraries written in a different Rust edition than your crate uses`). Umpamanya (`For example, try isn’t a keyword in the 2015 edition but is in the 2018, 2021, and 2024 editions`). Bila (`If you depend on a library that is written using the 2015 edition and has a try function, you’ll need to use the raw identifier syntax, r#try in this case, to call that function from your code on later editions`). Tilik (`See Appendix E for more information on editions`).

[appendix-e]: appendix-05-editions.html