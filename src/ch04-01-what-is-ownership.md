## Apa Itu Kepemilikan (Ownership)?

_Kepemilikan (Ownership)_ adalah seperangkat aturan yang mengatur bagaimana sebuah program Rust mengelola memori.
Semua program harus mengelola cara mereka menggunakan memori komputer saat berjalan.
Beberapa bahasa memiliki _garbage collection_ yang secara teratur mencari memori yang
tidak lagi digunakan saat program berjalan; pada bahasa lain, programmer harus secara eksplisit
mengalokasikan dan membebaskan memori. Rust menggunakan pendekatan ketiga: Memori dikelola
melalui sistem _ownership_ dengan serangkaian aturan yang diperiksa oleh kompilator (compiler). Jika
salah satu aturan dilanggar, program tidak akan dapat dikompilasi (won't compile). Tidak ada satupun dari fitur
_ownership_ yang akan memperlambat program Anda saat sedang berjalan.

Karena _ownership_ adalah konsep baru bagi banyak programmer, memang butuh sedikit waktu
untuk membiasakan diri. Kabar baiknya adalah semakin Anda berpengalaman dengan Rust
dan aturan-aturan sistem _ownership_-nya, Anda akan merasa semakin mudah untuk secara alami
mengembangkan kode yang aman dan efisien. Teruslah berlatih!

Ketika Anda memahami _ownership_, Anda akan memiliki fondasi yang kuat untuk memahami
fitur-fitur yang membuat Rust menjadi unik. Dalam bab ini, Anda akan mempelajari _ownership_ dengan
mengerjakan beberapa contoh yang berfokus pada struktur data yang sangat umum:
string.

> ### Stack dan Heap
>
> Banyak bahasa pemrograman tidak mengharuskan Anda untuk terlalu sering memikirkan tentang _stack_ (tumpukan) dan
> _heap_ (timbunan). Tetapi dalam bahasa pemrograman sistem seperti Rust, apakah sebuah
> nilai berada di _stack_ atau _heap_ akan memengaruhi bagaimana bahasa tersebut berperilaku dan mengapa
> Anda harus membuat keputusan tertentu. Beberapa bagian dari _ownership_ akan dijelaskan dalam
> kaitannya dengan _stack_ dan _heap_ di bagian selanjutnya dalam bab ini, jadi berikut adalah penjelasan
> singkat sebagai persiapan.
>
> Baik _stack_ maupun _heap_ adalah bagian dari memori yang tersedia untuk digunakan oleh kode Anda
> saat _runtime_ (waktu berjalan), tetapi keduanya terstruktur dengan cara yang berbeda. _Stack_ menyimpan
> nilai-nilai sesuai urutan saat mendapatkannya dan menghapus nilai-nilai tersebut dalam urutan
> yang berlawanan. Ini disebut sebagai _last in, first out (LIFO)_ (masuk terakhir, keluar pertama). Pikirkan seperti tumpukan
> piring: Ketika Anda menambahkan lebih banyak piring, Anda meletakkannya di atas tumpukan, dan ketika
> Anda membutuhkan piring, Anda mengambil salah satu dari paling atas. Menambahkan atau mengambil piring dari
> tengah atau bawah tidak akan berhasil dengan baik! Menambahkan data disebut _pushing
> onto the stack_ (mendorong ke _stack_), dan menghapus data disebut _popping off the stack_ (melepas dari _stack_). Semua
> data yang disimpan di _stack_ harus memiliki ukuran yang diketahui dan tetap (fixed size). Data dengan ukuran yang
> tidak diketahui pada saat kompilasi (compile time) atau ukuran yang mungkin berubah harus disimpan di _heap_
> sebagai gantinya.
>
> _Heap_ tidak terlalu terorganisir: Saat Anda meletakkan data di _heap_, Anda meminta
> sejumlah ruang tertentu. Pengalokasi memori (memory allocator) menemukan tempat kosong di _heap_
> yang cukup besar, menandainya sebagai sedang digunakan, dan mengembalikan sebuah _pointer_ (penunjuk), yang
> merupakan alamat dari lokasi tersebut. Proses ini disebut _allocating on the
> heap_ (mengalokasikan di _heap_) dan terkadang disingkat hanya dengan _allocating_ (mengalokasikan) (mendorong nilai ke
> _stack_ tidak dianggap mengalokasikan). Karena _pointer_ ke _heap_ memiliki ukuran yang
> diketahui dan tetap, Anda dapat menyimpan _pointer_ tersebut di _stack_, tetapi ketika Anda menginginkan
> data yang sebenarnya, Anda harus mengikuti _pointer_ tersebut. Bayangkan Anda sedang duduk di
> sebuah restoran. Ketika Anda masuk, Anda menyebutkan jumlah orang dalam rombongan Anda, dan
> pelayan (host) menemukan meja kosong yang muat untuk semuanya dan mengarahkan Anda ke sana. Jika
> seseorang dalam kelompok Anda datang terlambat, mereka dapat bertanya di mana Anda duduk untuk
> menemukan Anda.
>
> Mendorong ke _stack_ lebih cepat daripada mengalokasikan di _heap_ karena
> pengalokasi (allocator) tidak perlu mencari tempat untuk menyimpan data baru; lokasi tersebut
> selalu berada di urutan teratas _stack_. Sebagai perbandingan, mengalokasikan ruang di _heap_
> membutuhkan lebih banyak pekerjaan karena _allocator_ harus terlebih dahulu menemukan ruang yang cukup besar
> untuk menampung data dan kemudian melakukan pembukuan (bookkeeping) untuk bersiap menghadapi
> alokasi berikutnya.
>
> Mengakses data di _heap_ umumnya lebih lambat daripada mengakses data di
> _stack_ karena Anda harus mengikuti sebuah _pointer_ untuk sampai ke sana. Prosesor
> kontemporer (masa kini) lebih cepat jika jarangnya mereka melompat-lompat di dalam memori. Melanjutkan
> analogi tadi, pertimbangkan seorang pelayan di restoran yang menerima pesanan dari banyak meja.
> Adalah hal yang paling efisien untuk mendapatkan semua pesanan di satu meja sebelum pindah ke
> meja berikutnya. Mengambil pesanan dari meja A, lalu pesanan dari meja B,
> lalu dari A lagi, dan lalu dari B lagi akan menjadi proses yang
> jauh lebih lambat. Dengan alasan yang sama, sebuah prosesor biasanya dapat melakukan pekerjaannya dengan lebih baik jika
> ia bekerja pada data yang berdekatan dengan data lain (seperti yang ada di _stack_) daripada
> data yang letaknya lebih jauh (seperti yang bisa terjadi di _heap_).
>
> Ketika kode Anda memanggil sebuah fungsi, nilai-nilai yang diteruskan ke dalam fungsi tersebut
> (termasuk, berpotensi, _pointer_ ke data di _heap_) dan variabel lokal dari fungsi
> didorong (pushed) ke _stack_. Ketika fungsinya selesai, nilai-nilai tersebut
> dilepas (popped) dari _stack_.
>
> Melacak bagian kode mana yang menggunakan data apa di _heap_,
> meminimalkan jumlah data duplikat di _heap_, dan membersihkan data yang tidak terpakai
> di _heap_ sehingga Anda tidak kehabisan ruang merupakan semua permasalahan yang
> ditangani oleh _ownership_. Setelah Anda memahami _ownership_, Anda tidak perlu
> terlalu sering memikirkan tentang _stack_ dan _heap_. Tetapi mengetahui bahwa tujuan utama
> _ownership_ adalah untuk mengelola data _heap_ dapat membantu menjelaskan mengapa itu berfungsi sebagaimana
> mestinya.

### Aturan Kepemilikan (Ownership Rules)

Pertama, mari kita lihat aturan _ownership_ (kepemilikan). Ingatlah aturan-aturan ini saat kita
mempelajari contoh-contoh yang mengilustrasikannya:

- Setiap nilai di Rust memiliki seorang _owner_ (pemilik).
- Hanya boleh ada satu _owner_ pada satu waktu.
- Ketika _owner_ keluar dari lingkup (out of scope), nilainya akan dibuang (dropped).

### Lingkup Variabel (Variable Scope)

Kini setelah kita melewati sintaks dasar Rust, kita tidak akan menyertakan semua kode `fn main() {`
dalam contoh-contoh, jadi jika Anda mengikuti, pastikan untuk meletakkan
contoh-contoh berikut di dalam sebuah fungsi `main` secara manual. Sebagai hasilnya, contoh-contoh kita
akan menjadi sedikit lebih ringkas, yang memungkinkan kita untuk fokus pada detail sebenarnya daripada
kode pelat (boilerplate).

Sebagai contoh pertama tentang _ownership_, kita akan melihat cakupan (scope) dari beberapa variabel. Sebuah
_scope_ adalah rentang dalam sebuah program di mana suatu item (elemen) dianggap sah (valid). Perhatikan
variabel berikut:

```rust
let s = "hello";
```

Variabel `s` merujuk ke _string literal_ (literal string), di mana nilai string tersebut
di-hardcode ke dalam teks program kita. Variabel ini sah (valid) mulai dari titik di
mana ia dideklarasikan hingga akhir _scope_ (lingkup) saat ini. Listing 4-1 menunjukkan sebuah
program dengan komentar yang memberikan anotasi di mana variabel `s` akan menjadi valid.

<Listing number="4-1" caption="Sebuah variabel dan cakupan di mana ia valid (sah)">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-01/src/main.rs:here}}
```

</Listing>

Dengan kata lain, ada dua titik waktu yang penting di sini:

- Saat `s` mulai _memasuki (into)_ lingkup (scope), ia menjadi sah (valid).
- Ia tetap sah (valid) sampai ia keluar _dari (out of)_ scope.

Pada titik ini, hubungan antara _scope_ (lingkup) dan kapan variabel-variabel itu menjadi sah (valid)
mirip dengan bahasa pemrograman lainnya. Sekarang kita akan membangun di atas
pemahaman ini dengan memperkenalkan tipe `String`.

### Tipe `String`

Untuk mengilustrasikan aturan _ownership_, kita membutuhkan tipe data yang lebih kompleks
daripada yang telah kita bahas di bagian ["Tipe Data (Data Types)"][data-types]<!-- ignore -->
di Bab 3. Tipe-tipe yang dibahas sebelumnya memiliki ukuran yang diketahui (known size), dapat disimpan
di _stack_ dan dilepas (popped off) dari _stack_ ketika lingkup (_scope_) mereka berakhir, dan dapat dengan
cepat serta mudah disalin untuk membuat instans (instance) baru yang independen jika ada
bagian lain dari kode yang perlu menggunakan nilai yang sama dalam lingkup yang berbeda. Namun, kita ingin
melihat data yang disimpan di _heap_ dan mengeksplorasi bagaimana Rust tahu kapan harus
membersihkan data tersebut, dan tipe `String` merupakan contoh yang bagus.

Kita akan berkonsentrasi pada bagian dari `String` yang berhubungan dengan _ownership_.
Aspek-aspek ini juga berlaku untuk tipe data kompleks lainnya, baik yang disediakan oleh
pustaka standar (standard library) maupun yang Anda buat sendiri. Kita akan membahas aspek-aspek non-_ownership_ dari
`String` pada [Bab 8][ch8]<!-- ignore -->.

Kita telah melihat literal string (string literals), di mana nilai string di-hardcode ke dalam
program kita. Literal string memang nyaman digunakan, tetapi tidak cocok untuk setiap
situasi di mana kita mungkin ingin menggunakan teks. Salah satu alasannya adalah karena mereka
bersifat _immutable_ (tidak dapat diubah). Alasan lainnya adalah karena tidak setiap nilai string dapat diketahui saat kita menulis
kode program kita: Sebagai contoh, bagaimana jika kita ingin mengambil input pengguna dan menyimpannya?
Untuk situasi-situasi seperti inilah Rust memiliki tipe `String`. Tipe ini mengelola
data yang dialokasikan pada _heap_ dan dengan demikian mampu menyimpan sejumlah teks yang
tidak kita ketahui saat waktu kompilasi (compile time). Anda bisa membuat sebuah `String` dari literal string
menggunakan fungsi `from`, seperti ini:

```rust
let s = String::from("hello");
```

Operator titik dua ganda `::` memungkinkan kita untuk memberikan ruang nama (namespace) khusus untuk fungsi `from`
ini di bawah tipe `String` daripada menggunakan semacam nama seperti
`string_from`. Kita akan membahas sintaks ini lebih lanjut pada bagian ["Metode (Methods)"][methods]<!--
ignore --> di Bab 5, dan ketika kita berbicara tentang _namespacing_ dengan
modul-modul di ["Jalur untuk Merujuk ke Item dalam Pohon Modul"][paths-module-tree]<!-- ignore --> di Bab 7.

Jenis string yang ini _dapat_ diubah (mutated):

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-01-can-mutate-string/src/main.rs:here}}
```

Jadi, apa perbedaannya di sini? Mengapa `String` dapat diubah tetapi literal
tidak bisa? Perbedaannya terletak pada bagaimana kedua tipe data ini berurusan dengan memori.

### Memori dan Alokasi (Memory and Allocation)

Dalam kasus literal string, kita mengetahui isinya saat _compile time_ (waktu kompilasi), sehingga
teks tersebut secara langsung di-hardcode ke dalam eksekusi akhir (final executable). Inilah sebabnya mengapa literal string
itu cepat dan efisien. Namun sifat-properti ini hanya berasal dari sifat ketidakberubahan (immutability) literal
string. Sayangnya, kita tidak dapat menaruh sepotong memori (blob of memory) ke dalam
biner untuk setiap bagian teks yang ukurannya tidak diketahui pada waktu kompilasi (compile time) dan yang
ukurannya mungkin berubah saat menjalankan program.

Dengan tipe `String`, untuk mendukung potongan teks yang dapat diubah dan bisa diperbesar,
kita perlu mengalokasikan sejumlah memori pada _heap_, yang tidak diketahui saat waktu kompilasi,
untuk menampung isinya. Ini berarti:

- Memori tersebut harus diminta dari pengalokasi memori (memory allocator) pada saat _runtime_.
- Kita membutuhkan suatu cara untuk mengembalikan memori ini ke _allocator_ ketika kita sudah selesai dengan
  `String` kita.

Bagian pertama kita yang melakukannya: Saat kita memanggil `String::from`, implementasinya
meminta memori yang dibutuhkannya. Ini cukup universal dalam bahasa-bahasa
pemrograman.

Namun, bagian kedua berbeda. Dalam bahasa-bahasa dengan _garbage collector
(GC)_, sang GC melacak dan membersihkan memori yang tidak lagi digunakan,
dan kita tidak perlu memikirkannya. Pada sebagian besar bahasa tanpa GC,
adalah tanggung jawab kita untuk mengidentifikasi kapan memori tidak lagi digunakan dan untuk
memanggil kode yang secara eksplisit membebaskannya, sama seperti yang kita lakukan saat memintanya. Melakukan hal ini
secara benar secara historis merupakan masalah pemrograman yang sulit. Jika kita lupa,
kita akan membuang-buang memori (waste memory). Jika kita melakukannya terlalu dini, kita akan memiliki variabel yang tidak valid. Jika
kita melakukannya dua kali, itu juga merupakan _bug_. Kita harus memasangkan persis satu `allocate` (alokasikan) dengan
persis satu `free` (bebaskan).

Rust mengambil jalur yang berbeda: Memori dikembalikan secara otomatis segera setelah
variabel yang memilikinya keluar dari jangkauan (out of scope). Berikut ini adalah sebuah versi dari contoh _scope_ kita
dari Listing 4-1 menggunakan tipe `String` dan bukan literal string:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-02-string-scope/src/main.rs:here}}
```

Terdapat sebuah titik alami di mana kita dapat mengembalikan memori yang dibutuhkan oleh `String` kita
kepada si _allocator_: yaitu ketika `s` keluar dari lingkup (out of scope). Saat sebuah variabel keluar dari
_scope_, Rust memanggil sebuah fungsi khusus untuk kita. Fungsi ini bernama
`drop` (jatuhkan/buang), dan di situlah penulis (author) dari tipe `String` dapat meletakkan
kode untuk mengembalikan memori tersebut. Rust memanggil `drop` secara otomatis pada
kurung kurawal penutup.

> Catatan: Di C++, pola (pattern) pendealokasian (dealokasi) sumber daya di akhir masa pakai sebuah elemen (item's lifetime)
> terkadang disebut _Resource Acquisition Is Initialization (RAII)_.
> Fungsi `drop` di Rust akan terasa familiar bagi Anda jika Anda pernah menggunakan pola
> RAII.

Pola ini memiliki dampak yang mendalam pada cara penulisan kode Rust. Hal ini mungkin terlihat
sederhana sekarang, tetapi perilaku (behavior) kode bisa saja menjadi tidak terduga dalam situasi yang lebih
rumit ketika kita ingin membuat beberapa variabel menggunakan data
yang telah kita alokasikan pada _heap_. Mari kita telusuri beberapa situasi tersebut sekarang.

<!-- Old headings. Do not remove or links may break. -->

<a id="ways-variables-and-data-interact-move"></a>

#### Variabel dan Data yang Berinteraksi dengan `Move` (Berpindah)

Berbagai variabel dapat berinteraksi dengan data yang sama melalui cara yang berbeda di Rust.
Listing 4-2 memperlihatkan sebuah contoh menggunakan integer (bilangan bulat).

<Listing number="4-2" caption="Menugaskan (Assigning) nilai integer dari variabel `x` ke `y`">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-02/src/main.rs:here}}
```

</Listing>

Kita bisa menebak apa yang akan terjadi: "Ikat nilai `5` ke `x`; lalu, buat
salinan nilai di `x` dan ikat ke `y`." Sekarang kita memiliki dua variabel, `x`
dan `y`, dan keduanya bernilai `5`. Memang inilah yang terjadi, karena integer (bilangan bulat)
adalah nilai sederhana dengan ukuran yang tetap dan sudah diketahui (fixed size), sehingga kedua nilai `5` ini akan di-push (didorong)
ke dalam *stack*.

Sekarang mari kita lihat versi tipe `String`:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-03-string-move/src/main.rs:here}}
```

Ini terlihat sangat mirip, jadi kita mungkin berasumsi bahwa cara kerjanya akan
sama: yaitu, baris kedua akan membuat salinan (copy) nilai di `s1` dan mengikatnya
ke `s2`. Tetapi bukan itu yang sebenarnya terjadi.

Lihatlah Gambar 4-1 untuk melihat apa yang terjadi pada tipe `String` di balik layar.
Sebuah `String` terdiri dari tiga bagian (ditunjukkan di sisi kiri): *pointer* ke
memori yang menyimpan isi string, *length* (panjang), dan *capacity* (kapasitas).
Grup data ini disimpan di dalam *stack*. Di sisi kanan, adalah memori di
_heap_ yang menampung isi string tersebut.

<img alt="Two tables: the first table contains the representation of s1 on the
stack, consisting of its length (5), capacity (5), and a pointer to the first
value in the second table. The second table contains the representation of the
string data on the heap, byte by byte." src="img/trpl04-01.svg" class="center"
style="width: 50%;" />

<span class="caption">Gambar 4-1: Representasi di dalam memori dari `String` yang
menyimpan nilai `"hello"` yang diikat ke `s1`</span>

_Length_ (Panjang) adalah seberapa besar memori (dalam ukuran byte), yang sedang digunakan
oleh isi dari `String` saat ini. _Capacity_ (Kapasitas) merupakan jumlah keseluruhan memori (dalam byte), yang telah
diterima oleh `String` dari si *allocator*. Perbedaan antara *length* dan
*capacity* itu penting, namun tidak dalam konteks ini, jadi untuk sementara waktu kita abaikan
saja *capacity*.

Saat kita menugaskan (assign) `s1` ke `s2`, data `String` tersebut disalin (copy), yang artinya kita menyalin
*pointer*, *length*, beserta *capacity* yang ada di dalam *stack*. Kita tidak menyalin
data di *heap* yang ditunjuk oleh *pointer* tersebut. Dengan kata lain, representasi data
di dalam memori terlihat persis seperti Gambar 4-2.

<img alt="Three tables: tables s1 and s2 representing those strings on the
stack, respectively, and both pointing to the same string data on the heap."
src="img/trpl04-02.svg" class="center" style="width: 50%;" />

<span class="caption">Gambar 4-2: Representasi di memori untuk variabel
`s2` yang memiliki sebuah salinan dari *pointer*, *length*, beserta *capacity* milik `s1`</span>

Representasi datanya _tidak_ terlihat seperti Gambar 4-3, di mana merupakan wujud dari memori
jika Rust juga turut menyalin data pada *heap*. Apabila Rust melakukan ini,
operasi `s2 = s1` bisa menjadi operasi yang sangat mahal (expensive) dalam hal performa saat *runtime* jika
data di *heap* tersebut berukuran besar.

<img alt="Four tables: two tables representing the stack data for s1 and s2,
and each points to its own copy of string data on the heap."
src="img/trpl04-03.svg" class="center" style="width: 50%;" />

<span class="caption">Gambar 4-3: Kemungkinan lain yang mungkin dilakukan oleh
`s2 = s1` jika Rust juga menyalin (copied) data *heap*-nya</span>

Sebelumnya kita telah mengatakan bahwa, ketika sebuah variabel keluar dari lingkup (*out of scope*), Rust akan secara otomatis
memanggil fungsi `drop` dan membebaskan (clean up) memori *heap* variabel itu. Namun,
Gambar 4-2 menampakkan kedua data *pointer* sedang menunjuk ke lokasi yang sama. Hal ini menjadi sebuah
masalah: apabila `s2` dan `s1` sama-sama keluar dari cakupan, mereka berdua akan mencoba untuk membebaskan (*free*)
memori yang sama tersebut. Kondisi ini dikenal sebagai *error double free* dan merupakan salah satu *bug* di dalam keamanan
memori (memory safety bugs) yang sudah kami singgung sebelumnya. Membebaskan (Freeing) memori sebanyak dua kali dapat menyebabkan korupsi memori (memory corruption),
yang berpotensi mengarah ke kerentanan keamanan (security vulnerabilities).

Guna senantiasa memastikan keamanan di memori (memory safety), tepat sesudah baris kode `let s2 = s1;`, sistem Rust menganggap bahwa `s1`
kini tak berlaku lagi (no longer valid). Oleh karena itulah, Rust jadi tidak perlu membebaskan (*free*) apa pun pada saat `s1` berada di
luar cakupan (out of scope). Perhatikanlah apa jadinya kalau Anda menjajal untuk memanfaatkan tipe `s1` setelah `s2` ini
dibuat; itu tidak akan bisa dikompilasi:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-04-cant-use-after-move/src/main.rs:here}}
```

Anda akan mendapatkan error seperti ini, Rust mencegah Anda agar dilarang memanfaatkan kembali
sebuah referensi (reference) yang tak valid (invalidated reference):

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-04-cant-use-after-move/output.txt}}
```

Kalau Anda pernah mendengar istilah *shallow copy* dan *deep copy* sewaktu bereksperimen dengan
bahasa pemrograman yang lain, konsep *copying the pointer, length, and capacity without copying the data* (menyalin pointer, panjang, dan kapasitas tanpa menyalin datanya)
kemungkinan akan terdengar mirip dengan sebuah *shallow copy*. Namun, karena Rust
juga membuat variabel aslinya menjadi tak sah / invalid (*invalidates*), alih-alih disebut sebagai
*shallow copy*, ia lalu dinamai sebagai pemindahan status, yakni sebuah _move_. Terkait dari contoh kasus ini, kami dapat menyimpulkan bahwa `s1`
telah _dipindahkan (moved)_ masuk menuju (into) `s2`. Maka dari itu, apa yang sebenarnya terjadi (what actually happens) tertampil di Gambar 4-4.

<img alt="Three tables: tables s1 and s2 representing those strings on the
stack, respectively, and both pointing to the same string data on the heap.
Table s1 is grayed out because s1 is no longer valid; only s2 can be used to
access the heap data." src="img/trpl04-04.svg" class="center" style="width:
50%;" />

<span class="caption">Gambar 4-4: Representasi di memori (memory) setelah `s1`
dibuat tidak valid (*invalidated*)</span>

Itu lantas menyelesaikan permasalahan (problem) kita! Karena sekarang hanya komponen `s2` sajalah yang valid, saat (when) komponen itu telah keluar dari ruang lingkup (*out of scope*),
hanyalah entitas dirinya sendirilah yang akan membebaskan (*free*) pangkalan memori itu, dan selesailah.

Sebagai tambahan (In addition), tersimpan adanya sebuah pilihan desain yang secara implisit mendasari di balik semua itu: Rust tidak akan pernah secara otomatis (never automatically) menciptakan salinan data berwujud "mendalam" atau "deep" dari data yang Anda miliki. Kesimpulannya (Therefore), semua penyalinan otomatis (automatic copying) sangat layak diyakini tak bakal mencederai kecepatan efisiensi / tak mahal dari segi performa waktu-berjalan (*runtime performance*).

#### Cakupan dan Penugasan (Scope and Assignment)

Hal yang sebaliknya _(The inverse of this is true)_ pun berlaku untuk keterkaitan (*relationship*) antara _scoping_ (cakupan), *ownership* (kepemilikan), beserta
memori yang dibebaskan (freed) melalui fungsionalitas `drop`. Begitu Anda memberikan (assigning) nilai baru pada
variabel yang sudah ada (existing variable), Rust akan memanggil tipe `drop` dan membebaskan
memori asli variabel tersebut (original value's memory) dengan seketika. Simak pada kode ini
sebagai contohnya:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-04b-replacement-drop/src/main.rs:here}}
```

Pada awalnya, kita mendeklarasikan variabel `s` lantas mengikatnya (bind it to a) ke sebuah `String` dengan
nilai `"hello"`. Kemudian, kita sekonyong-konyong menciptakan sebuah tipe nilai dari `String` (with the value `"ahoy"`)
yang lalu di-assign ke `s` (assign it to `s`). Sewaktu di kondisi saat ini (At this point), tiada satu pun komponen (nothing) yang me-refer (referring to) pada nilai original `"hello"` (original value) pada jajaran di *heap* (at all).
Gambar 4-5 memvisualkan ilustrasi kondisi dari alokasi memori saat ini (now):

<img alt="One table representing the string value on the stack, pointing to
the second piece of string data (ahoy) on the heap, with the original string
data (hello) grayed out because it cannot be accessed anymore."
src="img/trpl04-05.svg" class="center" style="width: 50%;" />

<span class="caption">Gambar 4-5: Visual dari nilai memori sesudah isi aslinya telah (initial value) sepenuhnya diover-ride / digantikan (replaced) </span>

Karena tidak ada yang mereferensikan string-awal tadi (The original string), maka nilainya itu (is now out of scope).
Rust akan menjalankan fungsionalitas memori tersebut (will run the drop function on it) lalu rupa dari ruang di memorinya akan seketika dibebaskan (will be freed right away). Disaat pengguna meluncurkan percetakan (print the value at the end), hasil di parameternya akan mencetak `"ahoy, world!"`.

<!-- Old headings. Do not remove or links may break. -->

<a id="ways-variables-and-data-interact-clone"></a>

#### Variabel dan Data Berinteraksi menggunakan Fungsi `Clone`

Andaikata kita benar-benar ingin menyalin sedalam-dalamnya (_deeply copy_) seluruh data _heap_ dari tipe `String`,
bukan sebatas pada alokasi _stack data_ saja, kita bisa memakai metode yang lazim dipakai bernama `clone`.
Pembahasan secara rinci tentang sintaks metode akan kita bahas di Bab 5, namun
karena _methods_ (metode) termasuk fitur yang sangat umum dalam berbagai bahasa pemrograman,
kemungkinan Anda telah menjumpainya sebelum ini.

Inilah contoh baris-baris kode dari metode `clone` untuk melihat aksinya:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-05-clone/src/main.rs:here}}
```

Rangkaian kode ini berjalan dengan semestinya, dan secara eksplisit menciptakan perilaku yang tercermin pada visual dari Gambar 4-3, di mana _heap data_ pada akhirnya benar-benar disalin.

Manakala Anda berjumpa dengan pemanggilan metode `clone`,
Anda akan mengerti bahwa ada beberapa kode tambahan yang
sedang dieksekusi dan kode tersebut mungkin memakan biaya komputasi yang mahal (lambat/membebani performa).
Ini merupakan indikator visual yang menandakan bahwa ada proses khusus yang sedang terjadi.

#### Data Stack Saja (Stack-Only Data): Pemakaian `Copy`

Masih ada sedikit hal yang belum kita bahas.
Kode yang menggunakan tipe *integer* (bilangan bulat) ini—seperti yang
pernah ditunjukkan sebelumnya pada Listing 4-2—bekerja
secara normal dan valid:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-06-copy/src/main.rs:here}}
```

Namun kode ini sepertinya bertentangan dengan apa yang baru saja kita pelajari:
Kita tidak memanggil metode `clone`, tetapi nilai `x`
masih valid dan tidak dipindahkan (_moved_) ke `y`.

Alasannya adalah karena tipe data seperti _integer_ (bilangan bulat)
ukurannya sudah diketahui dengan pasti pada saat waktu kompilasi (_compile time_) dan seluruhnya disimpan di dalam *stack*, sehingga proses menyalin nilai aktualnya 
bisa dilakukan dengan sangat cepat. 
Artinya, tidak ada alasan bagi kita untuk membuat `x` menjadi tidak valid setelah kita membuat variabel `y`.
Dengan kata lain, tidak ada perbedaan antara *deep copy* dan *shallow copy* di sini,
sehingga memanggil `clone` tidak akan mendatangkan perbedaan kinerja jika dibandingkan dengan _shallow copying_ (penyalinan dangkal) biasa,
sehingga kita dapat mengabaikannya.

Rust menyediakan anotasi *trait* khusus yang bernama `Copy` yang dapat kita berikan pada tipe data yang disimpan di dalam *stack*, seperti halnya bilangan bulat (*integers*)
(kita akan membahas lebih lanjut tentang *traits* di Bab 10). Apabila sebuah tipe mengimplementasikan *trait* `Copy`, variabel yang menggunakannya tidak akan berpindah (_move_),
melainkan akan disalin (_copied_) secara trivial,
sehingga nilainya akan tetap valid setelah ditugaskan (_assigned_) ke variabel lain.

Rust tidak akan membiarkan kita memberikan anotasi `Copy` pada suatu tipe apabila tipe tersebut,
atau bagian mana pun darinya, telah mengimplementasikan *trait* `Drop`. Jika tipe tersebut membutuhkan suatu hal khusus untuk terjadi saat nilainya keluar dari lingkup (_out of scope_) dan kita menambahkan anotasi `Copy` kepadanya, kita akan mendapatkan pesan galat kompilasi (_compile-time error_). Untuk mempelajari cara menambahkan anotasi `Copy` ke tipe buatan Anda agar mengimplementasikan *trait* tersebut, simak bagian "Derivable Traits" di Lampiran C.

Lantas, tipe data apa saja yang mengimplementasikan *trait* `Copy`?
Anda dapat memeriksa dokumentasi dari setiap tipe data untuk memastikannya,
tetapi sebagai aturan umumnya, kelompok nilai skalar sederhana dapat mengimplementasikan `Copy`,
dan tidak ada tipe data yang memerlukan alokasi atau yang berupa suatu sumber daya (_resource_) yang dapat mengimplementasikan `Copy`.
Berikut adalah beberapa tipe data yang mengimplementasikan `Copy`:

- Semua tipe bilangan bulat (*integer*), seperti `u32`.
- Tipe boolean (`bool`), beserta nilai `true` dan `false`.
- Semua tipe data *floating-point* (bilangan pecahan), seperti `f64`.
- Tipe karakter (`char`).
- Tuples, asalkan mereka hanya mengandung tipe-tipe data yang juga mengimplementasikan `Copy`. Sebagai contoh, `(i32, i32)` mengimplementasikan `Copy`, tetapi tipe `(i32, String)` tidak.

### Kepemilikan (Ownership) dan Fungsi (Functions)

Mekanika dari mengoper (passing) nilai ke sebuah fungsi itu mirip dengan saat menugaskan (_assigning_) nilai ke variabel. Mengoper variabel ke dalam suatu fungsi akan memindahkannya (_move_) atau menyalinnya (_copy_), sama persis dengan yang dilakukan oleh penugasan (assignment). Listing 4-3 menyajikan contoh beserta anotasi yang menunjukkan di mana variabel mulai memasuki dan keluar dari lingkupnya (_scope_).

<Listing number="4-3" file-name="src/main.rs" caption="Fungsi-fungsi dengan anotasi ownership dan scope">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-03/src/main.rs}}
```

</Listing>

Apabila kita mencoba menggunakan `s` setelah pemanggilan `takes_ownership`,
Rust akan melemparkan pesan galat kompilasi (_compile-time error_). Pemeriksaan statis semacam ini melindungi kita dari kesalahan. Cobalah untuk menambahkan beberapa baris kode ke `main` yang menggunakan `s` dan `x` untuk melihat di mana Anda dapat menggunakannya dan di mana aturan kepemilikan (ownership) mencegah Anda untuk melakukannya.

### Nilai Kembalian dan Cakupan (Return Values and Scope)

Mengembalikan nilai juga dapat mentransfer kepemilikan (ownership). Listing 4-4 menguak wujud
dari sebuah fungsi yang mengembalikan sebuah nilai, beserta anotasi yang serupa dengan Listing 4-3.

<Listing number="4-4" file-name="src/main.rs" caption="Mentransfer kembali *ownership* dari nilai kembalian (*return values*)">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-04/src/main.rs}}
```

</Listing>

Kepemilikan dari sebuah variabel selalu mengikuti pola yang sama:
Menugaskan sebuah nilai ke variabel lain akan memindahkannya (_move_). Saat sebuah variabel yang menyimpan data di *heap* keluar dari lingkup (*out of scope*), nilai variabel tersebut akan dibersihkan oleh fungsionalitas `drop` kecuali kepemilikan atas datanya telah dipindahkan ke variabel lain.

Meskipun cara ini berhasil, mengambil kepemilikan dan kemudian mengembalikannya lagi pada setiap fungsi akan sedikit merepotkan. Bagaimana jika kita ingin membiarkan sebuah fungsi menggunakan suatu nilai namun tidak mengambil kepemilikannya? Sangatlah menyebalkan apabila segala hal yang kita operasikan (passing) juga harus dioperasikan kembali ke kita jika kita ingin menggunakannya lagi, selain itu ada juga data hasil dari blok fungsi (body function) yang mungkin ingin kita kembalikan juga.

Rust menyanggupi untuk mengembalikan banyak nilai secara bersamaan dengan menggunakan *tuple*, seperti yang ditunjukkan pada Listing 4-5.

<Listing number="4-5" file-name="src/main.rs" caption="Mengembalikan suatu *ownership* ke dalam paramater">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-05/src/main.rs}}
```

</Listing>

Akan tetapi, hal ini terkesan terlalu banyak ritual dan merepotkan untuk sebuah konsep yang seharusnya menjadi hal lumrah. Syukurnya, terdapat fitur di Rust untuk menggunakan suatu nilai tanpa memindahkan kepemilikannya (transferring ownership), yang disebut sebagai: *references* (referensi).


[data-types]: ch03-02-data-types.html#data-types
[ch8]: ch08-02-strings.html
[traits]: ch10-02-traits.html
[derivable-traits]: appendix-03-derivable-traits.html
[methods]: ch05-03-method-syntax.html#methods
[paths-module-tree]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html

{{#quiz quizzes/ch04-01-ownership-sec1-stackheap.toml}}

{{#quiz quizzes/ch04-01-ownership-sec2-moves.toml}}

