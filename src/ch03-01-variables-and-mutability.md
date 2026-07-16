## Variabel dan Mutabilitas (Variables and Mutability)

Sesuai dari yang dijelaskan (As mentioned) pada bab sebelumnya (in the) ["Menyimpan Nilai dengan
Variabel (Storing Values with Variables)"][storing-values-with-variables]<!-- ignore -->, secara kondisi default (bawaannya),
sebuah (variables) variabel pada umumnya memiliki kepastian tak terganti (immutable). Peringatan sekaligus pertanda rujukan anjuran dan dorongan ini lho salah sebuah pertolongan Rust yang disuguhkan kepadamu demi menjaga serta menciptakan perancangan kode programmu sehingga merangkul manfaat perlindungan maksimal yang (in a way that takes advantage of the safety and) kemudahan akan fungsi *concurrency* di mana Rust hadirkan hal tersebut (easy concurrency that Rust offers). Pun kendati demikian (However, you still have the option to make your variables mutable), wewenang dan kuasa kamu itu masih ada jika hendak memberi perintah yang dapat diganti / dirombak (*mutable*) terhadap tiap variabel.
Mari bersama menelusuri bagaimana dan juga tentang berbagai musabab dari Rust terus mendorong anjurannya yang mendoktrinmu (Rust encourages you to) menuju keterikatan atau ketetapan kekal sebuah data variabel dan alasan di kala kapan saja yang mengharuskan pilihan pengabaian tersebut diambil / dipilih (*opt out*).

Pada saat suatu perihal (When a) wujud dari `variable` tak bisa dimutasi / beralih (*immutable*), ketika angka / (once a value) entitas data tersebut telah ditalikan (bound) menjadi penamaan nama entitas kodingan tersebut, pastinya tak akan ada (you can’t change) pertukaran pergantian pada nilai aslinya itu. Supaya mencerahkannya (To illustrate this), mari buat wujud sebuah contoh baru untuk (*project*) direktori _variables_ di dalam (*in*) ruang sarang map dari _projects_ memanfaatkan baris eksekusi ketikan sintaks kode `cargo new variables`.

Maka setelah usai, buka direktori (*directory*) _variables_ terkinimu, klik lantas buka berkas _src/main.rs_ lantas silakan ganti / tempel (*replace*) kodenya beserta tumpukan perintah ini (with the following code), meskipun secara faktanya ia masih tak akan (which won’t) dikompilasikan (compile) untuk kini:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-01-variables-are-immutable/src/main.rs}}
```

Rekam data lantas coba eksekusinya dengan (Save and run the program using) sintaks `cargo run`. Barangkali bakal hadir serangkai tulisan laporan berupa (_error_) galat / masalah mengenai (regarding an) larangan *immutability* (sebuah kondisi tidak bisa mutasi / diganti), sama persis seperti yang divisualisasikan dari output laporan berikut ini:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-01-variables-are-immutable/output.txt}}
```

Sekuen sampel inilah wujud cerminan dari kompilator yang mendongkrak pengidentifikasian kesalahan pada jajaran kodinganmu. Rintangan dari `Compiler errors` kerap sangat bikin jengkel, tetapi pada dasarnya itu merupakan pelindung dan pertanda sejati jikalau (*only mean your*) lajur dari rangkaian rancangan kodingan punyamu belumlah seutuhnya terlindungi guna berbuat sesuka kehendak (isn’t safely doing what you want it to do yet); tak dimaknakan dari wujud kegagalan kamu bukan seniman (they do _not_ mean that you’re not a) pemrograman yang handal / cakap (good programmer)! Programer Rust veteran (Experienced Rustaceans) yang ahli sekalipun secara reguler tetap sering (still) kena tegur laporan galat dari (get compiler errors).

Dari sekian informasi laporan yang Anda jumpai pada kalimat error di tulisan baris di komputer bahwasanya dilarang menyematkan lagi dua pengisian (``cannot assign twice to immutable variable `x` ``) lantaran kamu menjajal (because you tried to assign a) pendaftaran pada posisi / urutan nilai untuk yang kedua atas suatu entitas tetap dari (to the immutable) varabel bernama `x`.

Ini esensial supaya tak ketinggalan momen di kala menangkap temuan dari (`compile-time`) saat fase kompilasi karena disaat itulah segala rupa (when we attempt to) jajalan atau manuver perombakan perubahan wujud terhadap entitas kekal permanen lantas menimbulkan kejadian-kejadian fatal rentan rusak, dari sanalah (because this very situation can lead to bugs). Jikalau dari bagian blok di sisi program (*If one part of our code operates*) dikerjakan dan bertugas menurut acuan landasan patokan tak tertukar dan bakal stabil untuk selamanya pada data / nilainya (`that a value will never change`) lantas ada modul baris sebelahnya mendadak mengutak-atik isian variabel komponen ini, sangatlah mungkin kelak pada bagian depan sisi blok pertamanya gagal memenuhi panggilan target awal (won’t do what it was designed to do). Pemicu-pemicu bug rentan tipe-tipe seperti (The cause of this kind of bug can be) beginilah kerapnya amat bikin sakit kepala untuk diendus ditelusuri keberadaannya dan pelacakannya ketika sudah lama terjadi (after the fact), paling utamanya lagi tak kala ada blok modul di sampingnya lagi malah terkadang usil (`when the second piece of code changes the value only sometimes`). Pemeriksaan mesin pada pengerjaannya oleh (*The Rust compiler*) berjanji di saat dari programmer (guarantees that when you state) mengatakan suatu isi takkan beranjak dari asalnya, ya pastinya benar tak diubah (`it really won’t change`), hasil bagusnya programmer (so you don’t) tak terlampau mesti melotot mengawal tiap-tiap datanya dari matamu secara terpisah (have to keep track of it yourself). Hasil baik dari jajaran rancangan di dalamnya lantas lebih asyik dieksplorasi beserta dengan ditelaah pemahamannya (Your code is thus easier to reason through).

Kerapkali dari perombakan ke-bisa mutasi (`But mutability`) lumayan mempermudah kelancaran lantas juga mengefisiensikan (can make code more convenient to write). Biarpun (Although) elemen penyusun data bawaannya (variables) sudah tak tergantikan bentuk nilainya, sang koder memegang izin penuh membuatnya berubah ubah meminjam kata awalan `mut` tepat (in front of) sebelumnya / nama variabel tersebut layaknya yang didemonstrasikan di materi kepingan ([Chapter 2][storing-values-with-variables]<!-- ignore -->). Pemberian nama dengan menaruh `mut` berbarengan menyiratkan hasrat dan intensi pemberitahuan ke (also conveys intent to) bagi kalangan pembaca ke depan nantinya karena ia melambangkan akan adanya pertanda (by indicating) terhadap dari suatu bentuk data / (*variable*) bisa bakal dikerjai lagi (other parts of the code will be changing this variable’s value).

Perumpamaan sampel (For example), cobalah rubah _src/main.rs_ agar menyerupai:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-02-adding-mut/src/main.rs}}
```

Ketika program dijalankan, lantas didapatilah:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-02-adding-mut/output.txt}}
```

Aksi penggantian muatan (We’re allowed to change the value bound to) dari entitas `x` bermula `5` jadi `6` kini resmi dihalalkan dan lolos pasalnya telah diselipkan `mut` sebelum nama penamaannya. Ujung-ujungnya keputusan (Ultimately, deciding whether to) apakah mutabilitas pantas diterapkan atau (use mutability or not is up to you and) tidak berpulang di angan dan nuranimu tergantung apa yang (depends on what you think is) dirasa condong logis dan gamblang dari kacamata persoalannya di saat / kondisi itu (clearest in that particular situation).

<!-- Old headings. Do not remove or links may break. -->
<a id="constants"></a>

### Mendeklarasikan Konstanta (Constants)

Serupa halnya sejalan wujud perumpamaan atas elemen-elemen variabel tidak dapat diganggu gugat (`immutable`), perwajahan entitas semacam itu dikenal dinamakan wujud (_constants_ / konstanta), yakni merupakan unsur poin data-data bilangan ataupun deretan tulisan yang dikaitkan menjadi satu penamaan di dalamnya (are values that are bound to a name and are not allowed to change), biar begitu masih terdapat serangkaian (but there are a few) poin-poin yang tak mirip (differences) pada wujud komponen (`constants`) berpadu rupa-rupa (`variables`).

Di pembuka (First,), dilarang menyatukan / memadukan _mut_ bareng (with) parameter dari _constants_. Penilaian rupa (*Constants*) bukan cuma tak bisa diputar balik di perawakan standarnya (by default)—konstanta mutlak kekal abadi. Pendeklarasian komponen tipe (`constants`) memakai imbuhan sematan (*using the*) berupa sandi penyemat tipe (`const keyword`) tidak mendayagunakan sandi tipe pada wujud `let`, seiring pula pemandatan deklarasi kebentuk tipenya / *type of the value* juga harus disematkan (must be annotated). Perkara ragam jenis bentuk macam dari ini serta rupa-rupa penjelasan kelak bakalan (We’ll cover) ada pada lembar penjabaran bab sisipan sesudah topik kini (in the next section) yaitu, ["Tipe Data (Data Types)"][data-types]<!-- ignore -->, makanya gak usah tegang merisaukan seluk beluk spesifik dari hal rincian kini (so don’t worry about the details right now). Garisbawahinya yakni pemandatan / inisial deklarasi pengikatan ke (you must always) di dalam pengenal bentuk jenis spesifik (annotate the type) mutlak dituruti tak bersyarat.

Deklarasi konstanta (Constants can be declared) diperkenankan merambah ke area-area penjuru ranah perlakuan apapun (in any scope), bahkan ke jangkauan lingkup ranah umum (including the global scope), dengan perihal inilah keberadaan fungsinya dinilai mumpuni terhadap poin-poin khusus data yang disukai pelbagai rentetan kode (which makes them useful for values that many parts of code need to know about).

Batas-batas ketidaksamaannya (The last difference) yang final, elemen dari konstanta (`constants`) sejatinya diharuskan (may be set only to a) dipasangkan secara *constant expression*, makanya sangat berbalik ke perlakuan nilai bentuk data (not the result of a value) jika yang di (that could) dapati semisal pemrosesan data (only be computed) di sisi eksekusi berjalan (at runtime).

Tersaji contoh penerapan pendeklarasian suatu *constant* (konstanta):

```rust
const THREE_HOURS_IN_SECONDS: u32 = 60 * 60 * 3;
```

Pengenal / ID panggil dari elemen itu (The constant’s name is) adalah `THREE_HOURS_IN_SECONDS`, beserta poin bilangan nilainya disetel / dijabarkan sebagai pengalian (`result of multiplying`) 60 (yaitu detik waktu ke hitungan pada waktu sememenit) dari 60 (yaitu kalkulasi bentuk waktu per-hitungan 1 jamnya) terus (by 3) ketiganya lalu di padukan yaitu waktu lamanya (the number of hours we want to count in this program). Bentuk konvensi penamaan konstanta milik (Rust’s naming convention for constants) menggunakan kaidah standar dari bentuk keseluruhan abjadnya berkarakter KAPITAL besar disertai penaruhan sisipan setrip bagian (_underscore_) sela-selanya (between words). Di kubu kompilator (The compiler is) difasilitasi akan ketrampilan (able to) melahap perlakuan sekumpulan dari penghitungan spesifik matematis disaat rupa awal dikerjakannya (evaluate a limited set of operations at compile time), sehingga dengannya programer beruntung sanggup leluasa membubuhkan nilai bentuk (which lets us choose to write out this value) model ke tataan sedemikian sehingga memperbanyak kemudahan telaahnya sekaligus verifikasi atas nilainya (in a way that’s easier to understand and verify), daripada memaksa penunjukan bilangan langsung jadi ke variabel entitas (rather than setting this constant to the value) sejumlah angka tersebut di (10,800). Monggo di lihat lembaran bahasan [Panduan Referensi bagi Rust perihal penjabaran pengevaluasian perihal *constant*][const-eval] dari hal info yang teramat mempermudah demi rujukan (for more information on what) perintah-perintah apa saja lagi (operations can be used when declaring constants).

Elemen entitas bernama parameter _constant_ senantiasa (are valid for the) hadir utuh sembari rupa eksekusi per-kodingan bekerja (entire time a program runs), sejalan sesuai lingkupan cakupannya dari semenjak rupa-rupa itu diperkenalkan pertamakali (within the scope in which they were declared). Model wujud unik beginilah mendaratkan fungsinya sehingga dinilai ampuh dan pantas digunakan pada nilai parameter (This property makes constants useful for values in) cakupan bagian di applikasinya sehingga (your application domain that) lebih memampukan serangkaian banyak (multiple parts) unsur di mesin supaya gampang mengenalinya secara menyeluruh (of the program might need to know about), ambil saja seperti wujud dari kapasitas terbanyak skor total pemenang di tiap turnamen (such as the maximum number of points any player of a game is allowed to earn), atau wujud penghitungan pasti besaran cahaya melesat (the speed of light).

Pengaplikasian (Naming) atribut atau komponen data tetap yang lazim (hardcoded) dikonsumsi berulang kali di rentetan skripmu sebagai wujud entitas konstanta sering kali mempesona demi menebarkan fungsi (is useful in conveying) pesan wujud isian hal terkait demi kelancaran (the meaning of that value to) modifikator yang bergelut dalam perbaikan kodingannya di masa hadapan / di masa jauh kedepan (future maintainers of the code). Kemudahan lainnya dirasa berkat adanya satu bagian rujukan dari perawakan kodingan jika andaikata ke (It also helps to have only one place in your code that you would need to change if the) kelak-nya di fase yang sangat maju terdapat nilai elemen statis tersebut mesti disesuaikan isinya atau disesuaikan ukurannya (hardcoded value needed to be updated in the future).

### Shadowing (Pembayangan / Penimpaan)

Semacam wujud dari yang Anda sempat (As you) ikuti juga waktu mencoba tutorial merangkai suatu program mini game asah-angka tepatnya pada bahasan [Bab 2][comparing-the-guess-to-the-secret-number]<!-- ignore -->, sebuah programer (you can declare a) dapat merumuskan pendaftaran sebidang elemen entitas yang (new variable) menggunakan bentuk sama (with the same name as a) dari pendahulu perwakilannya yang sudah lahir sebelumnya (previous variable). Istilah di para pecandu koding Rust (Rustaceans) merujuk ini dari kalimat yakni entitas komponen paling pertama / awal (the first variable is) seolah tersapu di-bayangi (_shadowed_) via wujud elemen di bawahnya atau penerusnya (by the second), dengan pengertian yakni kemunculan dari rupa nilai milik pelanjut variabel kedua merupakan perihal (which means that the second variable is what) wujud dari yang kompilator terjemahkan sembari (the compiler will see when) penggunanya me-manggil wujud atribut elemen dengan penyebutan awal panggilannya (you use the name of the variable). Esensialnya sih, model komponen wujud elemen yang lahir dari pelanjut (In effect, the second variable) tersebut menutupi kemunculan elemen aslinya (overshadows the first), merampas semua pendelegasian per-pemanggilan nama penyebut variabel dari yang perdana ke dirinya sendiri seutuhnya hingga wujud rupa yang belakangan ini di (_overshadowed_) pula lantas dirampas kembali pemanggilan perkenalannya sampai siklus lingkungan bagian rupa pemrogramannya rampung (taking any uses of the variable name to itself until either it itself is shadowed or the scope ends). Sebuah programer di (We can shadow a) bebaskan guna mengganti perwajahan entitas komponen wujud melalui pemakaian (variable by using) ulang julukan penyebutan wujud awal komponen ini lantas disertakannya lagi (the same variable’s name and repeating the) rupa penggunaan entitas komponen dari `let` bagai tergambar sesudah ini (use of the `let` keyword as follows):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-03-shadowing/src/main.rs}}
```

Program baris demi baris menautkan data `x` (binds x) kepada besaran isi wujud nilai berupa `5`. Dilanjut pencetakan dari atribut (Then, it creates a new variable) baru `x` lewat perangkaian dari `let x =`, memanfaatkan angka isian di awal dan digabungkan / ditambah (taking the original value and adding) `1` mengakibatkan data untuk (so that the value of `x` is) `x` kini berganti menempati wujud (6). Setelah hal di perlihatkan, saat fase / rentetan kode masuk dan bersarang (Then, within an inner scope) terwujud pada sebaran tataan kurung buka atau penutup tersebut (created with the curly brackets), deklarasi baris tiga milik (the third `let` statement) kembali _shadows_ / merombak wujud elemen `x` maka timbullah poin-poin wujud unsur variabel berbeda lho (and creates a new variable), mengalikan data aslinya (multiplying the previous value by) bareng `2` menghadiahi data nilai (to give `x` a value of) berkapasitas dari `12`.
Disaat tahapan bloknya telah terselesaikan pengerjaannya, pengerjaan proses menutupi (the inner shadowing ends) nilai tersebut resmi kelar / bubar dan atributnya (and `x` returns) `x` balik menuju data wujud awal rupa sebelum itu yaitu (to being `6`).
Andai barisan / kodingan hal berikut dijalankan, wujud rentetan tersebut mendatangkan keluaran di hadapan penontonnya semacam hal:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-03-shadowing/output.txt}}
```

Penyusupan penimpaan atau (`Shadowing`) secara fundamentalnya jauh bersimpangan maknanya (is different from marking) manakala si pembuat me-ngelabel rupa atribut entitas (`a variable as mut`) pakai kata (`mut`), lantarannya ada muncul laporan (because we’ll get a) `compile-time error` jika tak ayal tak menyengajakan (`if we accidentally try to`) mencoba untuk memasukan dan mengisi (reassign to) atas elemen atribut ini jika tanpa mendayagunakan imbuhan label inisialisasi pada wujud tipe komponen awal `let` (this variable without using the `let` keyword). Berbantuan penyematan (`By using let`), perombak kodingan sanggup (`we can perform a`) menghadirkan sekian sedikit modifikasi data (few transformations on a value but have) akan tetapi mengkondisikan penamaan elemen komponen ini agar senantiasa (`the variable be immutable after`) tak berganti atau statis (*immutable*) sedari (those transformations have) rangkaian manuver tersebut diwujudkan secara tuntas purna (completed).

Terdapat titik dari persimpangannya yang (The other difference between) ke dua untuk label fungsi penyemat perubahan (`mut`) di antara fungsional perwajahan peruntukannya / (*shadowing*) pada saat kita (is that because we’re) murni melakukan peng-generasian ulang ke elemen suatu pangkalan model objek saat mendaulatkan label semat berupa awalan (`effectively creating a new variable when we use the let keyword again`), modifikator program dengan leluasa (`we can change`) mentransformasi nilai tipenya walau masih memakai (`the type of the value but reuse the same`) entitas objek atau perkenalannya lagi (name). Ambil hal begini ini ya, bayangkan bahwa aplikasi (For example, say our program asks a user to show how many spaces) yang dibikin menanyai (they want between some text by inputting space) pengguna demi menyampaikan kemauan dirinya memajang jumlah jarak per karakter teks spasi (characters, and then we want to store that input as a number):

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-04-shadowing-can-change-types/src/main.rs:here}}
```

Penamaan pertama yang ada pada elemen atribut (`spaces`) wujudnya ialah tipenya serantaian abjad atau `string`, seraya komponen kedua wujud atribut (`spaces variable is a number type`) tipenya adalah atribut nomer (`number`). Wujud fungsi tumpang tindih _shadowing_ (Shadowing thus spares us from having to come up with) menyelamatkan keribetan sehingga menjauhkan dari upaya tak bermutu ketika menyematkan rentetan (different names, such as) nama label komponen misal layaknya label (spaces_str and spaces_num); malahan (instead, we can reuse) cukup menguras kembaliannya (the simpler `spaces` name) pakai label tunggal (spaces). Walau begitu seumpamanya kita pengen mencoba (`However, if we try to use mut for this`), seperti tersurat digambarnya perumpamaan (`as shown here, we’ll get a compile-time error`):

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-05-mut-cant-change-types/src/main.rs:here}}
```

Rupanya di output yang muncul membentak jika pembuatnya (The error says we’re not allowed to mutate a variable’s type):

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-05-mut-cant-change-types/output.txt}}
```

Nah lho sesudah melintasi beragam cara (Now that we’ve explored how variables work), coba tilik pula sejenak ulasan tentang macam-ragam tipe jenis datanya yang sanggup mereka emban di materi di (let’s look at more data types they can have).

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[data-types]: ch03-02-data-types.html#data-types
[storing-values-with-variables]: ch02-00-guessing-game-tutorial.html#storing-values-with-variables
[const-eval]: ../reference/const_eval.html


{{#quiz quizzes/ch03-01-variables-and-mutability-sec1-variables.toml}}

{{#quiz quizzes/ch03-01-variables-and-mutability-sec2-constants.toml}}

{{#quiz quizzes/ch03-01-variables-and-mutability-sec3-shadowing.toml}}

