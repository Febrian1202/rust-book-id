## Tipe Slice (The Slice Type)

_Slices_ memungkinkan Anda mereferensikan atau menyasar (reference) suatu urutan bersinambungan dari sekumpulan elemen di dalam
sebuah [koleksi (collection)](ch08-00-common-collections.md)<!-- ignore -->. Sebuah _slice_ merupakan jenis
dari _reference_, karenanya ia tak menyandang kepemilikan (ownership).

Ini ada sebuah teka-teki pemograman pendek: Ciptakanlah sebuah fungsi yang menerima rupa parameter string atas sekumpulan
kata-kata yang dijejer lantas dipisahkan dengan spasi, lantas tipe program tersebut mengekstrak lantas memunculkan kembalian buat kata yang ia dapati pertama kalinya pada parameter rupa string tersebut.
Andaikan komponen tipe (If the function doesn’t find a space in the string) fungsinya gagal menjumpai sela berwujud spasi dalam parameter (string), bisa dipastikan parameter seluruh nilai rentang di stringnya (must be) ya merupakan bentuk cerminan atas dari
satu kata wujud tunggal itu (one word), karenanya keseluruhan rentangan untaian di `string` ya diekstrak menjadi (`should be returned`).

> Catatan: Demi kemudahan dan memfasilitasi pengenalan (slices), untuk sejenak pada parameter (we are assuming ASCII only in)
> ini kita ambil wujud landasan atau pengandaian (assuming) komponen ini bermuatan parameter ASCII semata pada
> bagian ini; adapun bedah wacana yang mengurai tipe wujud per-penanganan Unicode secara komprehensif bakal dieksplor di
> ["Menyimpan Teks Berkode UTF-8 dengan String"][strings]<!-- ignore --> dalam porsi ulasan
> di Bab 8.

Mari kita racik tipe parameter (Let’s work through how we’d write the signature of this function without using) perawakan penanda dari tipe fungsi ini tanpa peng-konsumsian parameter komponen dari
*slices*, lalu meresapi serta mendalami latar problematika rupa permasalahan (to understand the problem that slices will solve):

```rust,ignore
fn first_word(s: &String) -> ?
```

Bentuk (The `first_word` function has a parameter of type `&String`) parameternya fungsi dari penamaan parameter wujud `first_word` didukung oleh per-pemakaian rupa dari tipe wujud dengan perawakan entitas `&String`. Koder sebetulnya (We don’t need)
memang tak berkepentingan merengkuh *ownership*, maka hal wujud dari bentuk parameternya sedemikian sangat bisa (`fine`). (Dalam paramater (idiomatic Rust) koding penulisan (functions do not take ownership), paramater dari (of their arguments unless they need to, and the reasons for that will become clear as we keep going). Tetapi hal (But what should we return? We don’t really have a way to talk about *part* of a string) tentang hal bagian atau elemen pada *part*. Biarpun rupa ini (However, we could return the index of the end of the word, indicated by a space) tak mengapa, coba tilik rupa parameter rentang (Listing 4-7).

<Listing number="4-7" file-name="src/main.rs" caption="Fungsi rupa wujud `first_word` komponen dari yang mengekstrak nilai berbalikan elemen *index* _byte_ lantas meneruskannya di dalam parameter rupa berwujud dari tipe `String`">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:here}}
```

</Listing>

Tatkala (Because we need to go through the `String` element by element and check whether) pengkode tipe wujud wajib bertugas me-rangkai serta melanglang komponen ke tipe rentangan `String` lewat tataan komponen (`element by element and check whether a value is a space`), modifikator pastilah mentransformasi parameter rentangan di wujud paramater (String to an array of bytes using the) tipe ini lalu beralih menggunakan fungsional rupa tipe metode (`as_bytes`).

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:as_bytes}}
```

(Next, we create an iterator over the array of bytes using the `iter` method):

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:iter}}
```

Rentangan pembahasan ini bakal lebih luas menjamah ranah perincian parameternya pada ulasan dari ([Chapter 13][ch13]<!-- ignore -->).
Untuk kini (For now, know that `iter` is a method that returns each element in a collection), tipe dari parameternya lantas (and that `enumerate` wraps the result of `iter` and returns each element as part of a tuple instead). Elemen ter-utama di rupa wujud tipe rentang komponen dari
(enumerate is the index, and the second element is a reference to the element).
(This is a bit more convenient than calculating the index ourselves).

Karena (`Because the enumerate method returns a tuple, we can use patterns to destructure that tuple. We’ll be discussing patterns more in Chapter 6`). Di rentangan tataan (`In the for loop, we specify a pattern that has i for the index in the tuple and &item for the single byte in the tuple`).
Lantaran pangkalan parameternya di wujud (_Because we get a reference to the element from .iter().enumerate(), we use & in the pattern_).

Di relung (`Inside the for loop, we search for the byte that represents the space by using the byte literal syntax. If we find a space, we return the position`). Kalau rupa wujud dari luput (`Otherwise, we return the length of the string by using s.len()`).

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:inside_for}}
```

Kini (We now have a way to find out the index of the end of the first word in the string, but there’s a problem). Peng-kode parameter di rentangan (We’re returning a `usize` on its own, but it’s only a meaningful number in the context of the `&String`). Pada bahasa (`In other words`), (because it’s a separate value from the `String`, there’s no guarantee that it will still be valid in the future). Memperhatikan ke (Consider the program in Listing 4-8 that uses the `first_word` function from Listing 4-7).

<Listing number="4-8" file-name="src/main.rs" caption="Meyimpan (_Storing_) balikan bentuk (result) di rupa tipe parameter pemanggil fungsi metode atau komponen wujud nama (first_word function) lantas memperbaharui nilai tipe rentangannya (String contents)">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-08/src/main.rs:here}}
```

</Listing>

Sistem program ini meluncur jaya plus ter-koding (`compiles without any errors and would also do so if we used word after calling s.clear()`). Sebabnya di wujud komponen di (_Because word isn’t connected to the state of s at all, word still contains the value 5_). Koder parameter luwes (`We could use that value 5 with the variable s to try to extract the first word out, but this would be a bug because the contents of s have changed since we saved 5 in word`).

Berkutat dan berselimut pada bayang kerisauan terkait (Having to worry about the index in `word` getting out of sync with the data in) komponen paramater (s is tedious and error-prone!). Mengeksplor (Managing these indices is even more brittle if we write a `second_word` function). Barisan tipe (Its signature would have to look like this):

```rust,ignore
fn second_word(s: &String) -> (usize, usize) {
```

Kini _(Now we’re tracking a starting and an ending index, and we have even more)_ rupa pada tipe nilai parameter di (values that were calculated from data in a particular state but aren’t tied to that state at all). Terkuak (_We have three unrelated variables floating around that need to be kept in sync_).

Untungnya, (Luckily, Rust has a solution to this problem: string slices).

### String Slices

Satu _string slice_ merupakan (_reference to a contiguous sequence of the elements of a `String`_), di rupa model (and it looks like this):

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-17-slice/src/main.rs:here}}
```

Parameter ke wujud rentangan di _(Rather than a reference to the entire `String`, `hello` is a reference to a)_ cuilan dari tipe komponen nilai (_portion of the `String`, specified in the extra `[0..5]` bit_). Kita (_We create slices_) mendayagunakan rupa dari tipe komponen (using a range within square brackets by specifying)
`[starting_index..ending_index]`, berposisi letak di (where _`starting_index`_ is the first position in the slice and _`ending_index`_ is one more than the last position in the slice). Sedari internal pangkalan, parameter tataan tipe atau _(Internally, the slice data structure stores the starting position)_ beserta dengan rupa besaran kapasitas rentang ukurnya dari (_and the length of the slice, which corresponds to ending_index minus starting_index_). Jadi (So, in the case of `let world = &s[6..11];`), tipe (`world`) itu menduduki (would be a slice that contains a pointer to the byte at index 6 of `s` with a length value of `5`).

Perhatikan parameter (Figure 4-7 shows this in a diagram).

<img alt="Three tables: a table representing the stack data of s, which points
to the byte at index 0 in a table of the string data &quot;hello world&quot; on
the heap. The third table represents the stack data of the slice world, which
has a length value of 5 and points to byte 6 of the heap data table."
src="img/trpl04-07.svg" class="center" style="width: 50%;" />

<span class="caption">Gambar 4-7: Wujud rupa entitas *String slice* melabuhkan ke (referring to part of a `String`)</span>

Bersandar (With Rust’s `..` range syntax, if you want to start at index 0, you can drop the value before the two periods). Di rupa (In other words, these are equal):

```rust
let s = String::from("hello");

let slice = &s[0..2];
let slice = &s[..2];
```

Sama hal, (By the same token, if your slice includes the last byte of the `String`, you can drop the trailing number. That means these are equal):

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[3..len];
let slice = &s[3..];
```

Modifikator (You can also drop both values to take a slice of the entire string). Rentangan (So, these are equal):

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[0..len];
let slice = &s[..];
```

> Peringatan (Note: String slice range indices must occur at valid UTF-8 character boundaries. If you attempt to create a string slice in the middle of a multibyte character, your program will exit with an error).

Bermodal asupan di rentangan ini (With all this information in mind, let’s rewrite `first_word` to return a slice). Wujud (The type that signifies “string slice” is written as `&str`):

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-18-first-word-slice/src/main.rs:here}}
```

</Listing>

Tipe (We get the index for the end of the word the same way we did in Listing 4-7, by looking for the first occurrence of a space. When we find a space, we return a string slice using the start of the string and the index of the space as the starting and ending indices).

Tatkala (Now when we call `first_word`, we get back a single value that is tied to the underlying data). Model parameter nilai bentuk dan rupa (The value is made up of a reference to the starting point of the slice and the number of elements in the slice).

Mengkonsumsi _slice_ ya sanggup serta berhasil meretas paramater ke (Returning a slice would also work for a `second_word` function):

```rust,ignore
fn second_word(s: &String) -> &str {
```

Kini lantas (_We now have a straightforward API that’s much harder to mess up because the compiler will ensure that the references into the `String` remain valid_). Menimbang (Remember the bug in the program in Listing 4-8, when we got the index to the end of the first word but then cleared the string so our index was invalid?). Rancangan (That code was logically incorrect but didn’t show any immediate errors). Kemelut (`The problems would show up later if we kept trying to use the first word index with an emptied string`). Rupa elemen `slices` menghempaskan _bug_ (Slices make this bug impossible and let us know much sooner that we have a problem with our code). Wujud (Using the slice version of `first_word` will throw a compile-time error):

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-19-slice-error/src/main.rs:here}}
```

</Listing>

Lapor ke (Here’s the compiler error):

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-19-slice-error/output.txt}}
```

Sesuai di (_Recall from the borrowing rules that if we have an immutable reference to something, we cannot also take a mutable reference_). Dikarenakan `clear` butuh memutus lantas meretas (_Because `clear` needs to truncate the `String`, it needs to get a mutable reference_). Tipe fungsional (_The `println!` after the call to `clear` uses the reference in `word`, so the immutable reference must still be active at that point_). Alat di (_Rust disallows the mutable reference in `clear` and the immutable reference in `word` from existing at the same time, and compilation fails_). Keberhasilan bukan parameter (_Not only has Rust made our API easier to use, but it has also eliminated an entire class of errors at compile time!_).

<!-- Old headings. Do not remove or links may break. -->

<a id="string-literals-are-slices"></a>

#### Literals Tipe String Memakai Formasi di Wujud Slices (String Literals as Slices)

Pemahaman ini (_Recall that we talked about string literals being stored inside the binary_). Kini lantas (Now that we know about slices, we can properly understand string literals):

```rust
let s = "Hello, world!";
```

Tipe (The type of `s` here is `&str`: It’s a slice pointing to that specific point of the binary). Wujud _(This is also why string literals are immutable; `&str` is an immutable reference)_.

#### Tipe Wujud Dari Parameter *String Slices* (String Slices as Parameters)

Dengan mawas atau di wujud pengetahuan (*Knowing that you can take slices of literals and String values leads us to one more improvement on first_word, and that’s its signature*):

```rust,ignore
fn first_word(s: &String) -> &str {
```

Programer *Rust* mumpuni tentu sigap (_A more experienced Rustacean would write the signature shown in Listing 4-9 instead because it allows us to use the same function on both `&String` values and `&str` values_).

<Listing number="4-9" caption="Memantapkan wujud kualitas (Improving the `first_word` function by using a string slice for the type of the `s` parameter)">

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:here}}
```

</Listing>

Umpamanya (If we have a string slice, we can pass that directly). Manakala parameter (`If we have a String, we can pass a slice of the String or a reference to the String`). Dinamika kelonggaran (`This flexibility takes advantage of deref coercions, a feature we will cover in the`) ini akan kami bedah [Mengoperasionalkan _Deref Coercions_ ke Arah Tipe dari Function Serta _Methods_][deref-coercions]<!-- ignore --> dalam porsi (section of Chapter 15).

Rupa wujud parameter mendefinisikan (Defining a function to take a string slice instead of a reference to a `String` makes our API more general and useful without losing any functionality):

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:usage}}
```

</Listing>

### Ragam Variasi `Slices` yang Lainnya (Other Slices)

Potongan untaian di `String slices`, layaknya yang barangkali dapat diraba di pemahaman _(as you might imagine, are specific to strings)_. Tak tertinggal ya, padanya masih wujud tipe (But there’s a more general slice type too). Intip tipe (_Consider this array_):

```rust
let a = [1, 2, 3, 4, 5];
```

Menirukan rupa dari parameter tipe (_Just as we might want to refer to part of a string, we might want to refer to part of an array_). Di (We’d do so like this):

```rust
let a = [1, 2, 3, 4, 5];

let slice = &a[1..3];

assert_eq!(slice, &[2, 3]);
```

Potongan wujud rentangan di _slice_ ini (`This slice has the type &[i32]`). Operasionalitas (_It works the same way as string slices do, by storing a reference to the first element and a length_). Para programer (`You’ll use this kind of slice for all sorts of other collections`). Kami kelak bakal menjabarkannya (*We’ll discuss these collections in detail when we talk about vectors in Chapter 8*).

## Rangkuman (Summary)

Kesatuan pada pangkalan (_The concepts of ownership, borrowing, and slices ensure memory safety in Rust programs at compile time_). Pemograman rupa (_The Rust language gives you control over your memory usage in the same way as other systems programming languages_). Padahal (_But having the owner of data automatically clean up that data when the owner goes out of scope means you don’t have to write and debug extra code to get this control_).

Paramater rupa (_Ownership affects how lots of other parts of Rust work, so we’ll talk about these concepts further throughout the rest of the book_). Kita teruskan melaju (*Let’s move on to Chapter 5 and look at grouping pieces of data together in a struct*).

[ch13]: ch13-02-iterators.html
[ch6]: ch06-02-match.html#patterns-that-bind-to-values
[strings]: ch08-02-strings.html#storing-utf-8-encoded-text-with-strings
[deref-coercions]: ch15-02-deref.html#using-deref-coercions-in-functions-and-methods