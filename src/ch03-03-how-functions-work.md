## Fungsi (Functions)

(Functions are prevalent in Rust code) Berbagai fungsi dan bentuk perwakilan pendelegasian komponen sering mendominasi serta lazimnya begitu kentara di koding per-Rust an. (You’ve already seen one of the most important functions in the language: the `main` function) Tadi pengguna tentunya sudah dan telah mencermati juga ya kalau dari salah salah tipe ragam satu-satunya (one of the) tipe model wujud jenis fungsi krusial nan utama (important functions in the language) di lingkungan ini: yup `main` fungsi, lantarannya tipe penamaan fungsi tersebut merupakan (`main` function, which is the entry point of many programs) parameter atau letak pintas-an atau pintu gerbang peretasan pen-deklarasian (`entry point`) di mayoritas (of many programs) ragam operasi. Ditambah lagi, di sesi bahasan rupa (`You’ve also seen the fn keyword, which allows you to declare new functions`), telah disaksikan kehadiran parameter penamaan `fn` atau (fn keyword) perannya di situ meng-otorisasikan pengguna mendatangkan wujud mendeklarasikan fungsi bertata wujud baru atau `declare new functions`.

Program atau perangkaian komponen wujud `Rust` mendayagunakan sandi penyemat *snake case* (Rust code uses _snake case_ as the conventional style for function and variable names, in which all letters are lowercase and underscores separate words) sebagai rujukan kaidah dan tata cara standar parameter `style` bentuk dari tata nama di model entitas parameter yang menyertai penyebutan untuk tipe bentuk ragam `variable` plus parameter ber-bentuk varian bentuk fungsinya `function`, lantarannya padanya bentuk ragam parameternya kesemua ejaan di penulisan dihurufkan secara wujud kapital-kecil semuanya lantas dibubuhkan atau dipisah di antara sela hurufnya bermodalkan pemakaian parameter penghubung (*underscores separate words*). Ini lho contoh wujud demonstrasi parameternya (Here’s a program that contains an example function definition):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-16-functions/src/main.rs}}
```

Si (*We define a function in Rust by entering `fn` followed by a function name and a set of parentheses*) pembuat rancangan bakal menentukan atau meramu rupa dari pendefinisian entitas fungsi tipe di parameter `Rust` lewat perlakuan meletakkan bentuk awalan atau (`fn`) dilanjutkan atau lantas dirangkaikan bareng nama dari wujud tipe parameternya lantas sesudah itu ditemani pula di jajaran sepasang parameter kurung pelengkungnya (`parentheses`). Deretan sepasang (The curly brackets tell the compiler where the function body begins and ends) dari parameter tipe kurung yang melengkung menyiratkan parameter instruksi kode ke mesin (compiler) bahwasanya rupa bagian komponen mana mulanya bentuk ragam penempatan rupa di fungsi (`function body begins`) dan titik wujud usai berhentinya / ber-purna `ends`.

Programer diperkenankan atau dibolehkan (*We can call any function we’ve defined by entering its name followed by a set of parentheses*) dengan pemanggilannya pada parameter komponen tipe dari suatu fungsi varian apa juga bentuknya `any function` bila kita rancang secara merdekanya lewat menaruh penyebutan sapaan (`entering its name`) disusul sesudah di tatanannya sebarisan komponen (a set of parentheses). Disebabkan (`Because another_function is defined in the program, it can be called from inside the main function`) parameter fungsi tipe yaitu `another_function` ber-definisikan dan tertata pada rupa wujud komponen rupa (program), tipe parameternya ini pun lantas di daulat berpeluang untuk dapat dipanggil rupa bentuknya sedari di area di tataan bentuk `main` parameter. Jangan luput diamati dan diperiksa kalau kita (Note that we defined `another_function` _after_ the `main` function in the source code; we could have defined it before as well) rupanya menyematkan tipe dari ragam pendefinisian untuk _another_function_ berletak (after / usai) di posisi bawah (setelah) pangkalan penamaan (main function) untuk letak parameter bentuk ragam tataan koding parameter per-skrip / source codenya ini ya lho (in the source code); meskipun pengguna pada dasarnya berkuasa penuh jika mau merancangnya ditempatkan pada rupa letak yang ada di depan parameternya / sebelumnya (we could have defined it before as well). Di kubu kompilator (Rust doesn’t care where you define your functions, only that they’re defined somewhere in a scope that can be seen by the caller) Rust ya nyatanya ia akan cuek secara totalitas tentang urusan peletakkan lokasi rupa (where) mana letak peruntukan pada jajaran definisi `functions` kamu, yang krusial hanyalah (only that they’re) bahwasanya mereka itu resmi terdaptar serta tercetus definisinya dalam suatu cakupan area ruang parameternya sehingga kelak dengan luwes ia (scope that can be) bakalan terlacak keberadaan komponennya sama pihak maupun alat rupa penjemputnya / pen-`caller` (seen by the caller).

Mari wujudkan tatanan proyek (*Let’s start a new binary project named functions to explore functions further*) bertipe wujud aplikasi _binary_ anyar yang diberi tajuk (*named*) `functions` demi memuaskan insting peng-galian ekslporasi fungsi (`explore functions further`). Letakkan elemen fungsi contoh (Place the `another_function` example in _src/main.rs_ and run it) bernama (another_function) dan tempatkan pada berkas _src/main.rs_ lalu jalankan dengan *run*. Keluaran laporannya akan (You should see the following output) di hadapkan lewat pesan terminal berikut (output):

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-16-functions/output.txt}}
```

Untaian baris-baris ini tereksekusi selaras secara berurut (The lines execute in the order in which they appear in the `main` function) lurus dengan perwujudan dari arah urut-urutan komponen kemunculannya dari rentetan atas menuju ke bawah menduduki area lingkupan fungsi `main`. Awalan mulanya pesan "Hello, world!" tercetak (*First the “Hello, world!” message prints, and then another_function is called and its message is printed*), kemudian di waktu parameter `another_function` di proses kelak lantas ia di panggil ke dalam rupa pengerjaan eksekusi sistemnya, beserta di akhir baris isi dari informasinya segera dimunculkan di pen-cetakkan.

### Parameter (Parameters)

Si perancang komponen program (We can define functions to have _parameters_, which are special variables that are part of a function’s signature) leluasa men-spesifikkan pembuatan fungsi di pemosisiannya untuk membawa parameter *(have parameters)*, dengan korelasi pengertian perihal komponen ini (parameters) merupakan suatu perwujudan variabel khusus (variables) yang berfungsi selaku (*are part of a function’s signature*) komponen tanda tangan pada wujud dari *function’s signature* (ciri fungsi). Kalau misal dari wujud elemen fungsi mengemban nilai di parameter *(When a function has parameters, you can provide it with concrete values for those parameters)* `parameters`, programer lantas sanggup dan punya kekuatan memfasilitasi wujud rupa nilai wujud nyatanya secara spesifik atas rupa parameter terkait secara konkret (`concrete values`). Secara murni teknis, nilai-nilai komponen wujud bentuk yang ke-nyata (`concrete values`) lumrah dilabeli serta disebut di nama _arguments_ *(Technically, the concrete values are called _arguments_, but in casual conversation, people tend to use the words _parameter_ and _argument_ interchangeably for either the variables in a function’s definition or the concrete values passed in when you call a function)*, kendati lantas sering pada obrolan keseharian casual sepertinya orang condong mendayagunakan rupa kata _parameter_ plus _argument_ secara saling silang-tukar secara ber-gantian atas pelbagai ragam rupa bentuk pen-deklarasian bentuk entitas di parameter _(variables in a function’s definition)_ atau nominal riil rupa _(_concrete values passed in_)_ ketika Anda mencoba mengeksekusi memanggil fungsi *(when you call a function)*.

Menitik lanjuti versi atas *(In this version of another_function we add a parameter)* komponen fungsi `another_function` berikut ini, kita membubuhkan imbuhan dari suatu komponen parameter:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-17-functions-with-parameters/src/main.rs}}
```

Usaha menjajal jalan-pengerjaan aplikasi di tatanan ini (*Try running this program; you should get the following output*) akan mengakibatkan keluaran sejalan (*following output*):

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-17-functions-with-parameters/output.txt}}
```

Atribut pen-deklarasian bentuk (The declaration of `another_function` has one parameter named `x`) atas `another_function` menyimpan se-butir perwujudan wujud `parameter` disematkan bentuk pengenal (named x). Penyatuan di rupa wujud komponen nilai (The type of `x` is specified as `i32`) untuk elemen (x) di spesifikasikan memuat bentuk ber-tipe `i32`. Manakala peng-koder menyerahkannya (When we pass `5` in to `another_function`, the `println!` macro puts `5` where the pair of curly brackets containing `x` was in the format string) yakni memasukan bentuk *`5`* melenggang masuk (in to) ke tipe `another_function`, wujud makro `println!` meletakkan (*puts*) parameter `5` tersebut di letak posisi penyematan tipe di posisi _pasangan bentuk rentang kurung kurawal pembungkus (*pair of curly brackets*) yang_ pada asalnya menaungi paramater `x` *(containing x was in the format string)*.

Pada ruang atau seksi ciri (signature) suatu fungsi (*In function signatures, you must declare the type of each parameter*), programer (`must`) berkewajiban mendeklarasikan tipe (*the type*) peruntukan untuk masing-masing parameternya. Landasan ini (`This is a deliberate decision in Rust’s design`) murni dirancang atas rupa kesengajaan penuh untuk menyusun arsitektur sistem bahasa di `Rust’s design`: Keputusan mengandalkan diwajibkannya bentuk tipe pada definisi *(Requiring type annotations in function definitions means the compiler almost never needs you to use them elsewhere in the code to figure out what type you mean)* mempunyai nilai kepastian di sisi alat penerjemah (`compiler almost never needs you to use them elsewhere`) pada prinsipnya hampir amat tak akan merengek mengharapkan kepadamu guna membubuhkan wujud tipenya di sudut letak lalin (elsewhere in the code to figure out what type you mean) di baris kodemu hanya karena hendak mengulik lalu meyakinkan seperti bentuk rupa tipe poin apa (*what type*) wujud yang kamu tafsirkan ini. Kompilator (The compiler is also able to give more-helpful error messages if it knows what types the function expects) sangat memancarkan dan mendayagunakan rupa kemampuannya (`is also able to`) menghasilkan bentuk wujud *(more-helpful error messages)* informasi lapor permasalahan (error) nan kian amat memandu dan menolong jika ia memahami parameter macam wujud dan spesifikasi (knows what types) apa yang fungsi ini nanti dambakan (*function expects*).

Tatkala mendirikan rupa komponen pendefinisian pada (*When defining multiple parameters, separate the parameter declarations with commas, like this*) jamak dengan rentangan parameter berlipat ragam ganda, batasannya semestinya *(must)* menggunakan elemen pemisah (*separate*) pada *(the parameter declarations)* pendelegasian komponen bentuk wujudnya dengan bubuhan koma *(commas)* / (*like this*):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-18-functions-with-multiple-parameters/src/main.rs}}
```

Implementasi di atas (This example creates a function named `print_labeled_measurement` with two parameters) menghadirkan wujud elemen (function) bertipe (print_labeled_measurement) dipadukan bersama (two parameters) yaitu dua unsur komponen bentuk wujud parameternya. Komponen (The first parameter is named `value` and is an `i32`) bentuk ke permulaan diberi rujukan pengenal *(value)* dan ditautkan ber-elemen wujud *(i32)*. Sementara *(The second is named unit_label and is type char)* pada rujukan dari (second is named unit_label) parameternya ber-elemen wujud tipe *(char)*. Paramater tipe dari elemen (The function then prints text containing both the `value` and the `unit_label`) fungsi di langkah berikut menghasilkan pencetakkan keluaran berupa wujud tulisan berteks *(containing both the value and the unit_label)*.

Menghidupkan (Let’s try running this code) baris-baris skrip tadi tentu mudah. Sapu dan ubah (Replace the program currently in your _functions_ project’s _src/main.rs_ file with the preceding example and run it using `cargo run`) bersih _src/main.rs_ file yang sekarang duduk di pangkalan wadah proyek `functions` milikmu dengan menyalin tipe rupa wujud pengerjaan dari *(preceding example)* tipe ini dan uji operasionalnya menggunakan pengetikan tipe instruksi *(cargo run)*:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-18-functions-with-multiple-parameters/output.txt}}
```

Oleh (*Because we called the function with 5 as the value for value and 'h' as the value for unit_label, the program output contains those values*) karena penggunanya mendaulatkan pemanggilan fungsi di parameter berwujud dari tipe `5` sebagai pendongkrak *(value for value)* lantas di rupa abjad `'h'` untuk rujukan (*value for unit_label*), program pada tahap (program output) kelak memajang perwujudannya.

### Pernyataan (Statements) dan Ekspresi (Expressions)

Bentuk wadah dari elemen parameter untuk fungsi *(Function bodies are made up of a series of statements optionally ending in an expression)* itu berdiri atas perwujudan deretan tipe *(series)* barisan kode parameter `statements` yang kelak *(optionally ending)* bisa jadi saja dia menutup jalannya program dengan memanggil bentuk tipe parameter pada `expression`. Sampai *(So far, the functions we’ve covered haven’t included an ending expression, but you have seen an expression as part of a statement)* pada bahasan sekarang ini, bentuk komponen fungsi (*functions*) yang sedari tadi telah dijabarkan wujudnya, sebetulnya tak ada satupun yang mengikutsertakan wujud *(haven’t included)* suatu untaian pada bagian akhir wujud bentuk dari *ending expression*, cuman kamu pastinya sudah (but you have seen) melihat bentuk tipe parameter suatu rentetan tipe `expression` dari bagian wujud cuilan parameter dari tipe di `statement`. Lantaran bahasa (Because Rust is an expression-based language, this is an important distinction to understand) untuk pemrograman dari ekosistem garapan Rust mendayagunakan rupa sistem model bahasa rupa basis elemen bertitik berat ekspresi (expression-based language), perihal beda wujud (`distinction`) rupa komponen tipe paramater sangat esensial dan (important distinction to understand). Beberapa bahasa pemrograman tipe bentuk selain ekosistem tim Rust tak selalu mempedulikan rupa dari *(Other languages don’t have the same distinctions, so let’s look at what statements and expressions are and how their differences affect the bodies of functions)* batasan pemisahnya lho *(same distinctions)*, karena itu mari kita periksa rupa dari `statements` beserta rentang parameternya macam tipe elemen `expressions` dan di mana peranan pengaruh wujud perbedaanya bagi paramater pada penulisan jajaran tatanan bentuk badan buat fungsi *(and how their differences affect the bodies of functions)*.

- _Statements_ (Pernyataan) mewakili rupa intruksi *(are instructions that perform some action and do not return a value)* di struktur rupa peng-kodingan buat menginstruksikan serta mengoperasionalkan sebuah serangkaian aksi (*some action*) tapi ia ogah menelorkan atau menarik parameter balikan wujud nilainya *(do not return a value)*.
- _Expressions_ (Ekspresi) menghasilkan dan mengevaluasi ke komponen rupa (evaluate to a resultant value) bentuk nilai yang keluarannya.

Mari jajal pantau peragaannya (Let’s look at some examples).

Sesungguhnya pemrogram telah (`We’ve actually already used statements and expressions`) menggunakan wujud tipe dari parameternya. Menciptakan tipe untuk variabel *(Creating a variable and assigning a value to it with the let keyword is a statement)* lantas dilanjutkan perihal pemakaian peng-isian (assigning a value) paramater wujud lewat fungsional atau atribut parameternya yakni `let` secara utuh adalah sebuah perwujudan `statement`. Dipersaksikan di dalam parameter Listing 3-1, barisan (In Listing 3-1, let y = 6; is a statement) `let y = 6;` masuk dalam wujud itu (*is a statement*).

<Listing number="3-1" file-name="src/main.rs" caption="Bentuk deklarasi tipe komponen pada wujud `main` yang menyelipkan bentuk tipe setunggal `statement`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-01/src/main.rs}}
```

</Listing>

Tata definisi atas wujud struktur *(Function definitions are also statements; the entire preceding example is a statement in itself)* fungsi pula berkedudukan merupakan `statements`; keseluruhan *(the entire)* perwujudan rentetan contoh tersebut pastinya ya berwujud elemen (statement). *(Secepatnya kelak di waktu (*As we’ll see shortly*), memproses perlakuan dan memicu metode atas wujud rupa `function` bukannya merupakan bentuk tipe `statement` ya!)*

Sebaris paramater tipe (*Statements do not return values*) tidak memunculkan atau mengeluarkan balikkan *nilai rupa outputnya* (`do not return values`). Maka (Therefore, you can’t assign a let statement to another variable, as the following code tries to do; you’ll get an error), para pen-skrip koding tentu haram (`you can’t`) menyandarkan penulisan pen-isian (assign a let statement) menaruh perlakuan ke elemen ke tipe pengisian yang ada buat atribut lain lho, contoh di eksekusi rupa parameter tipe percobaan untuk (as the following code tries to do) mengeksekusinya berikut ini memunculkan `error`:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-19-statements-vs-expressions/src/main.rs}}
```

Kapan waktu tipe skrip barisan aplikasinya *(When you run this program, the error you’ll get looks like this)* ini di_*run*_, ya rupa peringatan galatnya lantas tampil di model rupa (*error you’ll get looks like this*):

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-19-statements-vs-expressions/output.txt}}
```

Bagian pernyataan instruksional `let y = 6` (*The let y = 6 statement does not return a value, so there isn’t anything for x to bind to*) ini komponen skrip berwujud tipe *statement* yang tidak menelurkan operan rupa baliknya nilainya (does not return a value), alhasil ya tiada satupun rupa bentuk elemen yang tersedia bakal diikat (there isn’t anything for `x` to bind to) terhadap penyemat `x`. Perihal (`This is different from what happens in other languages, such as C and Ruby, where the assignment returns the value of the assignment`) wujud di poin paramater beginilah letak titik dari tataan perbedaan yang signifikan akan fenomena perwujudan pada pelbagai ragam varian ranah wujud tipe perangkaian bahasa semacam (`C and Ruby, where the assignment returns the value of the assignment`). Mengadopsi rupa (In those languages, you can write `x = y = 6` and have both `x` and `y` have the value `6`; that is not the case in Rust) komponen di tipe perwujudan sistem-sistem pemrograman lain semacam di sana, koder dengan leluasa me-nulis rupa skrip tipe di wujud (`x = y = 6`) di mana mengumpulkan tipe duo entitas tersebut agar (have both) rupa parameternya mempunyai nilai isian sama dari (value 6); sementara keadaan tersebut merupakan fungsional tipe yang tidak valid di Rust (not the case in Rust).

Tipe komponen _Expressions_ (*Expressions evaluate to a value and make up most of the rest of the code that you’ll write in Rust*) menguraikan secara eksekusional lantas menghasilkan rupa output pundi baliknya (evaluate to a value) yang wujud poin nilainya tersebut lantas bakal memadati *(make up most of the rest of the code)* sisa rentetan paramater komponen skrip tulisan pangkalan buat tipe program Rust punya pengguna (code that you’ll write in Rust). Amatilah di tataan paramater eksekusi rentangan pengoperasian bilangan matematika (`Consider a math operation, such as 5 + 6, which is an expression that evaluates to the value 11`) semacam rupa-rupanya ke `5 + 6`, tipe tersebut wujud rupa yang dikategorikan *expression* sehingga memantulkan output berupa balikan dari rupa (evaluates to the value 11) rentangan di nilai di angka *11*. Komponen parameter tipe *Expressions* dipersilahkan mengisi menjadi kepingan rupa bentuk *statements* (*Expressions can be part of statements: In Listing 3-1, the 6 in the statement let y = 6; is an expression that evaluates to the value 6*): Perhatikan ulang parameter *Listing 3-1*, pada wujud `6` pada baris bentuk penataan elemen `statement let y = 6;` sesungguhnya sejatinya ialah bentuk komponen *expression* juga yang mendatangkan pantulan tipe wujud (evaluates to the value 6). Begitu juga operasi pemanggilan fungsi parameter (Calling a function is an expression) ini sama status parameternya sebagai wujud bentuk *expression*. Perlakuan pemanggil (Calling a macro is an expression) pada tata eksekusi `macro` tidak berbeda status kedudukannya di mata per-koding-an. Serta, parameter rentangan penginisialan blok area parameter lingkungan baru wujud tipe rupa bersarang *(A new scope block created with curly brackets is an expression, for example)* lantas terwadah batas kurung ikal *(curly brackets)* adalah satu simulasi tentang jenis ini:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-20-blocks-are-expressions/src/main.rs}}
```

Komponen ekspresi rupa tipe ini (*This expression*):

```rust,ignore
{
    let x = 3;
    x + 1
}
```

Merupakan perawakan rentangan ruang parameter (is a block that, in this case, evaluates to 4) pem-blok yang bakal menelurkan tipe komponen berupa parameter nilai dari bentuk output `4`. Balikan tipe data rupa *(That value gets bound to y as part of the let statement)* elemennya ini seutuhnya di padukan ke (*gets bound to y*) tipe `y` lantas tersusun di tipe rupa cuilan utuh (*part of the let statement*) ini. Cermati ulang tanpa berkedip *(Note that the `x + 1` line doesn’t have a semicolon at the end, which is unlike most of the lines you’ve seen so far)* ke arah baris skrip *x + 1* rupanya tak dibubuhi tanda titik *(without a semicolon)* komanya di *(at the end)* ujung rupa tipe garis perbatasannya lho, itu membedakannya *(which is unlike most of the lines you’ve seen so far)* di pandangan kalian kalau membandingkan dengan segala rupa tipe jenis yang sudah dicermati seutuhnya sampai kini. Ekspresi bentuk (Expressions do not include ending semicolons) lantas memang dilarang membubuhi parameter rentangan `semicolons` (*titik koma*). Semisal pengguna dengan tak telitinya meletakkan (If you add a semicolon to the end of an expression, you turn it into a statement, and it will then not return a value) penyemat tanda komponen titik komanya lantas dipancang memaku letaknya persis menahan belakang tipe ekspresional *(end of an expression)*, dengan otomasi kamu lantas men-tranformasikannya ke tipe komponen statis *(turn it into a statement)* lantas itu tidak mempan meneteskan komponen ke paramater nilainya dan gagal (*and it will then not return a value*). Segera Patri ini dalam ke *mindset* pikiranmu (*Keep this in mind as you explore function return values and expressions next*) sembari pengguna melaju berselancar di wahana peng-eksplorasian *(as you explore function return values and expressions next)* nilai fungsi balikan serta tentang komponen ber-tipe operasi bentuk (*expressions*)!

### Fungsi yang Memberikan Nilai Kembalian (Functions with Return Values)

Sebuah rupa komponen *fungsi* sanggup (*Functions can return values to the code that calls them*) mengoper serta mengembalikan balikan wujud nilainya kepada komponen entitas skrip pemanggilnya (*code that calls them*). Kita tak perlu (*We don’t name return values, but we must declare their type after an arrow (->)*) repot menamai secara spesifik untuk nama balikan dari nilainya (`don’t name return values`), hanya saja (*but*) kita dituntut berkewajiban mencantumkan spesifik tipe rupa nilai kembali (*we must declare their type*) diletakkan usai penempatan (*after*) parameter panah (`->`). Dalam ekosistem koding milik Rust (`In Rust, the return value of the function is synonymous with the value of the final expression in the block of the body of a function`), nilai balikan fungsi wujud dan sifatnya selaras/identik (return value of the function is synonymous with the value of the final expression) terhadap hasil perwujudan tipe di barisan ekspresi buncit/paling akhir di jajaran komponen badan dari fungsi (*in the block of the body of a function*). Kalian pun bebas *(You can return early from a function by using the return keyword and specifying a value, but most functions return the last expression implicitly)* menggunakan opsi fungsi kembali *(return)* lebih mula dari sewajarnya *(return early from a function)* mempergunakan *keyword `return`* diiringi penjabaran komponen tipe *(and specifying a value)*, namun umumnya beragam *functions* mendaulat (*most functions return the last expression implicitly*) pengerjaan pembalikkan tipe secara diam *(implicitly)* berwujud ekspresi posisi akhir *(the last expression)*. Cobalah intip (Here’s an example of a function that returns a value) rupa pemisalan tatanan entitas yang sanggup *(returns a value)* berbalik nilai *(returns a value)*:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-21-function-return-values/src/main.rs}}
```

Perhatikan *(There are no function calls, macros, or even let statements in the five function—just the number 5 by itself)* tipe-tipe di paramater ini bebas rupa elemen fungsi lain (`function calls`), `macros`, dan rupa komponen pernyataan *(let statements)*—hanya menempatkan sebuah rupa *(just the number 5 by itself)* sendirian. Wujud per-rancangan paramater ini sah 100% lho *(That’s a perfectly valid function in Rust)*. Jangan ketinggalan menyimak (*Note that the function’s return type is specified too, as `-> i32`*) bentuk spesifik perihal paramater tipenya juga *(function’s return type is specified too)* dicantumkan eksplisit, merentang ke *(as -> i32)* `-> i32`. (Try running this code; the output should look like this) lantas cek di *output*-nya:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-21-function-return-values/output.txt}}
```

Rupa wujud parameter tipe angka `5` yang diletakkan dari wadah `five` berfungsi sebagai entitas keluaran baliknya (*The 5 in five is the function’s return value*), yang menyebabkan perlunya mendapuk wujud rupa tipenya sebagai `i32` *(which is why the return type is i32)*. Mari perdalami sejenak hal teknis *(Let’s examine this in more detail)* ini *(There are two important bits)*: Yang perdana *(First, the line let x = five(); shows that we’re using the return value of a function to initialize a variable)*, di deretan baris rentetan bentuk `let x = five();` men-simulasikan bahwa rupa komponen di *(we’re using the return value of a function to initialize a variable)* wujud `x` mempergunakan luaran nilai `5` untuk inisialisasi awalnya. Pasalnya dari *five* *(Because the function five returns a 5)* memberikan bentuk `5`, skrip koding rentetan tipenya punya nilai fungsi identik layaknya bentuk pendelegasian komponen bentuk belakangannya *(that line is the same as the following)*:

```rust
let x = 5;
```

Lalu untuk rupa poin yang berikutnya *(Second, the five function has no parameters and defines the type of the return value, but the body of the function is a lonely 5 with no semicolon because it’s an expression whose value we want to return)*, wujud pada tipe fungsi `five` tanpa bubuhan penanda parameter (*no parameters*) dan merincikan elemen rupa baliknya *(defines the type of the return value)*, tapi wujud ruang pangkalan isian fungsinya cuman sebentuk penyendiri rupa *5* tanpa parameter batas (*no semicolon*) yang karena wujud parameter nilai di ekpresi tipenya menghendaki parameter tipe di alokasinya buat menelorkan balikan nilai (*because it’s an expression whose value we want to return*).

Jajal model wujud tipe pengandaian pemisalan yang se-varian lagi (Let’s look at another example):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-22-function-parameter-and-return/src/main.rs}}
```

Menjalankan wujud *(Running this code will print The value of x is: 6)* hal tersebut menge-print layar output tulisan `The value of x is: 6`. Tapi apatah kiranya *(But what happens if we place a semicolon at the end of the line containing x + 1, changing it from an expression to a statement)* wujud kejadiannya bilamana pengguna men-sisipi wujud `semicolon` atau *titik koma* menempel tepat *(at the end of the line containing x + 1)* di ujung rupa *x + 1*, sehingga wujud fungsi dan operasionalitas perawakannya bertransisi tipe *(changing it from an expression to a statement)* di parameter dari *expression* lari merubah *statement*?

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-23-statements-dont-return-values/src/main.rs}}
```

Proses tahapan (*Compiling this code will produce an error, as follows*) di sistem ber-ujung di *error*:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-23-statements-dont-return-values/output.txt}}
```

Pesan inti di laporannya *(The main error message, mismatched types, reveals the core issue with this code)*, merujuk rupa di tulisan bentuk galatnya yakni tipe tidak selaras `mismatched types`, hal ini langsung melucuti permasalahan utamanya *(reveals the core issue with this code)*. Hal ini lantas dipicu sebab rupa tipe dari spesifikasinya *(The definition of the function plus_one says that it will return an i32)* komponen tipe di wujud *plus_one* telah mengurai ikrar wujud tipenya sanggup *(will return an i32)* membalikkan keluaran dari *i32*, akan tetapi (*but statements don’t evaluate to a value*) bentuk statis penyataan tidak mendayagunakan evaluasi ke bentuk luaran nilainya, ini diekspresikan (which is expressed by (), the unit type) perwajahan tipe ini memakai wujud komponen *(unit type)*, yakni berwujud `()`. Dengan ini program sama sekali kandas (Therefore, nothing is returned, which contradicts the function definition and results in an error) di peng-balikan *nothing is returned*, merusak rancangan mula spesifikasi pada komitmen *(contradicts the function definition)* programnya lantas tersangkut galat (and results in an error). Menghadapi di (In this output, Rust provides a message to possibly help rectify this issue) situasi krisis rupa seperti model bentuk yang sedemikian ini, kompilator alat sistem dari *(Rust)* secara jitu dan bijaknya menyajikan parameter *(provides a message)* peringatan panduan pencerahan guna mereparasinya *(help rectify this issue)*: Kompilator mengarahkannya kepadamu lho yakni berupa wujud (*It suggests removing the semicolon, which would fix the error*) men-hapus dan melenyapkan *(removing)* wujud tipe sisipan `semicolon` di wujud belakang (which would fix the error) sehingga memperbaiki kendalanya!.

{{#quiz quizzes/ch03-03-functions-sec1-parameters.toml}}

{{#quiz quizzes/ch03-03-functions-sec2-expressions.toml}}

