## Tipe Slice (The Slice Type)

_Slices_ memungkinkan Anda untuk mereferensikan barisan elemen yang berdekatan di dalam
sebuah [koleksi (collection)](ch08-00-common-collections.md)<!-- ignore -->. Sebuah _slice_ merupakan jenis
dari _reference_ (referensi), karenanya ia tidak memiliki kepemilikan (*ownership*).

Berikut ini adalah sebuah masalah pemrograman kecil: Buatlah sebuah fungsi yang menerima sebuah _string_ kata-kata yang dipisahkan oleh spasi, dan fungsi tersebut harus mengembalikan kata pertama yang ia temukan pada _string_ tersebut. Jika fungsi tersebut tidak menemukan adanya spasi dalam sebuah _string_, itu artinya keseluruhan dari nilai _string_ tersebut adalah sebuah kata tunggal, sehingga nilai keseluruhan _string_ itu harus dikembalikan.

> Catatan: Demi memudahkan pembelajaran mengenai _slices_ di bagian ini, kita akan berasumsi bahwa nilai-nilai yang kita kerjakan hanya berupa karakter ASCII saja. Pembahasan mendalam terkait penanganan karakter Unicode secara komprehensif akan dibahas di bagian ["Menyimpan Teks Berkode UTF-8 dengan String"][strings]<!-- ignore --> pada Bab 8.

Mari kita racik *signature* dari fungsi ini tanpa menggunakan
*slices*, untuk memahami apa sebenarnya masalah yang akan dipecahkan oleh *slices*:

```rust,ignore
fn first_word(s: &String) -> ?
```

Fungsi `first_word` memiliki parameter berupa tipe data `&String`. Karena kita tidak
menginginkan kepemilikan (*ownership*), ini sudah tepat. (Dalam kaidah _idiomatic Rust_, fungsi tidak perlu mengambil kepemilikan
argumennya jika tidak dibutuhkan, dan alasannya akan semakin jelas seiring kita belajar ke depan).
Namun, lantas apa yang harus kita kembalikan? Kita belum memiliki cara yang pas untuk merepresentasikan nilai
*sebagian* (_part_) dari sebuah string. Namun, kita bisa saja mengembalikan indeks bagian ujung (akhir)
dari kata tersebut, yang ditandai oleh letak sebuah spasi. Mari kita coba rancang kode ini di Listing 4-7.

<Listing number="4-7" file-name="src/main.rs" caption="Fungsi `first_word` yang mengembalikan sebuah indeks ukuran *byte* dari variabel `String`">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:here}}
```

</Listing>

Karena kita harus menyusuri elemen `String` tersebut satu per satu dan mengecek
apakah nilainya merupakan sebuah spasi, kita perlu mengonversi `String` kita menjadi _array byte_
dengan menggunakan fungsi `as_bytes`:

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:as_bytes}}
```

Selanjutnya, kita membuat sebuah _iterator_ yang akan menyusuri _array byte_ tersebut dengan menggunakan _method_ (metode) `iter`:

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:iter}}
```

Kita kelak akan membahas _iterators_ lebih mendalam pada [Bab 13][ch13]<!-- ignore -->.
Untuk saat ini, Anda cukup perlu tahu bahwa `iter` adalah _method_ yang menghasilkan kembali (mengembalikan)
setiap elemen dari sebuah koleksi, dan _method_ `enumerate` akan membungkus (membawakan) hasil dari
`iter` dan mengembalikannya sebagai bagian dari sebuah tuple. Elemen pertama tuple dari kembalian `enumerate`
merupakan sebuah _index_ (indeks), dan nilai tuple yang kedua merupakan sebuah referensi ke elemen pada letak indeks tersebut.
Cara ini lumayan lebih praktis ketimbang kita menghitung indeks-nya sendiri-sendiri secara manual.

Mengingat _method_ `enumerate` memberikan kembalian berwujud _tuple_, maka kita leluasa menggunakan _patterns_ untuk men-_destructure_ tipe tuple tersebut. Kita akan membicarakan lebih jauh perihal _patterns_ pada Bab 6.
Lantas di dalam *loop* `for`, kita memberikan *pattern* yang berisi `i` untuk mewakili indeks pada tuple tersebut dan `&item` untuk karakter _byte_ pada tuple-nya. Mengingat bahwa kita memperoleh _reference_ (referensi) elemen dari _method_ `.iter().enumerate()`, kita tambahkan tanda `&` pada _pattern_ tersebut.

Masuk di dalam loop `for`, kita menelusuri _byte_ yang merepresentasikan ruang kosong / spasi dengan memakai sintaks *byte literal* yaitu `b' '`. Jika kita berhasil mendapatinya, kita akan langsung mengembalikan letak letaknya (`i`). Namun apabila perulangan (`for`) tidak bisa mendapati ruang kosong (spasi), kita balikkan nilai panjang (`length`) dari tipe string-nya melalui `s.len()`.

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-07/src/main.rs:inside_for}}
```

Sekarang kita memang memiliki cara mengetahui letak akhir kata pertama dalam suatu *string*, tetapi masih ada sebuah kelemahan di sini. Kita mereturn tipe numerik (`usize`) yang berdiri sendiri; ia hanya bermakna dalam hubungannya (konteks) dengan nilai aslinya, `&String`. Karena letaknya mandiri atau berdiri di luaran (*separate value*) `String`, kita tidak menjamin bilamana hal itu (*number*) di kemudian hari senantiasa relevan lagi atau malah _invalid_. Marilah perhatikan dari ilustrasi kode di Listing 4-8 yang menggunakan *method* `first_word` peninggalan dari Listing 4-7.

<Listing number="4-8" file-name="src/main.rs" caption="Meyimpan (_Storing_) hasil balikan (_result_) pemanggilan metode (first_word function) lantas memperbaharui isi dari *string* (String contents)">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-08/src/main.rs:here}}
```

</Listing>

Tipe pangkalan program (kode) ini bisa *compile* secara wajar dan ia akan senantiasa *compile* manakala kita menaruh *usage* (penggunaan) dari `word` di bawah *method* pemanggilan `s.clear()`. Disebabkan komponen dari `word` tidak dikait-hubungkan dari keberadaan elemen variabel asli (`s`), isi `word` ini bakal stabil dan tiada rubah di letak 5-nya (the value 5). Memakai *index* di dalam `word` yang memuat nilai angka ke (5) demi menemukan cuplikan (extract) rupa kata-pertama (*first word*) memang tidak ditolak, tapi sayangnya (is a bug) hal itu telah usang / invalid dikarenakan elemen-nilai (contents of s) aslinya tidak seperti waktu (since we saved 5 in word).

Berkutat dan berselimut dalam keresahan akan sinkronisasi nilai di `word` terhadap nilai pada tipe `s` (getting out of sync) sangat melelahkan (tedious) serta rentan timbul rupa _error-prone_ (mudah membuat kita kecolongan meracik galat). Pengelolaan (Managing) sistem *index* rupa ini makin bobrok andaikata kita merumuskan tipe metode layaknya (second_word). Penanda (Its signature) tipenya niscaya berpenampilan (would have to look like this):

```rust,ignore
fn second_word(s: &String) -> (usize, usize) {
```

Nah kini kita (*we’re tracking a starting and an ending index*) di tuntut melacak awalan-awal plus ujung, dengan begitu bakal menuntut rupa-rupa muatan *values* yang mengandalkan kondisi data yang acuh tak merujuk di ikatan (*aren’t tied*) ke *string* aslinya. Sungguh kacau (*We have three unrelated variables floating around that need to be kept in sync*).

Untungnya, (Luckily), tipe pangkalan ekosistem Rust menengahi (has a solution) akan ragam keluhan problematika (this problem) ini berbekal (string slices).

### String Slices

Satu _string slice_ merupakan sebuah wujud (*reference*) rujukan tipe ke pada rentangan yang (*contiguous sequence of the elements of a `String`*) tak terpisahkan dalam komponen _string_. Perumpamaan kodingnya semacam (looks like this):

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-17-slice/src/main.rs:here}}
```

Daripada membikin perujukan ke seluruh (*reference to the entire `String`*), fungsi (_slice_) macam di percontoh kode (hello is a reference to a portion of the `String`), memfokuskan porsi rupa-rupa di internal (*specified in the extra `[0..5]` bit*). Penciptaan tipe ini (_We create slices_) mempergunakan _range_ (jangkauan numerik angka urutan) melalui notasi bracket (kurung siku) dengan tata aturan format `[starting_index..ending_index]`, dengan ketentuan di (*where `starting_index` is the first position in the slice*) rupa awal letak (_slice_) bermula, sedangkan peruntukan nilai akhirnya (`ending_index`) merepresentasikan indeks yang ditambahkan (+1) porsinya lewat tipe wujud asalnya (_one more than the last position in the slice_). Di sistem pangkalan bawaannya (*Internally, the slice data structure stores the starting position and the length of the slice, which corresponds to ending_index minus starting_index*), tipe (*slice*) ini menyimpan lokasi awalan plus _length_ atau kedalaman rentangnya. Jadi, dengan format `let world = &s[6..11];`, rupa (`world`) diartikan (would be a slice that contains a pointer to the byte at index 6 of `s` with a length value of `5`).

Perhatikan Gambar 4-7 untuk diagramnya.

<img alt="Three tables: a table representing the stack data of s, which points
to the byte at index 0 in a table of the string data &quot;hello world&quot; on
the heap. The third table represents the stack data of the slice world, which
has a length value of 5 and points to byte 6 of the heap data table."
src="img/trpl04-07.svg" class="center" style="width: 50%;" />

<span class="caption">Gambar 4-7: *String slice* menunjuk/me-_refer_ pada (referring to part of a `String`)</span>

Bersandar (With Rust’s `..` range syntax) pada notasi (range syntax) atau simbol penambahan angka ini (`..`), andaikata di awal mula pemanggil rupa ingin start dari indeks awalan nol (`0`), koder berhak leluasa mengabaikan nilai awal tadi (drop the value before the two periods). Dengan arti yang ringkas (In other words, these are equal):

```rust
let s = String::from("hello");

let slice = &s[0..2];
let slice = &s[..2];
```

Sama hal, bilamana _slice_ yang ditarik menyentuh (includes the last byte of the `String`) hingga rupa jangkauan dari sisa urutan yang belakang (you can drop the trailing number. That means these are equal):

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[3..len];
let slice = &s[3..];
```

Modifikator koder bahkan dipersilakan mengabaikan keduanya secara bersamaan bilamana hendak menyingkap ke keseluruhan (take a slice of the entire string). Rentangan (So, these are equal):

```rust
let s = String::from("hello");

let len = s.len();

let slice = &s[0..len];
let slice = &s[..];
```

> Catatan: Indeks *range* (jangkauan) pada *string slice* harus berada pada batas karakter UTF-8 yang valid. Jika Anda mencoba membuat sebuah *string slice* di tengah-tengah karakter *multibyte*, program Anda akan keluar (*exit*) dan menghasilkan *error*.

Dengan berbekal semua informasi ini, mari kita tulis ulang `first_word` agar mengembalikan sebuah *slice*. Tipe data yang menandakan “string slice” ditulis dengan `&str`:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-18-first-word-slice/src/main.rs:here}}
```

</Listing>

Kita mendapatkan indeks akhir dari kata tersebut dengan cara yang sama seperti yang kita lakukan pada Listing 4-7, yakni dengan mencari kemunculan pertama dari sebuah spasi. Saat kita menemukan spasi, kita mengembalikan sebuah *string slice* yang menggunakan titik awal dari *string* dan indeks dari letak spasi tersebut sebagai indeks awal dan akhirnya.

Sekarang ketika kita memanggil `first_word`, kita mendapatkan kembali sebuah nilai tunggal yang terikat (*tied*) ke data yang mendasarinya. Nilai tersebut terdiri dari sebuah referensi ke titik awal *slice* dan jumlah elemen yang ada di dalam *slice* tersebut.

Mengembalikan *slice* juga bisa berfungsi dengan baik untuk fungsi `second_word`:

```rust,ignore
fn second_word(s: &String) -> &str {
```

Kini kita memiliki sebuah API yang lugas (*straightforward*) yang jauh lebih sulit untuk dikacaukan karena *compiler* (kompiler) akan memastikan bahwa referensi ke dalam `String` tersebut tetap sah (*valid*). Masih ingatkah Anda dengan *bug* pada program di Listing 4-8, ketika kita telah mendapatkan indeks ke letak akhir dari kata pertama lalu kita membersihkan (*cleared*) string-nya sehingga indeks kita menjadi tidak sah (*invalid*)? Kode tersebut cacat secara logika tetapi tidak memunculkan pesan error apapun secara langsung. Masalahnya baru akan muncul kelak jika kita terus mencoba menggunakan letak indeks kata pertama itu pada *string* yang sudah dikosongkan. Penggunaan *slices* membuat *bug* semacam ini mustahil terjadi dan memungkinkan kita mengetahui masalah pada kode kita dengan jauh lebih awal. Menggunakan versi *slice* dari fungsi `first_word` akan melempar pesan *compile-time error*:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-19-slice-error/src/main.rs:here}}
```

</Listing>

Berikut ini pesan error kompilasinya:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-19-slice-error/output.txt}}
```

Ingat kembali aturan peminjaman (*borrowing rules*) bahwa jika kita telah memiliki sebuah referensi *immutable* (tidak dapat diubah) ke sesuatu, maka kita tidak dapat membuat referensi *mutable* ke padanya di saat yang bersamaan. Karena fungsi `clear` perlu memotong (*truncate*) ukuran `String` tersebut, ia harus mendapatkan sebuah referensi *mutable*. Pemanggilan makro `println!` yang dieksekusi setelah pemanggilan `clear` menggunakan nilai referensi di `word`, yang artinya referensi *immutable* ini masih harus berstatus aktif pada titik tersebut. Rust tidak mengizinkan referensi *mutable* pada `clear` dan referensi *immutable* pada `word` untuk hidup secara bersamaan, sehingga proses kompilasi gagal. Rust tidak hanya membuat API kita menjadi lebih mudah untuk digunakan, tetapi ia juga membasmi segala macam jenis *error* saat masih di fase kompilasi (*compile time*)!

<!-- Old headings. Do not remove or links may break. -->

<a id="string-literals-are-slices"></a>

#### Literals Tipe String Memakai Formasi di Wujud Slices (String Literals as Slices)

Ingatlah kembali ketika kita sempat menyinggung bahwa nilai dari *string literals* disimpan di dalam *binary* program. Nah kini setelah kita paham tentang _slices_, kita bisa mendalami apa itu *string literals* dengan baik:

```rust
let s = "Hello, world!";
```

Tipe variabel `s` di sini adalah `&str`: Ia adalah sebuah *slice* yang menunjuk secara langsung ke suatu titik penempatan di *binary*. Inilah juga alasan mengapa *string literals* bersifat _immutable_ (tidak bisa diubah nilainya); karena `&str` sejatinya adalah sebuah referensi *immutable*.

#### Tipe Wujud Dari Parameter *String Slices* (String Slices as Parameters)

Dengan mengetahui fakta bahwa Anda dapat mengambil *slices* dari nilai yang bertipe *literals* maupun *String*, maka hal ini akan mengantarkan kita pada sebuah kemajuan baru pada `first_word`, dan itu berkaitan dengan bentuk *signature* (penanda fungsinya):

```rust,ignore
fn first_word(s: &String) -> &str {
```

Programmer *Rust* yang lebih berpengalaman biasanya akan memilih *signature* (penanda fungsi) yang ditunjukkan pada Listing 4-9 sebagai gantinya, karena ini memungkinkan kita untuk menggunakan fungsi yang sama pada nilai `&String` dan nilai `&str`.

<Listing number="4-9" caption="Memperbaiki fungsi `first_word` dengan memakai *string slice* sebagai tipe untuk parameter `s`">

```rust,ignore
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:here}}
```

</Listing>

Jika kita memiliki nilai berupa *string slice*, kita dapat mengopernya (*pass*) secara langsung. Jika kita memiliki *String*, kita dapat mengoper *slice* dari String tersebut atau memberikan referensi ke String-nya. Keluwesan (flexibility) ini memanfaatkan sebuah fitur bernama *deref coercions* yang akan dibahas pada bagian [Menggunakan Coercion Dereferensi dengan Fungsi dan Metode][deref-coercions]<!-- ignore --> di Bab 15.

Mendefinisikan sebuah fungsi yang menerima parameter *string slice* alih-alih mengambil referensi ke *String* menjadikan API buatan kita menjadi lebih umum (*general*) dan berfaedah, tentu tanpa menghilangkan satupun fungsionalitas aslinya:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-09/src/main.rs:usage}}
```

</Listing>

### Ragam Variasi `Slices` yang Lainnya (Other Slices)

*String slices*, seperti yang mungkin bisa Anda tebak, hanya diperuntukkan secara spesifik untuk *strings*. Akan tetapi ada tipe perwujudan *slice* lain yang sifatnya lebih umum. Perhatikanlah *array* berikut:

```rust
let a = [1, 2, 3, 4, 5];
```

Sama lazimnya ketika kita hendak merujuk sebagian nilai *string*, kita mungkin juga hendak merujuk ke sebagian nilai *array*. Kita akan melakukannya seperti ini:

```rust
let a = [1, 2, 3, 4, 5];

let slice = &a[1..3];

assert_eq!(slice, &[2, 3]);
```

Nilai _slice_ ini memiliki tipe `&[i32]`. *Slice* jenis ini beroperasi secara identik dengan *string slices*, yakni dengan menyimpan *reference* (referensi) kepada elemen pertama sekaligus menyimpan nilai panjang (_length_) bentangannya. Anda bakal memakai jenis *slice* semacam ini di segala jenis koleksi (*collections*) lainnya. Kita kelak bakal membedah ragam *collections* (koleksi) tersebut secara mendalam tatkala kita membahas komponen *vectors* di Bab 8.

## Rangkuman (Summary)

Konsep dasar memori-keselamatan (*ownership*, peminjaman, dan *slices*) menjamin kemanan memori program Rust Anda dikala waktu *compile time*. Bahasa pemrograman Rust menyediakan kendali penguasaan memori layaknya sistem bahasa perakitan (bahasa pemrograman sistem) lainnya, akan tetapi dikarenakan yang empunya (*owner*) datalah yang bakal secara mandiri membersihkan data miliknya manakala si *owner* telah masuk batas akhir fase (*out of scope*), maka hal ini bermakna Anda terbebas dari tuntutan untuk membubuhkan lantas me-*debug* porsi barisan koding ekstra buat mendapat akses kendali atas hal-hal demikian.

Sistem *ownership* mendominasi bagaimana tatanan sistem lainnya di ruang ekosistem pengerjaan bahasa Rust itu bekerja, jadi pastinya kita bakal banyak mendiskusikan ulasan-ulasan berdasar asas ini disepanjang rangkuman pada sisa halaman di buku ini. Mari langkahkan kaki berlanjut ke Bab 5 guna membedah terkait aksi penggugusan atas sekumpulan data rupa wujud komponen terhimpun disebuah tempat yaitu dinamai `struct`.

[ch13]: ch13-02-iterators.html
[ch6]: ch06-02-match.html#patterns-that-bind-to-values
[strings]: ch08-02-strings.html#storing-utf-8-encoded-text-with-strings
[deref-coercions]: ch15-02-deref.html#using-deref-coercions-in-functions-and-methods