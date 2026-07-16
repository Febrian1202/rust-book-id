## Variabel dan Mutabilitas (Variables and Mutability)

Sesuai dari yang dijelaskan pada bab sebelumnya dalam bagian ["Menyimpan Nilai dengan
Variabel"][storing-values-with-variables]<!-- ignore -->, secara *default* (bawaannya),
sebuah variabel tidak dapat diubah (immutable). Hal ini merupakan salah satu pertolongan Rust yang disuguhkan kepadamu demi menjaga perancangan kodemu dan memastikan kodenya memanfaatkan fitur keamanan (safety) serta kelancaran pemrosesan bersama (*concurrency*) di saat yang bersamaan, seperti yang ditawarkannya. Kendati demikian, Anda masih memiliki opsi agar variabel-variabel tersebut dapat diubah (*mutable*).
Mari bersama menelusuri bagaimana dan juga tentang berbagai musabab dari Rust mendorong Anda membuat kode bernilai tidak dapat berubah dan apa alasannya ketika mengharuskan opsi mengabaikannya (*opt out*) diambil.

Pada saat suatu *variabel* tidak bisa berubah (*immutable*), maka ketika suatu nilai telah diikat (*bound*) pada namanya, Anda tidak dapat mengubah nilai tersebut. Untuk mengilustrasikannya, mari buat direktori baru bernama _variables_ di dalam folder _projects_ dengan perintah kode sintaks `cargo new variables`.

Maka setelah usai, buka direktori _variables_ terkinimu, klik lantas buka berkas _src/main.rs_ dan gantikan kode Anda di dalamnya dengan kode di bawah ini. Walau bagaimanapun ia belum akan (won't) dikompilasikan:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-01-variables-are-immutable/src/main.rs}}
```

Simpan file lalu coba mengeksekusinya dengan `cargo run`. Barangkali bakal muncul serangkaian pesan peringatan galat/masalah (_error_) mengenai kekeliruan perihal nilai tak berubah (immutability), mirip dengan pesan kesalahan yang ditunjukkan di sini:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-01-variables-are-immutable/output.txt}}
```

Pesan error ini menunjukkan hal bagaimana *compiler* membantu di dalam menemukan galat/error yang terdapat dalam kodingan. Kehadiran `Compiler errors` kerap sangat menjengkelkan, namun pada dasarnya itu merupakan pertanda bahwasanya perancangan kodemu ini masih belum bekerja dengan perlindungan sesuai kehendak semestinya. Kehadiran error itu sendiri bukanlah indikasi kamu bukan seorang pemrogram (*programmer*) yang mumpuni! Para pengembang Rust berpengalaman pun masih tetap mendapatkan teguran kesalahan *compiler* secara rutin.

Anda menerima pesan peringatan *error* berbunyi (``cannot assign twice to immutable variable `x` ``) lantaran kamu menjajal dan berusaha mendelegasikan pendaftaran entitas nomor/nilai (assignment) pada posisi urutan yang kedua setelah sebelumnya variabel di urutan pertama (yang tak dapat diganti/immutable) telah dipatenkan menjadi variabel bernama `x`.

Hal tersebut esensial dilakukan demi menangkap kesalahan waktu kompilasi (*compile-time*) manakala kita berniat merombak nilai dari variabel (*immutable*) di saat proses kodingan, hal seperti ini sangat ditakutkan melahirkan cacat celaka di program yang tak diharapkan/bugs. Jikalau suatu baris kode program dieksekusi dengan jaminan pada anggapannya jika nomornya itu tak akan beranjak dari nilainya (`that a value will never change`), namun kode lain malah mendadak mengubah nilainya ini, sangatlah mungkin kelak pada bagian depan dari fungsi (*code*) tadi itu lantas gagal dalam melakukan eksekusi tugasnya semula, sesuai dengan yang semestinya dikerjakan. Pemicu utama di dalam celah masalah cacat program *(bug)* semacam inilah acapkali sangat membuat pusing melacak dan mengendus kebenarannya, apalagi saat komponen skrip *(code)* selanjutnya itu sering hanya kadang-kadang (*sometimes*) merubah bentuk nilainya! Kompilator Rust berjanji bahwa jika *programmer* memastikan sebuah variabel bernilai tidak bisa diganti (*immutable*), maka *Rust* memastikan kondisinya untuk menjaganya *(it really won’t change)*, lantas Anda tak terlampau mesti melotot mengawal tiap-tiap entitas *data* ini dari pengamatan matamu secara terpisah. Oleh karenanya penulisan baris kodenya lantas jauh lebih gampang untuk dipahami.

Kerap kali opsi untuk mengubah nilai *(mutability)* sangat bermanfaat dalam menuliskan kode sehingga membuatnya berjalan secara cepat, mudah dan hemat (can make code more convenient to write). Biarpun variabel secara *default* sudah dipatenkan *(immutable)* nilainya, *programmer* masih memegang izin penuh mengubah nilainya tersebut dengan mencantumkan awalan `mut` persis di depan (*in front of*) dari entitas nama variabel tersebut layaknya pendemonstrasiannya di [Bab 2][storing-values-with-variables]<!-- ignore -->. Penambahan keterangan `mut` secara spesifik, mengutarakan wujud intensi dari *(conveys intent)* sang pembuat *(programmer)* bagi para pembaca atau pengembang kedepannya demi melambangkan adanya pertanda bahwa nilai variabel akan senantiasa diubah (*will be changing this variable’s value*).

Untuk memperjelas ini *(For example)*, cobalah merombak isi _src/main.rs_ dengan baris seperti ini:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-02-adding-mut/src/main.rs}}
```

Ketika programnya dieksekusi dengan `cargo run` lantas akan didapatlah hasil kompilasi:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-02-adding-mut/output.txt}}
```

Karena baris fungsi *mut* sebelumnya disertakan ke barisan kodingannya, maka modifikasi muatan pada entitas nama elemen `x` *(from)* `5` jadi `6` kini resmi diizinkan dan berjalan tanpa rintangan! Ujungnya, pilihan keputusan apakah mutabilitas (*mutability*) pantas atau cocok tidaknya diaplikasikan (*deciding whether to use mutability or not is up to you*) ini kembali kepada keputusanmu dan seberapa wajar kejelasan serta masuk akalnya *situasi dan persoalan yang Anda temui*.

<!-- Old headings. Do not remove or links may break. -->
<a id="constants"></a>

### Mendeklarasikan Konstanta (Constants)

Sama seperti variabel *immutable* (tidak dapat diubah), *konstanta (constants)* merupakan nilai-nilai data yang dikaitkan menjadi sebuah penamaan entitas (bound to a name) dan tidak dapat berubah (*not allowed to change*), biarpun demikian masih terdapat sejumlah perbedaan di antara *constants* dengan variabel pada umumnya (*variables*).

Pertama, Anda tidak boleh (*not allowed*) memadukan perintah fungsi *mut* dengan konstanta (*constants*). Karakteristik entitas *Constants* tidak hanya secara standar (*by default*) selalu mutlak alias (*immutable*)—konstanta mutlak kekal abadi selamanya. Pendelegasian (*declare constants*) komponen *constants* wajib mendayagunakan fungsi sintaks *const* (*using the const keyword*) dan bukannya *let*, seiring itu pemandatan perihal tipe (*type*) data tersebut semestinya (wajib) disematkan (*must be annotated*). Penjabaran beragam tipe, serta keterangan terkaitnya bakal (*We’ll cover*) dibahas pada panduan berikutnya di bab ("Tipe Data")[data-types]<!-- ignore -->, makanya gak usah tegang merisaukan seluk beluk spesifik dari hal rincian kini (*so don’t worry about the details right now*). Garis bawahi bahwasanya inisialisasi tipe *(annotate the type)* adalah kewajiban yang selalu mesti dipenuhi.

*Constants* dapat di-deklarasikan (*Constants can be declared*) bebas dan dapat ditempatkan dalam jangkuan (scope) maupun rupa apa saja, mencakup area paling meluas (global), di mana dari wujud nilainya bakal lebih dapat dieksplor sedemikian sehingga memperluas daya jangkau operasional (which makes them useful for values that many parts of code need to know about).

Batas-batas ketidaksamaannya (The last difference) yang final, elemen dari konstanta (constants) hanya dapat dideklarasikan (may be set only to a) menjadi ungkapan statis, bukannya sebagai nilai kembalian atau balikan yang semata dihasilkan dari suatu wujud pengoperasian komputasi (*not the result of a value that could only be computed at runtime*).

Inilah sampel deklarasi sebuah penugasan *constant*:

```rust
const THREE_HOURS_IN_SECONDS: u32 = 60 * 60 * 3;
```

Konstanta tersebut dinamai (The constant’s name is) `THREE_HOURS_IN_SECONDS`, beserta poin bilangan nilainya disetel sebagai hasil perhitungan atau perkalian dari 60 (yaitu waktu dalam satuan menit), kemudian (by 60) dan terakhir oleh 3 (by 3), sehingga kesemuanya akan memunculkan rentang masa yang bakal dijumlahkan (hours we want to count in this program). Bentuk konvensi penulisan nama atau gaya penamaan dari *constant* ala Rust mensyaratkan penulisannya (*Rust’s naming convention for constants*) berupa semua alfabet diketik dengan bentuk *huruf besar* (KAPITAL) beserta dibumbuhi penyisipan (setrip bawah/*underscore*) tepat untuk tiap spasinya (between words). Compiler secara alami diberkahi fitur untuk mendeteksi wujud dari berbagai deret perhitungan dalam skala minimal sedari ia melangsungkan fungsi pembacaan data, inilah yang menyebabkan programer beruntung sanggup leluasa membubuhkan nilai dalam perhitungan tertentu *(which lets us choose to write out this value)* secara langsung agar gampang untuk diamati maknanya *(in a way that’s easier to understand and verify)* daripada memaksa penyetingan yang secara *hardcoding* mencantumkan poin 10.800 tanpa adanya penjabaran. Silakan telusuri laman bahasan mengenai bentuk per-evaluasian nilai konstan di dalam panduan ["Rust Reference"][const-eval] buat meninjau rincian yang mana dan peruntukkan komputasi matematika semacam apalagi saja operasional-nya (operations) saat meraciknya.

Nilai komponen entitas bernama _constant_ akan terus hidup (*are valid*) selagi dari suatu rupa koding aplikasi program ini berlangsung dan aktif (for the entire time a program runs) pada suatu cakupannya (within the scope). Manfaat inilah mengantarkan fungsi *constants* beroperasi luar biasa *(useful)* untuk menjangkau sebaran informasi penting yang mencakup hampir dari penjuru (for values in your application domain that multiple parts) program tersebut (of the program might need to know about), sebut saja misalnya skor batas maksimal (*maximum number of points*) per poin untuk (*any player*) pada sebuah turnamen (of a game is allowed to earn) maupun tetapan nilai mutlak dalam waktu melintas-cahaya (*the speed of light*).

Trik pemberian komponen *variable* dengan rupa yang permanen (*Naming hardcoded*) ke wujud entitas konstanta lumayan sangat diandalkan bagi yang memerlukan informasi pesan bermakna (*conveying the meaning of that value to*) di dalam penyusunan programnya terhadap si (*future maintainers*) ahli kode pengembang kedepannya demi modifikasi *(code)*. Terlebih lagi, pendekatan sedemikian membantunya menempatkan cukup *satu area data* rujukan *(have only one place in your code)* dari berbagai posisi apabila dalam saat kelak, nilai statis di bagiannya diubah dan disesuaikan lagi (that you would need to change if the hardcoded value needed to be updated in the future).

### Shadowing (Pembayangan)

Seperti yang telah Anda lihat dalam (As you saw in the) *tutorial* permainan menebak angka di [Bab 2][comparing-the-guess-to-the-secret-number]<!-- ignore -->, Anda dapat mendeklarasikan variabel (you can declare a new variable) baru dengan penamaan (*with the same name as a*) yang sama persis terhadap variabel pada rujukan pendahulunya (previous variable). Istilah di para pecandu koding Rust (Rustaceans) merujuk ini dari kalimat yakni entitas komponen paling pertama / awal (the first variable is) seolah *dibayangi* (_shadowed_) oleh variabel pelanjutnya (by the second), dengan pengertian yakni kemunculan dari rupa nilai milik variabel kedua merupakan bentuk nilai yang *(which means that the second variable is what)* diamati (the compiler will see) kompilator sembari (when) penggunanya mempergunakan namanya (*you use the name of the variable*). Akibatnya, komponen entitas pada variabel pelanjutnya *(In effect, the second variable)* ini mampu menutupi (overshadows the first), merampas seluruh pendelegasian identitas namanya (*taking any uses of the variable name*) dan mengalokasikannya buat variabel miliknya hingga saat rupa lingkungan per-kodingan atau (*scope*) itu berkesudahan (ends) ataupun ia akan secara bergiliran *dibayangi* lagi (*shadowed*). Kita dimampukan membentuk sebuah *shadowing* (We can shadow a) ke sebuah elemen (*variable*) melalui pamakaian penamaan entitas komponen secara persis *(by using the same variable’s name*) lantas me-nulis kembali (and repeating the) rupa penggunaan tipe awal inisialisasi menggunakan (*use of the*) `let` seperti contoh ke rupa yang ditunjukkan ini (as follows):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-03-shadowing/src/main.rs}}
```

Program ini (This program) secara nyata mengikat *(binds)* variabel `x` ke besaran isi dengan angka berupa `5`. Selanjutnya, dicetuskan entitas data variabel *(Then, it creates a new variable)* anyar untuk unsur atribut `x` dengan mengalokasikan penjabaran fungsi (*by repeating*) `let x =`, yakni merangkul nilai orisinal variabel lamanya yang dicampurkan dari operasi matematika pertambahan *(taking the original value and adding)* `1`, berimbas dengan bergantinya wujud dari angka milik (*so that the value of*) komponen nilai `x` bertransformasi menuju rupa entitas *data* berupa (`6`). Kemudian di ranah tahapan lingkungan per-variabel-an yang menyarang ke bagian komponen bersinggungan di sebelah dalam *(Then, within an inner scope)* (dipertemukan serta ditaruh dari dalam tanda kurung kurawal/ *created with the curly brackets*), deklarasi penomoran inisialisasi pada tipe data dari barisan ketiga elemen (the third `let` statement) kembali me-_shadow_ atribut `x` (also shadows `x`) dan menimbulkan atau menghasilkan atribut komponen bari baru lho (*and creates a new variable*), mengalikan komponen (*multiplying the previous value*) aslinya lewat (*by*) perbandingan *`2`*, menghadiahi besaran ke (*to give*) wujud elemen angka buat variabel `x` (*a value of*) berkapasitas (*12*). Saat cakupan lingkungannya telah terselesaikan pengerjaannya (*When that scope is over*), pengerjaan *shadowing* lantas kelar seiring dengan kembalinya `x` (*returns to being*) pada status entitas dari (`6`). 

Maka program ini setelah dijalankan bakal munculnya besaran data output seperti ini:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-03-shadowing/output.txt}}
```

_Shadowing_ berbeda dari *(is different from marking a variable as)* menjadikan variabel dari berstatus *mut* karena jika kita alih-alih me-modifikasi, mencoba menambalkan data *(we’ll get a compile-time error if we accidentally try to reassign)* ke tipe unsur tanpa mempergunakan inisialisasi lewat perintah *(without using the)* tipe data `let`, maka bakal dipastikan bakal gagal karena dicegah secara langsung saat *kompilasi programnya (compile-time error)*. Memaksimalkan inisialisasi `let` (By using `let`), sanggup kita eksekusi pengerjaan fungsi transformasi tertentu buat mengubah (we can perform a few transformations on a value) satu ke bentuk nilai angka variabel (but have the variable be immutable after) lantas mengubah wujud perihal nilainya lagi jadi terkunci (tak terbantahkan) selepas ragam transformasinya usai (*completed*).

Sisi titik perbedaan lanjutan dalam rujukan antara fitur tipe pemanfaatan pada inisialisasi *mut* beserta sifat wujud (The other difference between `mut` and) _shadowing_ karena bahwasanya selagi *(is that because)* pengerjaan dan penerapannya memproduksi secara jelas (we’re effectively creating) komponen perwajahan baru bagi inisiasi fungsi pemanggil yang sama (*a new variable*) sesaat sesudah menyematkan dan menyinggungnya dengan (when we use the) bentuk data parameter di inisialisasi `let` (keyword again), programmer memegang kemudahan leluasa berakselerasi dan menukarkan *(we can change the type of the value but reuse the same name)* ke berbagai bentuk rupa (misal huruf/teks kepada angka) ke sebuah variabel tanpa me-replace-nya dengan nama elemen *(variable)* lain! Secara sederhana (For example), apabila terdapat applikasi perwajahan ke penonton (say our program) dan mengharuskan interaksi peminta masukan dalam pemakaian baris kosong yang ia ketik (*asks a user to show how many spaces they want between some text by inputting space characters, and then we want to store that input as a number*):

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-04-shadowing-can-change-types/src/main.rs:here}}
```

Penamaan pertama (*The first*) yang ada pada variabel `spaces` *(spaces variable)* wujudnya ialah variabel serantaian abjad atau `string`, seraya komponen variabel atribut kedua (*the second*) merupakan angka *(spaces variable is a number type)*. Secara konkrit dengan fungsi *(Shadowing thus spares us from having to)* tipe *shadowing* *(come up with different names)* membuat kamu selamat dari mencari cari serta menyusun daftar sebutan (berbeda beda) untuk tiap *(such as `spaces_str` and `spaces_num`)* komponennya; kamu sebaliknya bebas dengan memakai tipe sederhana lantas merakit ke penamaan sebutan elemen yang bersangkutan *(instead, we can reuse the simpler spaces name)* semata-mata (*spaces*). Walau sebaliknya seumpamanya metode penggantiannya menggunakan *mut* *(However, if we try to use `mut` for this, as shown here, we’ll get a compile-time error)*, alih-alih terperoleh keberhasilan malah berhadapan akan adanya sebuah galat (*error*) di saat peng-kompilasi-an:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-05-mut-cant-change-types/src/main.rs:here}}
```

Peringatan galat ini akan dengan cepat muncul (*The error says*) dan membentak bilamana perumus atau si pemrogram nekat merombak maupun *mem-mutasi* wujud maupun *type* *(we’re not allowed to mutate a variable’s type)* ke sebuah nilai yang di-referensikan:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-05-mut-cant-change-types/output.txt}}
```

Mumpung kita di ranah penjajakan bagaimana sebuah fungsi berkarakter layaknya entitas komponen (*Now that we’ve explored how variables work*), ada sangat banyak ragam jenis komponen yang menaungi tiap spesifik variabelnya untuk dibongkar, lalu mari mengeksplor di barisan jenis variabel tipe data (*let’s look at more data types they can have*).

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[data-types]: ch03-02-data-types.html#data-types
[storing-values-with-variables]: ch02-00-guessing-game-tutorial.html#storing-values-with-variables
[const-eval]: ../reference/const_eval.html


{{#quiz quizzes/ch03-01-variables-and-mutability-sec1-variables.toml}}

{{#quiz quizzes/ch03-01-variables-and-mutability-sec2-constants.toml}}

{{#quiz quizzes/ch03-01-variables-and-mutability-sec3-shadowing.toml}}

