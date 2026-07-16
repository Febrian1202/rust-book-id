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

Beberapa variabel dapat berinteraksi dengan data yang sama dengan cara-cara berbeda dalam Rust.
Listing 4-2 memperlihatkan sebuah contoh menggunakan bilangan bulat (integer).

<Listing number="4-2" caption="Menugaskan (Assigning) nilai integer dari variabel `x` ke `y`">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-02/src/main.rs:here}}
```

</Listing>

Kita mungkin bisa menebak apa fungsinya: "Ikat nilai `5` ke `x`; lalu, buat
salinan nilai di `x` dan ikat ke `y`." Sekarang kita memiliki dua variabel, `x`
dan `y`, dan keduanya bernilai `5`. Memang inilah yang sedang terjadi, karena *integer* (bilangan bulat)
adalah nilai sederhana dengan ukuran tetap dan diketahui (fixed size), sehingga kedua nilai `5` ini akan didorong (pushed)
ke dalam *stack*.

Sekarang mari kita lihat versi tipe `String`:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-03-string-move/src/main.rs:here}}
```

Ini terlihat sangat mirip, jadi kita mungkin berasumsi bahwa cara kerjanya akan
sama: Yaitu, baris kedua akan membuat salinan (copy) nilai di `s1` dan mengikatnya
(bind) ke `s2`. Tetapi bukan itu yang sebenarnya terjadi.

Lihatlah Gambar 4-1 untuk melihat apa yang terjadi pada tipe `String` di balik layar
(under the covers). Sebuah `String` terdiri dari tiga bagian, ditunjukkan di sisi kiri: sebuah *pointer* ke
memori yang menyimpan isi string tersebut, sebuah *length* (panjang), dan sebuah *capacity* (kapasitas).
Grup data ini disimpan di dalam *stack*. Sedangkan di sebelah kanan adalah memori di
_heap_ yang menampung konten / isi stringnya.

<img alt="Two tables: the first table contains the representation of s1 on the
stack, consisting of its length (5), capacity (5), and a pointer to the first
value in the second table. The second table contains the representation of the
string data on the heap, byte by byte." src="img/trpl04-01.svg" class="center"
style="width: 50%;" />

<span class="caption">Gambar 4-1: Representasi di dalam memori dari `String` yang
memegang (holding) nilai `"hello"` yang diikat ke `s1`</span>

_Length_ (Panjang) adalah seberapa besar memori, dalam ukuran byte, yang sedang digunakan
oleh isi dari `String` saat ini. _Capacity_ (Kapasitas) merupakan jumlah keseluruhan memori, dalam byte, yang telah
diterima oleh `String` dari si *allocator*. Perbedaan antara *length* dan
*capacity* itu penting, namun bukan di dalam konteks ini, sehingga untuk sekarang ini, tidak apa-apa mengabaikan
*capacity*.

Saat kita menugaskan (assign) `s1` ke `s2`, data `String` tersebut disalin, artinya kita menyalin
*pointer*, *length*, beserta *capacity* yang ada di dalam *stack*. Kita tidak menyalin
data di dalam *heap* yang ditunjuk oleh *pointer* tersebut. Dengan kata lain, representasi data
(data representation) di dalam memori terlihat persis seperti Gambar 4-2.

<img alt="Three tables: tables s1 and s2 representing those strings on the
stack, respectively, and both pointing to the same string data on the heap."
src="img/trpl04-02.svg" class="center" style="width: 50%;" />

<span class="caption">Gambar 4-2: Representasi di memori untuk variabel
`s2` yang memiliki sebuah salinan (copy) dari *pointer*, *length*, beserta *capacity* milik `s1`</span>

Representasi datanya _tidak_ terlihat seperti Gambar 4-3, di mana merupakan wujud dari bentuk memori
jika Rust malah juga turut menyalin data pada *heap*. Apabila Rust melakukan ini,
operasi `s2 = s1` bisa menjadi operasi yang sangat membebani (expensive) dalam hal performa di waktu-berjalan (*runtime*) jika
data di dalam *heap* tersebut berukuran besar.

<img alt="Four tables: two tables representing the stack data for s1 and s2,
and each points to its own copy of string data on the heap."
src="img/trpl04-03.svg" class="center" style="width: 50%;" />

<span class="caption">Gambar 4-3: Kemungkinan (possibility) lain atas apa yang mungkin dilakukan (might do)
`s2 = s1` jika Rust turut menyalin (copied) data *heap*-nya juga</span>

Sebelumnya, kita telah mengatakan jika ketika variabel keluar dari cakupan (out of scope), secara otomastis Rust akan
memanggil fungsi `drop` dan membereskan (cleans up) memori *heap* variabel itu. Namun,
Gambar 4-2 menampakkan kedua data pointer sedang menunjuk (pointing) ke arah lokasi yang persis sama. Ini merupakan
masalah: Bilamana `s2` beserta `s1` sama-sama keluar dari cakupan, mereka berdua akan mencoba berupaya untuk membebaskan (free)
memori yang sama tersebut. Kondisi ini dikenal sebagai *error* atau galat _double free_ dan ia juga termasuk dari salah satu *bug* di dalam keamanan
memori (memory safety bugs) yang sudah kami singgung perihal ini sebelumnya. Membebaskan (Freeing) memori sebanyak dua kali dapat menuntun terjadinya korupsi pada memori (memory corruption),
yang kelak berpotensi sanggup mengarah ke kerentanan keamanan (security vulnerabilities).

Guna senantiasa memastikan keamanan di memori (memory safety), tepat sesudah baris penulisan kode `let s2 = s1;`, sistem milik Rust menganggap kalau `s1`
kini tak berlaku lagi (no longer valid). Oleh karena itulah, Rust jadi tidak perlu membebaskan / (free) apa pun pada saat `s1` itu berada di
luar cakupan (out of scope). Perhatikanlah akan apa jadinya kalau Anda menjajal untuk memanfaatkan tipe `s1` pasca `s2` ini
dibentuk; itu tentu tidaklah bakalan berfungsi:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-04-cant-use-after-move/src/main.rs:here}}
```

Anda segera bakal merengkuh galat semacam ini diakibatkan oleh Rust telah mencegah Anda agar dilarang memanfaatkan kembali
sebuah referensi (reference) yang tak valid (invalidated reference):

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-04-cant-use-after-move/output.txt}}
```

Kalau saja Anda pernah mendengar serta menyimak istilah dari frasa rupa _shallow copy_ dan perihal rupa tipe _deep copy_ sembari mengerjakan dan bereksperimen dengan
bahasa pemrograman yang lain, ide dari prinsip _copying the pointer, length, and capacity without copying the data_ (menyalin pointer, panjang, dan kapasitas tanpa menyalin datanya)
besar kemungkinannya beresonansi seolah mirip dengan apa yang dinamakan dengan membuat rupa tipe salinan yang tak mendalam atau *shallow copy*. Kendatipun demikian,
sehubungan Rust ini juga merubah status dari variabel awal atau variabel perdananya menjadi tak sah / invalid (*invalidates*), alih-alih dilabeli sebagai penyebutan
*shallow copy*, ia lalu dinamai sebagai pemindahan status, yakni sebuah _move_. Terkait dari contoh kasus ini, kami dapat menyimpulkan bahwa komponen `s1`
telah _dipindahkan (moved)_ masuk menuju (into) rupa `s2`. Maka dari itu, gambaran faktual tentang apa yang sebenarnya terjadi (what actually happens) tertampil di Gambar 4-4.

<img alt="Three tables: tables s1 and s2 representing those strings on the
stack, respectively, and both pointing to the same string data on the heap.
Table s1 is grayed out because s1 is no longer valid; only s2 can be used to
access the heap data." src="img/trpl04-04.svg" class="center" style="width:
50%;" />

<span class="caption">Gambar 4-4: Visual representasi di alam memori (memory) setelah rupa di entitas `s1` telah secara permanen
dibuat tak valid (*invalidated*)</span>

Itu lantas menyelesaikan dilema atau permasalahan (problem) kita! Karena sekarang hanya komponen `s2` sajalah yang valid, pas (when) komponen itu telah memisahkan diri ke luar batas ranah (out of scope),
hanyalah entitas dirinya sendirilah yang bakalan melepaskan / membebaskan pangkalan memori itu (free the memory), dan berakhirlah sudah tugas kita.

Di tambahannya (In addition), tersimpan adanya rupa pilihan kerangka desain yang diam-diam (implied) di balik tirai konsep tersebut: Sistem pada bahasa Rust ya mutlak pantang untuk sewaktu-waktu secara otomatis (never automatically) menciptakan salinan data berwujud "mendalam" atau "deep" atas tipe jajaran di data yang Anda miliki. Konklusinya (Therefore), pengkopian wujud apapun di proses salin bentuk menyalin data _otomatis_ (automatic copying) sangat layak diyakini tak bakal mencederai kecepatan efisiensi / tak rakus komputasi dalam hal rupa ranah kinerja disaat beroperasional / *runtime performance*.

#### Cakupan dan Pemberian Nilai / Scope and Assignment (Penugasan)

Kondisi sebaliknya _(The inverse of this is true)_ pun berlaku untuk wujud dari parameter relasi antar-lingkupan (scoping), sistem kepemilikan _(ownership)_, beserta
pembebasan memori yang dieksekusi fungsionalitas `drop` juga. Begitu Anda melakukan proses penetapan atau rupa pengisisan parameter di tipe komponen yang nilai (value) barunya sama sekali segar (_completely new_) terhadap rujukan tipe elemen (_variable_) telah eksis, dari bahasa ini akan segera mengeksekusi parameter pemanggilan wujud rupa fungsional tipe `drop` dan lantas sigap melepaskan dan segera membebaskan memori komponen dasar parameternya tanpa nunggu (free the original value’s memory immediately). Simak di rupa koding tersebut sebagai representasi peragaannya:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-04b-replacement-drop/src/main.rs:here}}
```

Pada wujud di mula-mulanya ini di per-kodingan kita perkenalkan parameter (_declare a variable_) tipe bernilai komponen dari rentangan parameter inisial `s` lantas disambungkan rupa pengisiannya (bind it to a) `String` beserta wujud pangkalan dari elemen rupa poin entitas parameternya
yaitu bertipe wujud nilai `"hello"`. Sehabis tipe parameternya di rupa itu, sekonyong-konyong programer lekas men-generasikan sebidang parameter baru pada komponen wujud rupa dari tipe tipe rupa wujud `String` (with the value `"ahoy"`) lantas melakukan perujukan kepada `s` (assign it to `s`). Sewaktu dan di masa parameter tipe kondisi saat ini (At this point), tiada sedikitpun komponen rujukan / bentuk parameter yang tipe-tipenya menunjuk wujud (nothing is referring to) pada parameter atau wujud elemen ke entitas data aslinya (original value) ke pada jajaran penyimpanan (heap) di tipe itu (at all). Perawakan gambar rentangan wujud pada gambar di urutan 4-5 memvisualkan ilustrasi kondisi dari letak penampungan _stack_ serta bentuk isian rupa pangkalan nilai _heap_ di kini (now):

<img alt="One table representing the string value on the stack, pointing to
the second piece of string data (ahoy) on the heap, with the original string
data (hello) grayed out because it cannot be accessed anymore."
src="img/trpl04-05.svg" class="center" style="width: 50%;" />

<span class="caption">Gambar 4-5: Cerminan visual parameter entitas komponen bentuk pada sistem internal ruang memori seusai wujud dari rentangan di entitas pangkalan tipe data sediakala (initial value) berhasil diover-ride lantas posisinya ditimpa ganti pada porsi perombakan kesemua wujud dan rupa parameternya </span>

Untaian bentuk entitas dasar atau string-awal tadi (The original string) lantas sesegera itu serta-merta cabut dari ruang lingkupan tipe / _scope_ tersebut. (Rust will run the drop function on it and its memory will be freed right away) Programer dari ekosistem perancangan (Rust) ini bakal menjalankan rupa bentuk komponen (function on it) lalu rupa dari komponen wadah pengisian internal komputernya seketika dan saat ini (will be freed right away). Disaat pengguna meluncurkan percetakan nilai bentuk di pangkalan (print the value at the end), hasil di parameternya segera berganti mencetak bentuk `"ahoy, world!"`.

<!-- Old headings. Do not remove or links may break. -->

<a id="ways-variables-and-data-interact-clone"></a>

#### Variabel dan Data Berinteraksi menggunakan Fungsi `Clone`

Andaikata pengguna program koding ini benar-benar (_do_ want to) memiliki hasrat untuk meng-gandakan sedalam-dalamnya secara utuh pertiap jengkal pada per-komponen rentang dan bentuk entitas di parameter data rupa wujud bertipe di tataan wadah dan jajaran *heap* _(deeply copy the heap data of the `String`)_, bukanlah hanya sebatas ke pada rupa elemen tataan per-*stack* _(not just the stack data)_, para peracik skrip ini diperbolehkan kok leluasa memakai rupa (we can use a common method called) suatu metode atau varian fungsional nan lumrah dipakai ya bertipe-nama sebagai rupa tipe wujud metode bernama bentuk `clone`. Tipe wujud dari rancang bentuk di syntax-metode _(We’ll discuss method syntax in Chapter 5)_, kendati disebabkan bahwasanya _methods_ termasuk fitur yang sedemikian familiar dalam pelbagai rancangan pangkalan wujud piranti penciptaan aplikasi dan bahasa lainnya _(because methods are a common feature in many programming languages)_, kemungkinan peng-koder _(you’ve probably seen them before)_ pastinya telah mendapatinya dan wara-wiri mengenalnya di luaran sana lho kan.

Inilah jajaran rentangan pada barisan-barisan dari percontohan untuk _clone method_ di ber-aksi (in action):

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-05-clone/src/main.rs:here}}
```

Rangkaian paramater koding dari (This works just fine) rentang di rupa ini sukses tereksekusi mulus-lancar plus dengan tegas beraksi meng-kompilasi perilaku sesuai tatanan wujud yang di-cerminkan lewat visual dari parameter bentuk wujud Gambar ke 4-3, dan _heap data_ pada akhirnya _ber-sungguh-sungguh (does)_ di parameter pengkopiannya rupa elemen rupa di salin.

Manakala koder berjumpa serangkaian rupa tipe dari rujukan ke metode _(When you see a call to `clone`)_, penggunanya seketika otomatis memaklumi rupa (_you know that_) bahwasannya beberapa rentangan kode wujud parameter _(arbitrary code)_ sedang dimuat (executed) lantas dari parameter tersebut barangkali wujud entitas itu (and that code may be) mengkonsumsi asupan performa sangat tebal nan (expensive). Ini selaksa rupa bentuk parameter isyarat lampu peringatan berupa pertanda-visual (visual indicator) seakan ada sekumpulan per-kejadian rentangan (something different is going on) spesial atau ganjil lain di perwujudan sistem atau rupa metode komponen itu lagi wujud dan bersemayam berlangsung lho ya kawan (is going on).

#### Data Stack Saja (Stack-Only Data): Pemakaian Tipe Rupa Parameter Fungsi `Copy`

Nah wujud dari parameter di rentangan lalin itu masih punya (There’s another wrinkle we haven’t talked about yet). Rupa-rupa tataan pada komponen atau rentangan-rentangan paramater `code using integers` ini—dan elemen maupun secuil porsinya tataan ini dari parameternya pernah disodorkan serta didemonstrasikan dalam percontoh (shown in Listing 4-2)—beraksi jalan operasional normalnya serta wujud rupa tipenya bisa sahih serta wujud ber-*valid* secara paripurna pula ya _(works and is valid)_:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-06-copy/src/main.rs:here}}
```

Ironinya di parameter rentangan skrip `code` ini (But this code seems to contradict what we just learned): Per-kodingan kita nyatanya (We don’t have a call to `clone`) absen memanggil paramater tipe metode (clone), kendatipun wujud (but `x` is still valid and wasn’t moved into `y`) rentangan variabel elemen untuk (x) lantas diam-diam senantiasa bisa `valid` lantas sama sekalinya tak berwujud dialihkan serta ber-*moved into* (`y`).

Intinya begini dan poinnya tipe parameternya di sini ialah rupa dari elemen-elemen (_The reason is that types such as integers_) pada contoh (integers) lantas di mana dari rentang ini rupa parameternya ia ber-kemampuan daya dan batas ukur dari tipe ini yang lumrah dipastikan secara pakem teridentifikasi wujud tipe bentuk rentang paramater rupa data kapasitas ukur pastinya dari fase peng-prosesan _compile time_ di komponen parameternya di letakkan utuh tersimpan di tipe perawakan pangkalan memori _stack_ (_stored entirely on the stack_), hal hasil wujud rupa proses per-gandaan (so copies of the actual values are quick to make) parameter data sesungguhnyanya ya (_actual values_) sangat berkejaran cepat lincah dan instan eksekusinya. Tipe rupa dan wujud tersebut (That means there’s no reason we would want to prevent `x` from being valid after we create the variable `y`) menerjemahkan secara tidak langsung rupa makna bahwasanya tidak akan pernah (no reason) dari sisi programernya ada alasan khusus berniatan menyekat _(prevent)_ `x` alhasil rupa rentang wujud tipe komponen berentitas parameter di pangkalan itu gagal lantas tak ber-(valid) padahal kita cuma memformulasikan sebidang rupa entitas (variable) yang baru dari penamaan-nya `y`. Secara simpelnya (_In other words_), rupa parameter komponen di pangkalan tipe-tipe fungsional (there’s no difference between deep and shallow copying here), sehingganya pemanggilan (calling `clone`) _clone_ pastinya tidak bakal melahirkan dampak perbedaan kinerja apa-apa di rentangan fungsionalitas lazimnya sebuah paramater di salinan ringan (usual shallow copying), alhasil wujud parameter rupa fungsional tipe rentang ke (we can leave it out) ya kita singkirkan tak usah (leave it out).

Bahasa kodingan komputasi per-rancangan dan rakitan (_Rust has a special annotation called the `Copy` trait that we can place on types that are stored on the stack_) men-supplai wujud parameter komponen anotasi pengenalan wujud unik tipe rupa bernama _Copy trait_ (ciri tipe turunan bentuk / ciri `Copy`) di parameter komponen wujud data mana yang programernya dapat menyematkannya ke barisan di ragam fungsional rentangan tipe di rentangan tataan pada `types` (tipe-tipe) yang letak bersarang parameternya ini mendiami sarang memori dari wujud jajaran paramater bertipe bentuk wujud *stack*, persis layaknya kelompok di bilangan-bilangan (integers) paramater tipe wujud rentangan di pangkalan perawakan angka ini _(as integers are)_—dan rupa-rupa di parameternya _(we’ll talk more about traits in Chapter 10)_. Kalau-kalau sebentuk rupa rentangan di paramater elemen pada (If a type implements the `Copy` trait) tipe mematuhi lantas mempraktekkan / wujud operasionalnya dari `Copy` trait, jenis-jenis rupa di wujud entitas dari parameter komponen variabel (variables) dari yang mencatut dan juga memanfaatkan di paramater pangkalan fungsinya ini sungguh tidak (do not move) mendatangkan perawakan pemindahan rentangan atau ber-tipe (move), ya justru malahan di parameternya disalin sepele mudah tanpa pusing _(but rather are trivially copied)_, lantas dari rentang ini ya rupa-rupa (making them still valid after assignment to another variable) hal hasil komponen peruntukannya itu kokoh bertahan di jangkauan fungsional parameternya masih wujud (_still valid_) sesudah pendelegasian komponen tataan (assignment) menuju rupa elemen rupa di tipe paramater lain di ragam ranahnya (_to another variable_).

Rust tidak (_Rust won’t let us annotate a type with `Copy` if the type, or any of its parts, has implemented the `Drop` trait_) bakalan men-sahkan langkah pendelegasian dari penamaan (annotate) sebuah bentuk di rentang rupa bertipe tipe ke tataan dari (_Copy_) andaikata tipe bersangkutan ini (_if the type_), bahkan atau tipe yang (_or any of its parts_), lantas dari rentangan rupa ini mengimplementasikan parameter rentang rupa dari ciri (_implemented the Drop trait_). (If the type needs something special to happen when the value goes out of scope and we add the `Copy` annotation to that type, we’ll get a compile-time error). Jika kita tipe (needs something special to happen) lantas nilainya lenyap (goes out of scope) lalu kita paksa nambah _Copy_, pastinya lapor (_compile-time error_) dilesatkan. Agar mahir menyisipkan wujud dari anotasi _Copy_ ke tipe rupa mu dalam mewujudkan trait-nya (To learn about how to add the `Copy` annotation to your type to implement the trait), simak materi rentang di ("Derivable Traits" in Appendix C).

Dengan itu lantas (_So, what types implement the `Copy` trait?_) variasi mana pada (types implement the Copy trait?) Koder dengan leluasanya menyingkap paramater (_You can check the documentation for the given type to be sure_), melainkan selaku rupa wujud (_but as a general rule_), sekumpulan rentang tatanan rupa wujud komponen nilai (any group of simple scalar values can implement `Copy`), lantas sama sekali hampa (_and nothing that requires allocation or is some form of resource can implement `Copy`_). Rentang di (_Here are some of the types that implement `Copy`_):

- Ber-segala tipe rentang pada (All the integer types, such as `u32`).
- Tipe bentuk ke rupa jenis varian rupa dari wujud _Boolean_, bertipe komponen `bool`, beserta nilai dari isian rupa komponen (_values_) parameter ke wujud tipe yakni berupa varian `true` plus parameter `false`.
- Kelompok pada rupa ber-_floating-point_ parameter tataan rentang tipenya tipe di rupa dari (_types, such as `f64`_).
- Model tipe komponen penampungan pangkalan ke rupa abjad atau wujud ber-abjad parameter dari _character_ tipe rentang komponen dari (`char`).
- Tuples, jikalau kesemua paramater di dalamnya ini wujud (_if they only contain types that also implement `Copy`_). Model misal tipe rentangan dari, (For example, `(i32, i32)` implements `Copy`), ya tapi dari parameter tipe rupa (but `(i32, String)` does not).

### Kepemilikan (Ownership) dan Fungsi

Dinamika dan fungsional sistem pengerjaan dalam proses meng-oper sebuah wujud ke dalam suatu rupa bentuk di `function` begitu (The mechanics of passing a value to a function are similar to those when assigning a value to a variable). Meng-oper sebuah (`Passing a variable to a function will move or copy, just as assignment does`). (Listing 4-3 has an example with some annotations showing where variables go into and out of scope).

<Listing number="4-3" file-name="src/main.rs" caption="Rentang di `Functions` berpadu *ownership* serta anotasi dari ranah komponen (*scope annotated*)">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-03/src/main.rs}}
```

</Listing>

Apabila koder mencoba bereksperimen guna menjajal peng-konsumsian dari (If we tried to use s after the call to `takes_ownership`), Rust lekas melesatkan lapor kesalahan (_compile-time error_). Tameng pada wujud pelindungan parameternya (_These static checks protect us from mistakes_). Jajallah mensisipkan (_Try adding code to `main` that uses `s` and `x` to see where you can use them and where the ownership rules prevent you from doing so_).

### Nilai Kembalian dan Cakupan (Return Values and Scope)

Meng-oper kembalikan wujud rupa nilai dari komponen pun leluasa di rupa (Returning values can also transfer ownership). Listing 4-4 menguak wujud ilustratif percontoh dari rentangan tipe rupa bentuk suatu pangkalan (function) pangkalan ini beraksi dan memantulkan (returns) poin wujud rupa `value`, dipadankan di parameter bentuk (with similar annotations as those in Listing 4-3).

<Listing number="4-4" file-name="src/main.rs" caption="Mendepak tipe perawakan *ownership* kepada *return values*">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-04/src/main.rs}}
```

</Listing>

Dinamika pengoperasian rentangan atas *ownership* milik sebidang wujud tipe komponen di (_variable_) senantiasa mengekori parameter sistem tatanan rupa rute baku ini selalu saja (_follows the same pattern every time_): Penugasan pada peng-isian (`Assigning a value to another variable moves it`). (When a variable that includes data on the heap goes out of scope, the value will be cleaned up by `drop` unless ownership of the data has been moved to another variable).

Biarpun jajaran (While this works), rentangan di parameter rupa (taking ownership and then returning ownership with every function is a bit tedious). Menggantung rentangan ini seumpama (What if we want to let a function use a value but not take ownership?) Betul-betul (It’s quite annoying that anything we pass in also needs to be passed back if we want to use it again, in addition to any data resulting from the body of the function that we might want to return as well).

Rust menyanggupi untuk tipe di (*Rust does let us return multiple values using a tuple, as shown in Listing 4-5*).

<Listing number="4-5" file-name="src/main.rs" caption="Mengoper balikkan paramater dari *ownership* ke rupa rentangan `parameters`">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-05/src/main.rs}}
```

</Listing>

Namun ya wujud di (But this is too much ceremony and a lot of work for a concept that should be common). Syukurnya parameter ke kita (Luckily for us, Rust has a feature for using a value without transferring ownership: references).

[data-types]: ch03-02-data-types.html#data-types
[ch8]: ch08-02-strings.html
[traits]: ch10-02-traits.html
[derivable-traits]: appendix-03-derivable-traits.html
[methods]: ch05-03-method-syntax.html#methods
[paths-module-tree]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html

{{#quiz quizzes/ch04-01-ownership-sec1-stackheap.toml}}

{{#quiz quizzes/ch04-01-ownership-sec2-moves.toml}}

