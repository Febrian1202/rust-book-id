## Fungsi (Functions)

(Functions are prevalent in Rust code) Berbagai fungsi dan bentuk perwakilan pendelegasian komponen sering mendominasi serta lazimnya begitu kentara di koding per-Rust an. (You’ve already seen one of the most important functions in the language: the `main` function) Tadi pengguna tentunya sudah dan telah mencermati juga ya kalau dari salah salah tipe ragam satu-satunya (one of the) tipe model wujud jenis fungsi krusial nan utama (important functions in the language) di lingkungan ini: yup `main` fungsi, lantarannya tipe penamaan fungsi tersebut merupakan (`main` function, which is the entry point of many programs) parameter atau letak pintas-an atau pintu gerbang peretasan pen-deklarasian (`entry point`) di mayoritas (of many programs) ragam operasi. Ditambah lagi, di sesi bahasan rupa (`You’ve also seen the fn keyword, which allows you to declare new functions`), telah disaksikan kehadiran parameter penamaan `fn` atau (fn keyword) perannya di situ meng-otorisasikan pengguna mendatangkan wujud mendeklarasikan fungsi bertata wujud baru atau `declare new functions`.

Program atau perangkaian komponen wujud `Rust` mendayagunakan sandi penyemat *snake case* (Rust code uses _snake case_ as the conventional style for function and variable names, in which all letters are lowercase and underscores separate words) sebagai rujukan kaidah dan tata cara standar parameter `style` bentuk dari tata nama di model entitas parameter yang menyertai penyebutan untuk tipe bentuk ragam `variable` plus parameter ber-bentuk varian bentuk fungsinya `function`, lantarannya padanya bentuk ragam parameternya kesemua ejaan di penulisan dihurufkan secara wujud kapital-kecil semuanya lantas dibubuhkan atau dipisah di antara sela hurufnya bermodalkan pemakaian parameter penghubung (*underscores separate words*). Ini lho contoh wujud demonstrasi parameternya (Here’s a program that contains an example function definition):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-16-functions/src/main.rs}}
```

Si (*We define a function in Rust by entering `fn` followed by a function name and a set of parentheses*) pembuat rancangan bakal menentukan atau meramu rupa dari pendefinisian entitas fungsi tipe di parameter `Rust` lewat perlakuan meletakkan bentuk awalan atau (`fn`) dilanjutkan atau lantas dirangkaikan bareng nama dari wujud tipe parameternya lantas sesudah itu ditemani pula di jajaran sepasang parameter kurung pelengkungnya (`parentheses`). Deretan sepasang (The curly brackets tell the compiler where the function body begins and ends) dari parameter tipe kurung yang melengkung menyiratkan parameter instruksi kode ke mesin (compiler) bahwasanya rupa bagian komponen mana mulanya bentuk ragam penempatan rupa di fungsi (`function body begins`) dan titik wujud usai berhentinya / ber-purna `ends`.

Programer diperkenankan atau dibolehkan (*We can call any function we’ve defined by entering its name followed by a set of parentheses*) dengan pemanggilannya pada parameter komponen tipe dari suatu fungsi varian apa juga bentuknya `any function` bila kita rancang secara merdekanya lewat menaruh penyebutan sapaan (`entering its name`) disusul sesudah di tatanannya sebarisan komponen (a set of parentheses). Disebabkan (`Because another_function is defined in the program, it can be called from inside the main function`) parameter fungsi tipe yaitu `another_function` ber-definisikan dan tertata pada rupa wujud komponen rupa (program), tipe parameternya ini pun lantas di daulat berpeluang untuk dapat dipanggil rupa bentuknya sedari di area di tataan bentuk `main` parameter. Jangan luput diamati dan diperiksa kalau kita (Note that we defined `another_function` _after_ the `main` function in the source code; we could have defined it before as well) rupanya menyematkan tipe dari ragam pendefinisian untuk _another_function_ berletak (after / usai) di posisi bawah (setelah) pangkalan penamaan (main function) untuk letak parameter bentuk ragam tataan koding parameter per-skrip / source codenya ini ya lho (in the source code); meskipun pengguna pada dasarnya berkuasa penuh jika mau merancangnya ditempatkan pada rupa letak yang ada di depan parameternya / sebelumnya (we could have defined it before as well). Di kubu kompilator (Rust doesn’t care where you define your functions, only that they’re defined somewhere in a scope that can be seen by the caller) Rust ya nyatanya ia akan cuek secara totalitas tentang urusan peletakkan lokasi rupa (where) mana letak peruntukan pada jajaran definisi `functions` kamu, yang krusial hanyalah (only that they’re) bahwasanya mereka itu resmi terdaptar serta tercetus definisinya dalam suatu cakupan area ruang parameternya sehingga kelak dengan luwes ia (scope that can be) bakalan terlacak keberadaan komponennya sama pihak maupun alat rupa penjemputnya / pen-`caller` (seen by the caller).

Mari wujudkan tataan bentuk proyek (Let’s start a new binary project named _functions_ to explore functions further) wujud di `binary` bentuk varian tataan yang ke-(new) yang diberi sematan parameter judul `functions` demi memuaskan insting peng-galian ekslporasi fungsi (`explore functions further`). Letakkan di rupa parameter (Place the `another_function` example in _src/main.rs_ and run it) tipe wujud (another_function) dan tempatkan pada tataan parameter (src/main.rs) lantas coba untuk laksanakan di *run*. Keluaran laporannya akan (You should see the following output) di hadapkan lewat (output):

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-16-functions/output.txt}}
```

Untaian baris baris di eksekusinya selaras secara sekuens (The lines execute in the order in which they appear in the `main` function) lurus dengan perwujudan dari arah urut urutan komponen (order) per-munculan ia ini menduduki area lingkupan ke fungsi pada parameter tipe `main`. Awalan mulanya (First the “Hello, world!” message prints, and then `another_function` is called and its message is printed) pesan "Hello, world!" tercetak, sejalan waktu parameter `another_function` di proses kelak ber-lalu di panggil ke dalam rupa pengerjaannya, beserta di akhir baris isi dari informasinya segera dimunculkan di pen-cetakkan.

### Parameter (Parameters)

Si peracik komponen program (We can define functions to have _parameters_, which are special variables that are part of a function’s signature) leluasa men-spesifikkan pemosisian parameter pendefinisian di fungsional demi memuat (have parameters), dengan korelasi pengertian perihal komponen berawalan (parameters) yaitu suatu perwujudan (variables) bentuk komponen dengan nilai tipe unik nan khusus yang (are part of a function’s signature) memiliki peran penyokong dari wujud porsi atau potongan ragam untuk komponen pada *function’s signature*. Kalau misal dari wujud elemen fungsi (When a function has parameters, you can provide it with concrete values for those parameters) mengemban nilai di parameter `parameters`, programer lantas sanggup dan punya kekuatan memfasilitasi wujud rupa nilai wujud nyatanya atas bagian rupa parameter terkait secara konkret (`concrete values`). Secara ke-(Technically, the concrete values are called _arguments_, but in casual conversation, people tend to use the words _parameter_ and _argument_ interchangeably for either the variables in a function’s definition or the concrete values passed in when you call a function) teknisan murninya nilai-nilai elemen rupa ke-nyata (`concrete values`) lumrah dilabeli tipe dan disapa dalam nama _arguments_, kendati lantas apatah dari obrolan secara kasual harian keseharian sepertinya orang condong serta sering mendayagunakan label kata rupa _parameter_ plus _argument_ ini pada porsi wujud saling silang-tukar secara ber-gentian atas pelbagai ragam rupa bentuk pen-deklarasian bentuk entitas atau (variables in a function’s definition) atau nilai riil di parameter komponen real yang ditaruh (_concrete values passed in_) bilamana kamu hendak ber-urusan terhadap pemanggil tipe / fungsi (`when you call a function`).

Menitik lanjuti perihal tipe ini (In this version of `another_function` we add a parameter), versi yang dari komponen fungsi `another_function` kita membubuhkan imbuhan komponen dari suatu parameter:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-17-functions-with-parameters/src/main.rs}}
```

Usaha menjajal jalan-pengerjaan tipe untuk wujud pangkalan aplikasi ini (Try running this program; you should get the following output) maka keluaran sejalan di (following output):

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-17-functions-with-parameters/output.txt}}
```

Atribut pen-deklarasian bentuk (The declaration of `another_function` has one parameter named `x`) atas `another_function` menyimpan se-butir perwujudan wujud `parameter` disematkan bentuk pengenal (named x). Penyatuan di rupa wujud komponen nilai (The type of `x` is specified as `i32`) untuk elemen (x) bentuk perawakan penyemat parameternya dimaknai di tataan tipe `i32`. Mana disaat peng-koder menyerahkannya (When we pass `5` in to `another_function`, the `println!` macro puts `5` where the pair of curly brackets containing `x` was in the format string) yakni berparameter isi dari 5 melenggang masuk (in to) ke tataan wujud nama tipe di another_function, wujud `macro println!` menyisipkan komponen (5) tersebut di letak posisi yang sebelumnya terdapat wujud paramater (where the pair of curly brackets containing x was in the format string).

Ke ruang atau seksi pemandu pen-deklarasian fungsi (*In function signatures, you must declare the type of each parameter*), programer (`must`) berkewajiban mencantumkan spesifikasi macam (the type) paramaternya tiap komponen-elemen. Landasan ini (`This is a deliberate decision in Rust’s design`) murni dirancang atas rupa kesengajaan penuh untuk rancang ekosistem `Rust’s design`: Keputusan mengandalkan diwajibkannya pendefinisian rupa (`Requiring type annotations in function definitions means the compiler almost never needs you to use them elsewhere in the code to figure out what type you mean`) bentuk (type) penginisialan atribut atau penyebut di tipe (`function definitions`) mempunyai nilai kepastian di sisi alat penerjemah (`compiler almost never needs you to use them elsewhere`) pada prinsipnya hampir amat tak merengek mengharapkan kepadamu guna mengeksekusi mereka dalam tipe atau posisi letak di skrip rupa-rupa di sudut letak lalin (elsewhere in the code to figure out what type you mean) hanya karena hendak mengulik lalu meyakinkan seperti bentuk rupa poin pada apa (what type) wujud poin parameternya kamu tafsirkan ini. Kompilator (The compiler is also able to give more-helpful error messages if it knows what types the function expects) sangat memancarkan dan mendayagunakan rupa keampuahnnya (`is also able to`) menghasilkan bentuk wujud (more-helpful error messages) pengeluaran lapor permasalahan (error) kian interaktif nan amat memandu dan menolong jika rupa tipe itu tersampaikan di laporannya yang (knows what types) ia nantikan dari pemanggilan dari fungsi tipe-tipe parameter rupa macam wujud itu (`function expects`).

Tatkala me-wujudkan rupa komponen pendefinisian rupa di wujud yang (*When defining multiple parameters, separate the parameter declarations with commas, like this*) jamak rentang berlipat ragam banyak, batasannya lantas mesti membedakan atribut dari rupa wujud parameter tipe pendefinisian memanfaatkan komponen tipe tanda (commas) / bertitik-koma (`like this`):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-18-functions-with-multiple-parameters/src/main.rs}}
```

Implementasi di atas (This example creates a function named `print_labeled_measurement` with two parameters) menghadirkan elemen wujud (function) bertipe `print_labeled_measurement` dipadukan pemanfaatan akan tipe duo bentuk parameternya. Komponen (The first parameter is named `value` and is an `i32`) bentuk ke permulaan yang diberi atribut pengenal nama rupa (value) dipadankan wujud tipe nilainya ke (i32). Sementara (The second is named `unit_label` and is type `char`) elemen (second is named unit_label) parameternya ber-elemen `char`. Paramater fungsi (The function then prints text containing both the `value` and the `unit_label`) tersebut di langkah berikut menghasilkan cetakkan keluaran berupa wujud (containing both the value and the unit_label).

Menghidupkan (Let’s try running this code) baris-baris skrip tadi tentu mudah. Sapu (Replace the program currently in your _functions_ project’s _src/main.rs_ file with the preceding example and run it using `cargo run`) bersih file _src/main.rs_ di pangkalan data proyek milik Anda dengan menyalin tipe rupa wujud pengerjaan hal contoh ini (preceding example) dan uji peroperasionalitasnya bermodal pengetikan tipe instruksi (cargo run):

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-18-functions-with-multiple-parameters/output.txt}}
```

Oleh (Because we called the function with `5` as the value for `value` and `'h'` as the value for `unit_label`, the program output contains those values) karena penggunanya melaksanakan tipe-tipe pemanggilan rupa di fungsinya berwujud parameter nilai dari wujud `5` demi mengisi pangkalan tipe (value for value) lantas rupa abjad ke `h` untuk wujud tataan muatan bagi wujud pada label ke tipe parameter `unit_label`, hal hasil di wujud eksekusi (program output contains those values).

### Statement (Pernyataan) dan Expression (Ekspresi)

Parameter dari elemen peng-isian bentuk `function` (`Function bodies are made up of a series of statements optionally ending in an expression`) berdiri serta tersusun di tipe perwujudan wujud deretan-deretan (series) rupa parameter elemen atau rentetan baris `statements` lantas (optionally ending) bisa juga opsional saja dia menutup pergerakan bentuk parameternya memanggil pada `expression`. Sampai detik (`So far, the functions we’ve covered haven’t included an ending expression, but you have seen an expression as part of a statement`) di poin ke rupa waktu hal sekarang, jajaran di tipe-tipe rupa (functions) mana yang sedari lalu dikuliti rupa-rupanya sejujurnya tak (`haven’t included`) melingkupi atau mengandung suatu perawakan rentetan nilai `ending expression`, cuman kamu pastinya sudah (but you have seen) melenggang dan melirik tipe parameter suatu rentetan tipe `expression` dari bagian wujud cuilan parameter dari tipe di `statement`. Lantaran bahasa (Because Rust is an expression-based language, this is an important distinction to understand) untuk pemrograman dari ekosistem garapan Rust mendayagunakan rupa sistem model bahasa rupa basis elemen bertitik berat ekspresi (expression-based language), perihal beda wujud (`distinction`) rupa komponen tipe paramater sangat esensial dan (important distinction to understand). Beberapa (Other languages don’t have the same distinctions, so let’s look at what statements and expressions are and how their differences affect the bodies of functions) bahasa berjenis tipe program rancang lainnya tak mengindahkan rupa-rupa di (same distinctions), dengan itu rasanya asyik memeriksa wujud atas `statements` parameter macam dan rentangan `expressions` lantas di bagaimana (and how their differences affect the bodies of functions).

- _Statements_ (Pernyataan) mewakili rupa dari (are instructions that perform some action and do not return a value) susunan per-instruksian wujud koding parameter di tipe bentuk penjalanan eksekutor instruksi yang berfungsi menggarap sebagian peran (some action) tak tapi tak sudi menghasilkan (do not return a value).
- _Expressions_ (Ekspresi) menghasilkan dan mengevaluasi ke komponen rupa (evaluate to a resultant value).

Jajal pantau peragaannya (Let’s look at some examples).

Sesungguhnya pemrogram telah (`We’ve actually already used statements and expressions`) menjajal tipe di parameternya. Penciptaan atas bentuk (`Creating a variable and assigning a value to it with the let keyword is a statement`) elemen penataan komponen beserta tipe parameter ke variasi variabel lantas juga pemakaian peng-isian (assigning a value) paramater wujud lewat fungsional atau atribut parameternya yakni `let` secara utuh adalah sebuah perwujudan `statement`. Dipersaksikan di dalam parameter Listing 3-1, barisan (In Listing 3-1, let y = 6; is a statement).

<Listing number="3-1" file-name="src/main.rs" caption="Bentuk deklarasi tipe komponen pada wujud `main` yang menyelipkan bentuk tipe setunggal `statement`">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-01/src/main.rs}}
```

</Listing>

Sederet per-definisian atas wujud bentuk di (Function definitions are also statements; the entire preceding example is a statement in itself) ini sama rupa hal jua merupakan `statements`; sederet dan ke-banyak rupa di tataan ini pun ya berwujud elemen (statement). *(Secepatnya kelak di waktu (*As we’ll see shortly*), memproses perlakuan dan memicu metode atas wujud rupa `function` bukannya merupakan bentuk tipe `statement` ya!)*

Sebaris paramater tipe (*Statements do not return values*) tidak sudi (`do not return values`). Maka (Therefore, you can’t assign a let statement to another variable, as the following code tries to do; you’ll get an error), para pen-skrip koding tentu haram (`you can’t`) menyandarkan penulisan pen-isian (assign a let statement) menaruh perlakuan ke elemen ke tipe pengisian yang ada buat atribut lain lho, contoh di eksekusi rupa parameter tipe percobaan untuk (as the following code tries to do) mengeksekusinya berikut ini memunculkan `error`:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-19-statements-vs-expressions/src/main.rs}}
```

Kapan waktu dieksekusi rupa rentangan di (When you run this program, the error you’ll get looks like this), ya laporannya (error you’ll get looks like this):

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-19-statements-vs-expressions/output.txt}}
```

Bagian tataan parameter (`The let y = 6 statement does not return a value, so there isn’t anything for x to bind to`) komponen skrip berwujud tipe *statement* ogah meng-oper balik (does not return) entitas (a value), alhasil ya tiada satupun rupa bentuk elemen (there isn’t anything for `x` to bind to). Perihal (`This is different from what happens in other languages, such as C and Ruby, where the assignment returns the value of the assignment`) wujud di poin paramater beginilah letak titik dari tataan perbedaan yang signifikan akan fenomena perwujudan pada pelbagai ragam varian ranah wujud tipe perangkaian bahasa semacam (`C and Ruby, where the assignment returns the value of the assignment`). Mengadopsi rupa (In those languages, you can write `x = y = 6` and have both `x` and `y` have the value `6`; that is not the case in Rust) komponen di tipe perwujudan sistem-sistem pemrograman lain semacam di, koder dengan leluasa me-nulis rupa skrip tipe di wujud (`x = y = 6`) di mana mengumpulkan tipe duo entitas tersebut agar (have both) rupa parameternya mempunyai nilai isian sama dari (value 6); sementara keadaan tersebut merupakan fungsional tipe yang (not the case in Rust) tak kan terjadi.

Wujud tipe dari _Expressions_ (*Expressions evaluate to a value and make up most of the rest of the code that you’ll write in Rust*) menguraikan secara mengevaluasinya dengan perawakan berujung menghasilkan pundi per-poin yang rupa nilainya bakal memadati dan menyelimuti wujud dari ranah skrip (code that you’ll write in Rust) program koding tersebut kelak lho. Amatilah pemisalan untuk eksekusi hitungan dari rentangan (`Consider a math operation, such as 5 + 6, which is an expression that evaluates to the value 11`) macam-macam misal ini (`5 + 6`), ini merupakan rupa paramater dari `expression` lantas meretas / (evaluates to the value 11). Paramater (Expressions can be part of statements: In Listing 3-1, the `6` in the statement `let y = 6;` is an expression that evaluates to the value `6`) jenis di bentuk model `Expressions` memampukan menjadi cuilan dari elemen (`part of statements`): Perhatikan di tataan (In Listing 3-1), ada nominal 6 yang di komponen `statement let y = 6;` yang sebenarnya merupakan (`is an expression that evaluates to the value 6`). Rupa (Calling a function is an expression) tipe yang mengeksekusi parameter `function` pun dipandang bentuk rupa (expression). Parameter tipe pemicu atau eksekutor _macro_ ini sama saja. Ragam varian wujud ruang blok area cakupan ke-(new) diproduksi atas rentangan paramater (`curly brackets`) berwujud lengkung adalah contoh untuk `expression`:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-20-blocks-are-expressions/src/main.rs}}
```

Komponen dari tipe (*This expression*):

```rust,ignore
{
    let x = 3;
    x + 1
}
```

(is a block that, in this case, evaluates to 4) di wujud (block that, in this case, evaluates to 4). Rupa (That value gets bound to `y` as part of the `let` statement) elemennya diletakkan dengan pengikatan wujud (`gets bound to y`) dan terakumulasi jadi wujud cuilan atas (part of the let statement). Amati seksama perihal rupa paramater komponen pada rupa tipe `x + 1` tanpa imbuhan (without a semicolon at the end, which is unlike most of the lines you’ve seen so far) titik koma berbaris sesudah akhir posisi poin wujud elemen tersebut, perihal inilah menonjolkan (unlike most of the lines you’ve seen so far) di ekosistem perlakuan dari (*expressions*). Bentukan ini dari rupa parameter wujud di parameter tipe elemen komponen (Expressions do not include ending semicolons) tak di sematkan perawakan (ending semicolons). Andaikata pengguna mencoba menambah rupa elemen penempatan titik koma di (If you add a semicolon to the end of an expression, you turn it into a statement, and it will then not return a value) paramater di pojok bagian pamungkas belakang letak di tipe wujud entitas *expression*, dengan otomasi perihal ini merombak / mentranformasi entitas (*turn it into a statement*) sehingga seutuhnya gagal mentranformasi dirinya ke (and it will then not return a value). Camkan (Keep this in mind as you explore function return values and expressions next) teguh ini selalu dalam mengawal perjalanan keliling ekslplorasi (as you explore function return values and expressions next) berikutnya lho kawan!

### Fungsi yang Memberikan Nilai Kembalian (Functions with Return Values)

Deretan ragam di komponen `Functions` (Functions can return values to the code that calls them) mempunyai kapasitas guna membalikkan bentuk dari tipe di nilai operannya ke entitas atau modul komponen skrip paramater pangkalan (code that calls them). Modifikator program (*We don’t name return values, but we must declare their type after an arrow (->)*) tiada diwajibkan menjajali dan membubuhkan parameter pada atribut `return values` menggunakan nama (`don’t name return values`), namun yang perlu ditekankan bahwasanya pendefinisian rupa (`we must declare their type`) atas (after an arrow) `->`. Pada koding milik Rust (`In Rust, the return value of the function is synonymous with the value of the final expression in the block of the body of a function`), untuk (return value of the function is synonymous with the value of the final expression) secara prinsip sinkronisasi atau padanan sepadan dan mirip (with the value of the final expression) terhadap (final expression) di batasan wujud area rentangan (in the block of the body of a function). Parameter (*You can return early from a function by using the return keyword and specifying a value, but most functions return the last expression implicitly*) pangkalan bisa didorong paksa buat (return early from a function by using the return keyword) kembali di fase muka dari `function` dan dibantu penyemat fungsional / keyword (return) plus juga menjabarkan nilainya (and specifying a value), namun lumrah dan banyak yang parameternya lantas (most functions return the last expression implicitly) dipanggil kembali wujud rupa (the last expression) di fase diam (implicitly). Ini salah sampel-contoh untuk rupa (Here’s an example of a function that returns a value):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-21-function-return-values/src/main.rs}}
```

Perawakan dari rentangan tipe-tipe di paramater ini bersih melompong nihil komponen rupa dari bentuk (There are no function calls, macros, or even let statements in the five function—just the number 5 by itself) parameter di `function calls`, bentuk pada wujud (`macros`), maupun ke (`let statements`) paramater pangkalan buat `five function`, hanya sebidang angka di (5 by itself). Inilah bentuk perwakilan yang terbilang sah secara total (`That’s a perfectly valid function in Rust`). Simak perawakan kalau (Note that the function’s return type is specified too, as `-> i32`) untuk `return type` turut juga dipatri spesifikasi untuk tipe penunjangnya (`as -> i32`). (Try running this code; the output should look like this) lantas cek di *output*-nya:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-21-function-return-values/output.txt}}
```

Rupa wujud atau parameter di (The 5 in five is the function’s return value, which is why the return type is i32) tipe nilai entitas 5 pada elemen pangkalan di ragam `five` difungsikan mewujudkan entitas yang ditarik perwakilannya (*function’s return value*), akibat rupa inilah mendalangi dan memicu penetapan rupa parameter baliknya yaitu memakai varian jenis tipe parameternya di `i32`. Telusuri di (*Let’s examine this in more detail*) parameter lebih jauh, dan (There are two important bits): Untuk sisi ke (First, the line let x = five(); shows that we’re using the return value of a function to initialize a variable) poin awalan per-poinan baris pada parameter baris untuk di *let x = five();* memperagakan wujud rupa yang di (`shows that we’re using the return value of a function to initialize a variable`). Sebab untuk tipe entitas ke (Because the function five returns a 5, that line is the same as the following) fungsi bernama rupa (five) sanggup meng-ekstrak (5), lantas tipe barisan pada rentetannya setara dan serupa layaknya model rupa jajaran rentangan di barisan belakangnya (the following):

```rust
let x = 5;
```

Di rupa di sisi yang (Second, the five function has no parameters and defines the type of the return value, but the body of the function is a lonely 5 with no semicolon because it’s an expression whose value we want to return) parameter kedua wujud rupa parameternya (five function) wujudnya kosong elemen pendamping di sisinya (no parameters) lalu mendefinisikan pangkalan spesifik di (type of the return value), tapi parameter komponen blok di (the body of the function is a lonely 5 with no semicolon because it’s an expression whose value we want to return) menyendiri saja yaitu rupa elemen nominal `5` wujud dan parameter tak pakai imbuhan penutup (semicolon) dikarenakan ia tipe dari paramater wujudnya yaitu rupa komponen entitas parameter (`an expression whose value we want to return`).

Jajal model wujud tipe pengandaian pemisalan yang se-varian lagi (Let’s look at another example):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-22-function-parameter-and-return/src/main.rs}}
```

Menghidupkan komponen paramater ini menghasilkan dan mencuatkan (`Running this code will print The value of x is: 6`). Tapi rupa apa gerangan akibat seandainya kita menyelinapkan paramater atribut tanda titik koma ke belakang parameter (But what happens if we place a semicolon at the end of the line containing x + 1, changing it from an expression to a statement) tipe barisan wujud komponen yang di dalamnya (`containing x + 1`), dari wujud memindahkan status fungsional model di ranah ragam (*an expression to a statement*)?

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-23-statements-dont-return-values/src/main.rs}}
```

(Compiling this code will produce an error, as follows) perawakan yang dikompilasi pun menterjemahkan ke ranah eror:

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-23-statements-dont-return-values/output.txt}}
```

Tipe peringatan dari galat yang spesifik ini rupa-rupanya (The main error message, mismatched types, reveals the core issue with this code), (`mismatched types`), menyikap dalang sesungguhnya di paramater (core issue with this code). Rancangan dari tipe parameter ini (The definition of the function plus_one says that it will return an i32, but statements don’t evaluate to a value, which is expressed by (), the unit type) per-pendefinisian ragam fungsi di entitas paramater komponen di `plus_one` merujuk dan mencatat (`it will return an i32`), namun di rupa wujud parameter tipe (`statements don’t evaluate to a value`), direpresentasikan (expressed by ()), paramater tipe wujud *unit type*. Dengan begitu tak lantas satupun diserap kembali nilai opernya baliknya (Therefore, nothing is returned, which contradicts the function definition and results in an error), wujud dari operasional tersebut menumbuk perentetan rupa rancangan dari paramater entitas tipe (function definition and results in an error). Menghadapi di (In this output, Rust provides a message to possibly help rectify this issue: It suggests removing the semicolon, which would fix the error) pangkalan luaran ini, mesin (Rust) mengamini pencerahan dengan pertolongan saran bantuan demi memperbaiki kecacatan sistem atau (rectify this issue): Yakni, mesin komputasinya sangat mengharap pendeletan atau penghapusan rupa komponen bertipe atau wujud (removing the semicolon), hal demikian kelak mampu menjadi pamungkas dari galatnya atau (`fix the error`).

{{#quiz quizzes/ch03-03-functions-sec1-parameters.toml}}

{{#quiz quizzes/ch03-03-functions-sec2-expressions.toml}}

