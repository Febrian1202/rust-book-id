## Alur Kontrol (Control Flow)

Kemampuan untuk mengeksekusi parameter baris instruksi skrip dan program bergantung pada apakah (*depending on whether*) prasyarat kondisi kondisionalnya bersifat benar atau _true_ dan wujud kemampuannya untuk menjalankan instruksi atau rentetan kode tertentu (*run some code*) secara berulang *(repeatedly)* ketika prasyarat kondisional masih (true are basic building blocks in most programming languages) bernilai benar *true*, merupakan parameter fundamental krusial dasar bagi nyaris sekumpulan arsitektur tipe pemrograman bahasa komputer (*in most programming languages*). Sejumlah model konstruksi elemen wujud kontrol parameter `The most common constructs that let you control the flow of execution of Rust code are if expressions and loops` yang sangat populer (yang fungsinya meretas aliran kontrol lalu lintas penjalanan/ *control the flow of execution*) di arsitektur komponen bahasa tim programer *Rust* yakni rupa perlakuan (*if expressions and loops*), ragam *ekspresi if* dan *perulangan (loops)*.

### Ekspresi `if` (if Expressions)

Ragam paramater perawakan tipe ekspresi `if` (`An if expression allows you to branch your code depending on conditions`) memberi kebebasan luwes guna mengarahkan rupa tipe tatanan dari *percabangan baris blok di ranah kodenya* / (_branch your code_) menurut referensi parameter dari kondisional prasyarat pengadaian (`conditions`). Peng-kode senantiasa (_You provide a condition and then state, “If this condition is met, run this block of code. If the condition is not met, do not run this block of code.”_) harus menjabarkan prasyarat spesifik (provide a condition) lantas diikuti perintah yang mana mengatakan bentuk _state_, "Andai jajaran pemenuhan wujud prasyarat (_condition is met_) telah lunas digapai, laksanakan dan tolong jalankan area barisan ruang komponen ini. Umpama tipe persyaratannya ternyata gagal digapai atau berstatus _is not met_, abaikan _do not run this block of code_ penjalanan eksekusi pada wujud rentetan operasi kodenya."

Buat tatanan ruang proyek baru (*projects directory to explore the if expression*) untuk diolah di pengamatan operasional *if expression*. Lewat koding file perangkaian berparameter bentuk di rupa (`src/main.rs`) berikan isian tipe barisan pengetikan koding *(input the following)*:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/src/main.rs}}
```

Seluruh rupa perwujudan tipe ekpresi *if* (`All if expressions start with the keyword if, followed by a condition`) selalu dipelopori penyematan wujud panggilan perawakan lewat *keyword* kata unik bernamakan `if`, lantas menyusul dibuntuti belakangnya *(followed by a condition)* persyaratannya. Pada perawakan rupa *kasus ini*, pengecekan prasyarat kondisional ditujukan memverifikasi atau menilik apakah tidak atau nilai varibel `number` *(whether or not the variable number has a value less than 5)* bernominal dimensi lebih sedikit (kecil) dari parameter angka `5`. Para programer menempatkan tatanan *(We place the block of code to execute if the condition is true immediately after the condition inside curly brackets)* rupa barisan tipe blok untuk dieksekusi sedemikian umpama rupa di perwujudan *(condition is true)* prasyaratnya valid (*true*) tanpa dibatasi *sekat jarak* (immediately) tepat dari parameter wujud *(after the condition inside curly brackets)* kondisionalnya yang dipagari tersembunyi tipe di (`curly brackets`). Rentangan area ruangan blok rentetan baris yang dikorelasikan (*Blocks of code associated with the conditions in if expressions are sometimes called arms, just like the arms in match expressions that we discussed in the "Comparing the Guess to the Secret Number" section of Chapter 2*) atau disandingkan tipe per-pengadaian `conditions in if expressions` ekspresi *if* umumnya disebut selaku `arms` *atau* porsi cabang rengkuhan (*lengan*), selayaknya komponen *arms* pangkalan dalam tipe ragam ekspresi tatanan (`match expressions`) mirip ulasan kita di ranah tipe sesi ulasan parameter ["Membandingkan Tebakan Dengan Angka Rahasia"][comparing-the-guess-to-the-secret-number]<!-- ignore --> dalam (section of) rentangan materi *bab 2*.

Apabila ia hendak, (*Optionally, we can also include an else expression, which we chose to do here, to give the program an alternative block of code to execute should the condition evaluate to false*) si *programmer* bisa pula *(optionally)* meletakkan model wujud imbuhan `else expression` (dan di wujud simulasi di sini *(here)* kita menjadikannya nyata disertakan), untuk menyediakan alternatif blok barisan tipe penempatan rupa di *(alternative block of code to execute)* skrip pengoperasi semisal kondisional dievaluasi rupa *berbuah nilai kegagalan alias `false`*. Bilamana pengguna luput dan enggan (*If you don’t provide an `else` expression and the condition is `false`, the program will just skip the `if` block and move on to the next bit of code*) melampirkan parameter bentuk dari (_else expression_) lantas kondisionalnya gagal divalidasi atau membuahkan wujud parameter tipe _false_, program akan melenggang dan melewati parameter pangkalan wujud dari *(if block)* rentetan operasi parameter dan langsung lompat meneruskan menuju kepingan instruksi *kode* rupa setelahnya *(move on to the next bit of code)*.

Coba eksekusilah operasional aplikasinya (Try running this code; you should see the following output):

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/output.txt}}
```

Mari bereksperimen dengan merevisi rupa *(Let’s try changing the value of number to a value that makes the condition false to see what happens)* isian ukuran wujud angka tipe *variabel* `number` kepada wujud angka yang menihilkan prasyarat alias gagal dipenuhi (false) agar bisa mengetahui apa lantas fenomena perlawanannya (to see what happens):

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/src/main.rs:here}}
```

Eksekusi sekali lagi lalu intip rupa hasil akhirnya (look at the output):

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/output.txt}}
```

Sangat krusial direnungkan juga di tandai bahwasanya tatanan *(It’s also worth noting that the condition in this code must be a bool)* tipe nilai wujud pengadaian / syarat kondisional (*condition*) harus dan dilarang lari *(must be a `bool`)* atau *(wajib)* mendaulat dirinya bertipe _boolean_ (*`bool`*). Apabila prasyaratnya wujudnya berbelok (_If the condition isn’t a `bool`, we’ll get an error_), hal tak diinginkan alias (*error*) pastilah (*we’ll get*) di raup. Misalnya seumpama kamu (*For example, try running the following code*) iseng menggarap pangkalan tipe skrip uji coba di (try running the following code):

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/src/main.rs}}
```

Parameter wujud pengadaian `if` *(The if condition evaluates to a value of 3 this time, and Rust throws an error)* tereksekusi kemudian menghasilkan tipe luaran *(evaluates to a value of 3 this time)* berupa tipe dimensi parameter angka di posisi `3` di waktu percobaannya sekarang ini, alhasil lalu sistem instrumen tipe eksekusi pun muntab dan (*Rust throws an error*) melemparkan kesalahan tipe lapor (error):

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/output.txt}}
```

Kesalahan pada wujud pesan *galat* (*The error indicates that Rust expected a bool but got an integer*) menandakan bahwa di tipe pemakaian alat *Rust* mengharapkan di-pasok *bool* tetapi dihadapkan pada tatanan (integer). Bertolak belakang dengan banyak perangkaian sistem arsitek parameter (Unlike languages such as Ruby and JavaScript, Rust will not automatically try to convert non-Boolean types to a Boolean) komponen bahasa pemrograman layaknya semacam *Ruby* serta *JavaScript*, sistem perancang dari alat buatan *Rust* tiada memfasilitasi otomasi dan tidak senantiasa (_not automatically try to convert_) mengubah rupa tipe paramater *selain dari Boolean / non-Boolean types* lantas diterjemah dan ditransformasikan (convert) mengarah bertipe wujud tipe *Boolean*. Pemakainya wajib berlaku (`You must be explicit and always provide if with a Boolean as its condition`) eksklusif mendetail (*must be explicit*) lantas jangan alfa (*always provide*) menjodohkannya wujud `if` digandengkan tipe wujud *Boolean* buat disetel perawakan rupa *condition*-nya. Andai (*If we want the if code block to run only when a number is not equal to 0, for example, we can change the if expression to the following*) sang pemrogram punya tuntutan di tatanan blok baris pada *if* untuk diretas (*to run*) saat *satu satunya* (only) jika si wadah rupa nomer secara eksklusif nilai aslinya (`number`) tidak mencerminkan bilangan kosong (not equal to 0) semisal, tipe parameternya koder memiliki keleluasaan melakukan kustomisasi memodif _if expression_-nya mengadopsi rupa (expression to the following):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-29-if-not-equal-0/src/main.rs}}
```

Eksekusinya tipe perintah paramater dan peng-kompilan (`Running this code will print number was something other than zero`) hal baris instruksinya bakal mengeluarkan tipe tulisan tercetak yang di wujud `number was something other than zero`.

#### Menangani Kondisi Berganda Melalui `else if` (Handling Multiple Conditions with else if)

Pengguna bisa saja memadankan pemakaian macam rupa (*You can use multiple conditions by combining if and else in an else if expression*) berbagai berlipatnya varian tipe syarat kondisional (multiple conditions) memadukan bersama tipe kombinasi `if and else` di rupa paramater pada wujud wadah pangkalan tipe `else if expression`. Sebagai permisalan wujud berikut ini:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/src/main.rs}}
```

Koding eksekutor pada rupa tipe perwujudan *(This program has four possible paths it can take)* program ini punya kapasitas parameter ke *empat cabang rute kemungkinan di tataan (four possible paths)* alurnya. Usai meretas dan memulainya parameter di (*After running it, you should see the following output*):

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/output.txt}}
```

Tatkala proses ini *(When this program executes, it checks each if expression in turn and executes the first body for which the condition evaluates to true)* berjalan, aplikasi secara berkala memverifikasi tipe dari seluruh (*checks each*) rupa macam ekspresi dari tipe *if* dengan jalan melangkah urut (*in turn*) lantas memantik penjalanan rupa tipe ke porsi blok *(the first body)* paling awalan (*first*) yang dari persyaratan nilai pengadaian (*for which the condition evaluates to true*) mendatangkan status *true*. Pahamilah jikalau (*even though 6 is divisible by 2, we don’t see the output number is divisible by 2, nor do we see the number is not divisible by 4, 3, or 2 text from the else block*) secara utuh padahal angka parameter dimensi di (`6`) ya sejatinya mulus mulus saja lho membaginya utuh dan tak ber-sisa oleh (`2`), tapi kenapa toh (we don’t see) pesan tercetak rupa outputnya nihil parameter keluaran teks `number is divisible by 2`, dan begitu pun untuk balasan pen-cetakkan tidak bakal (nor do we see) menampilkan luaran rupa (`the number is not divisible by 4, 3, or 2`) bertipe huruf (_text_) sedari jangkauan modul *else*. Hal fenomena rupa (*That’s because Rust only executes the block for the first true condition, and once it finds one, it doesn’t even check the rest*) sedemikian wujudnya itu muncul tersebab instrumen sistem (Rust) cuman di rupa wujud mematuhi perintah pengawalan tatanan (only executes the block) peruntukkannya pada peng-eksekusian baris (the block for the first true condition) tipe prasyarat pertama kalinya beroleh status wujud sahih (*first true*), dan saat ia temukan (and once it finds one), lantas ia (it doesn’t even check the rest) abai tak berselera (it doesn’t even check) repot menyigi bagian pengkondisian (*the rest*) selanjutnya!.

Pendayagunaan pemakaian sekuen ekpresi `else if` *(Using too many else if expressions can clutter your code, so if you have more than one, you might want to refactor your code)* secara jor-joran dan tumpang tindih terlampau melimpah menyebarkan kebingungan keruwetan / (*clutter your code*), sehingga andaikan punya wujud rupa melebihi rupa wujud satu paramater tipe *kondisional*, disarankan bagimu mendayagunakan rupa pemanfaatan ke (`refactor your code`). [Bab 6] memaparkan komponen paramater nan (Chapter 6 describes a powerful Rust branching construct called match for these cases) tangguh handal dari wujud alat atau wujud komponen pemisah bercabang (_branching construct called match_) di tataan-tataan model permasalahan tersebut.

#### Mendayagunakan `if` ke Bentuk Rentang Peruntukkan Pernyataan tipe `let` (Using if in a let Statement)

Karena tipe parameter fungsionalitas ekspresi di komponen _if_ pada hakekat rupa bentuk parameternya wujud tipe di *expression* *(Because if is an expression)*, koder sanggup memanfaatkan wujud `if` (we can use it on the right side of a let statement to assign the outcome to a variable, as in Listing 3-2) disematkan di sebelah bagian sisi *paling kanan* (*right side of a let statement*) rentetan barisan _statement_ (*pernyataan*) untuk diisikan hasil nilai `return` (outcome to a variable) operasinya ke rujukan variabel komponen, seperti tersaji pada wujud (*as in Listing 3-2*):

<Listing number="3-2" file-name="src/main.rs" caption="Menetapkan bentuk perwujudan data di (Assigning the result of an if expression to a variable)">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-02/src/main.rs}}
```

</Listing>

Komponen elemen di parameter penamaan variabel rupa `number` secara kelak paramater berjalannya digandeng (bound) agar bersinergi ke wujud berisikan entitas dengan mendasar atas hasil keluaran di (if expression). Jalankan kode eksekusi tipe parameter rupa ini buat niteni apa perubahannya:

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-02/output.txt}}
```

Selalu ingat jikalau perihal bentuk seksi wujud dan jajaran bagian blok di (*Remember that blocks of code evaluate to the last expression in them*) kode senantiasa tereksekusi membalikkan atau me-evaluasi dari bentuk wujud nilai baris akhir di penulisan skrip tipenya (*evaluate to the last expression in them*), rupa untuk elemen entitas wujud nilai numeriknya pada paramater pun merupakan rupa wujud *(and numbers by themselves are also expressions)* *expressions*. Pada pangkalan parameter wujud hal saat ini di per-kasus (In this case, the value of the whole if expression depends on which block of code executes), rupa nominal isi dari keseluruh perangkai dan jajar wujud ekspresi *if* itu murni dipatok sejalan dengan tataan di jajaran mana program itu aktif _executes_. Wujud inilah me-nyampaikan makna rupa rentangan nilai ber-kapabilitas serta parameter dengan (This means the values that have the potential to be results from each arm of the if must be the same type; in Listing 3-2, the results of both the if arm and the else arm were i32 integers) yang bisa mendatangkan rupa kembalian baliknya atas seantero rupa jajaran dan lengan tipe / varian *if* secara harfiah *must be* seragam parameter datanya tipe (the same type); dan ke wujud (Listing 3-2, the results of both the if arm and the else arm were i32 integers). Apatah jenis tipenya berselisih secara perawakan / berlainan tipenya (If the types are mismatched, as in the following example, we’ll get an error), semacam tipe macam contoh, eror di tangan:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-31-arms-must-return-same-type/src/main.rs}}
```

(When we try to compile this code, we’ll get an error) Sewaktu di wujud tahapan modifikator me-nyoba untuk eksekutor tipe _compile_ kode rupa tataan komponen program hal di, galat diraih. Parameter di paramater entitas lengan tipe wujud (The if and else arms have value types that are incompatible, and Rust indicates exactly where to find the problem in the program) pada nilai-nilai parameter tersebut berwujud rentetan di rupa variannya sungguhlah saling (incompatible), Rust menyingkap celahnya rupa-rupa di mana di titik pastinya tipe-tipe wujud komponen (problem in the program):

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-31-arms-must-return-same-type/output.txt}}
```

(The expression in the if block evaluates to an integer, and the expression in the else block evaluates to a string) Perangkai dari wujud ekspresinya pada tatanan pangkalan modul blok _if_ meresolusi komponen ke integer, plus rupa dari tipe rentang ke di modul wadah _else_ lantas terevaluasi atau ditafsir dalam wujud model perawakan tipe komponen (`string`). (This won’t work, because variables must have a single type, and Rust needs to know definitively at compile time what type the number variable is) Koding tak melanglang operasional, karena (_because_) wujud parameternya atribut komponen wujud entitas / variabel senantiasa berhak atas tipe dengan _single type_ (tipe secara mutlak setunggal saja), lantas (`Rust needs to know definitively at compile time what type the number variable is`). Sadarnya si kompilator rupa data (Knowing the type of number lets the compiler verify the type is valid everywhere we use number) atas parameter komponen rupa penampungan membebaskannya (`lets the compiler`) supaya lantas ber-validasi mensahkan kelayakan (valid everywhere we use number). `Rust` tentulah (Rust wouldn’t be able to do that if the type of number was only determined at runtime; the compiler would be more complex and would make fewer guarantees about the code if it had to keep track of multiple hypothetical types for any variable).

### Pengulangan Menggunakan Loop (Repetition with Loops)

Menghadirkan eksekusi perintah baris secara lebih dari satu kali (*often useful to execute a block of code more than once*) dalam jajaran blok baris komponen itu sangatlah berdaya guna. Supaya kelak tercapai tujuan fungsional demikian rupa (For this task, Rust provides several loops, which will run through the code inside the loop body to the end and then start immediately back at the beginning), wujud kompilasi ini menyediakan sejumlah perwakilan _loops_ / perulangan, kelak hal fungsional rupa variasi tatanan tersebut bertugas mengulang *berkeliling menelusup dari ujung* parameter beroperasinya (inside the loop body) rupa dalam paramater _loop_ sehingga *ke titik penghujungnya* (to the end) kemudian sedetik di posisi yang (and then start immediately) *balik ke titik awalan beroperasi lagi* (back at the beginning). Bereksperimen (To experiment with loops, let’s make a new project called loops) pada koding _loops_, buat direktori _loops_ baru.

(Rust has three kinds of loops: loop, while, and for) Ada 3 wujud macam perulangan di parameter ini: di antaranya, tipe _loop, while_, lantas tipe *for*. Monggo kita tes jajal (*Let’s try each one*).

#### Menjalankan Ulang Koding Menggunakan `loop` (Repeating Code with loop)

Keyword `loop` mensyaratkan kepada komponen (*The loop keyword tells Rust to execute a block of code over and over again either forever or until you explicitly tell it to stop*) Rust buat *menjalankan eksekusi modul operasi di barisan* blok rentangan *secara terus menerus perulangan tanpa wujud pangkalan henti* yang secara rupa kekal / perulangan abadi (`forever`) atau sampai pengguna *memberitahu / memerintahkan* sistem (until you explicitly tell it to stop).

Di pengibaratan rupa tipe contoh ini (As an example, change the src/main.rs file in your loops directory to look like this), sesuaikan pada parameter rupa wujud skripnya menjadi *gini*:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-loop/src/main.rs}}
```

Ketika (When we run this program, we’ll see again! printed over and over continuously until we stop the program manually) program ini bekerja, rupa hasil di *again!* menyelimuti tampilan dan layar *terus menerus / printed over and over continuously* selama *tak diputus koneksinya di* manual. (Most terminals support the keyboard shortcut ctrl-C to interrupt a program that is stuck in a continual loop) Kebanyakan dari perawakan antarmuka wujud CLI *(terminals)* mensokong perintah fungsi rentangan potong-pintasan papan tombol (`keyboard shortcut`) <kbd>ctrl</kbd>-<kbd>C</kbd> untuk *merampas paksa serta menyetop aplikasi program* (`interrupt a program`) yang malah mandeg serta terjerembab (`that is stuck in a continual loop`). Ayo (*Give it a try*):

<!-- manual-regeneration
cd listings/ch03-common-programming-concepts/no-listing-32-loop
cargo run
CTRL-C
-->

```console
$ cargo run
   Compiling loops v0.1.0 (file:///projects/loops)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.08s
     Running `target/debug/loops`
again!
again!
again!
again!
^Cagain!
```

Parameter pencerminan tanda simbol `^C` menghadirkan (The symbol ^C represents where you pressed ctrl-C) dan mewakili rupa letak parameter pengguna di (*pressed ctrl-C*).

Anda kemungkinan besar dihadapkan dengan (*You may or may not see the word again! printed after the ^C, depending on where the code was in the loop when it received the interrupt signal*) rupa hasil pemunculan teks parameter kata _again!_ dan tercetak di depan `^C` maupun (*may not see*) *tak melihatnya sama sekali*, itu pun parameter perihal kondisinya dipengaruhi (*depending on*) tempat operasi barisan mana prosesnya itu pas *menerima interupsi signalnya*.

Untungnya, ada jalan terang rupa metode pengerjaan (*Fortunately, Rust also provides a way to break out of a loop using code*) *bawaan Rust* demi memutus *program rentang _loop_* via sarana kode. Programer diperbolehkan (*You can place the break keyword within the loop to tell the program when to stop executing the loop*) untuk memanggil dan menitipkan (*place*) kata unik instruksional *break* *di parameter `loop`*-nya untuk mengirim *perintah pada* (`program when to stop executing the loop`). Masih segar di ingatan pengguna jika tempo waktu lampau pernah (*Recall that we did this in the guessing game in the "Quitting After a Correct Guess" section of Chapter 2 to exit the program when the user won the game by guessing the correct number*) meretas *program tebakan angkanya* di Bab 2 pada segmen ["Berhenti Setelah Tebakan yang Benar"](ch02-00-guessing-game-tutorial.html#quitting-after-a-correct-guess).

(We also used continue in the guessing game, which in a loop tells the program to skip over any remaining code in this iteration of the loop and go to the next iteration) Koder telah memboyong bentuk `continue` dari bentuk dan simulasi yang peruntukannya di sana (*which in a loop tells the program*) memerintahkan agar *komputer meloncat melewati* (`skip over any remaining code in this iteration of the loop`) dan meniadakan sisa *kode-kode rentangan pengoperasiannya dan bersiap (and go to the next iteration)*.

#### Nilai Kembalian pada Rupa Loop (Returning Values from Loops)

Satu variasi perihal pemakaian di (*One of the uses of a loop is to retry an operation you know might fail, such as checking whether a thread has completed its job*) operasional *loop* yakni dimanfaatkan guna *meng-eksekusi percobaan ulang* (`retry an operation`) buat wujud *tipe rentetan pengoperasian tertentu yang mana koder mengendus probabilitasnya bakal gagal dieksekusi / `you know might fail`*, misalnya mengecek (*such as checking whether a thread has completed its job*). Di tipe parameternya rupa kondisi (*You might also need to pass the result of that operation out of the loop to the rest of your code*) itu barangkali kamu harus *mengoper* (*pass the result of that operation out*) tipe di perolehan operasinya menerabas ke (*out of the loop*) buat ditransfer menjurus (*to the rest of your code*). Supaya parameternya tereksekusi dengan ini (*To do this, you can add the value you want returned after the break expression you use to stop the loop; that value will be returned out of the loop so that you can use it, as shown here*), cukup cantumkan besaran nilai data di akhir belakang *parameter _break_ expression*-nya; rupa *value*-nya di (*returned out of the loop*) ditransfer sehingga sanggup dipanggil ke wujud (as shown here):

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-33-return-value-from-loop/src/main.rs}}
```

Pada langkah awalnya parameter (*Before the loop, we declare a variable named counter and initialize it to 0*), kita memaparkan entitas dengan tipe _variable_ yakni (counter) serta `0` *nilainya*. Memasuki pangkalan (_Then, we declare a variable named result to hold the value returned from the loop_), mendirikan wujud parameter nama (_result_) guna (`hold the value returned from the loop`). Dari rute setiap operasi putaran perulangan (*On every iteration of the loop, we add 1 to the counter variable, and then check whether the counter is equal to 10*), fungsi menambahkannya _(+1)_, kemudian mengecek (*check whether the counter is equal to 10*). Bilamana kondisinya tercapai (When it is, we use the break keyword with the value counter * 2), dipakai kata kuncinya (`break`) dipadukan parameter *(value counter \* 2)*. Lanjut (*After the loop, we use a semicolon to end the statement that assigns the value to result*). Terakhir, paramater *(Finally, we print the value in result, which in this case is 20)* tercetak dengan nilai di (*20*).

Dimungkinkan *parameter ini* (*You can also return from inside a loop. While break only exits the current loop, return always exits the current function*) diretas *kembalian nilai lurus memintas dari rupa loop*-nya *(return from inside a loop)*. *Bila _break_ merombak keluaran menembus putaran berjalan di (While break only exits the current loop), _return_ di pastikan melenggang mengakhiri* rupa operasi fungsional *(return always exits the current function)*.

<!-- Old headings. Do not remove or links may break. -->
<a id="loop-labels-to-disambiguate-between-multiple-loops"></a>

#### Mengurai Ambiguitas Memakai Loop Labels (Disambiguating with Loop Labels)

Apabila pangkalan dari (*If you have loops within loops, break and continue apply to the innermost loop at that point*) program kalian memunculkan fungsi pengulangan berlapis (terdapat rupa di dalam perulangan `loop` ini ada perulangan `loop` pula di dalamnya), perintah fungsional rupa di *break* lantas juga komponen tipe `continue` secara paten diaplikasikan menginterupsi *pada perputaran _loop_ terdalam saja*. Peng-koder luwes merengkuh opsionalitas buat menambatkan wujud (*You can optionally specify a loop label on a loop that you can then use with break or continue to specify that those keywords apply to the labeled loop instead of the innermost loop*) fungsional berupa atribut `loop label` lantas parameter tersebut diandalkan dalam menemani operasional fungsi tipe `break` maupun tipe *continue* demi menunjuk spesifik (*specify that those keywords apply to the labeled loop instead of the innermost loop*) supaya ia *diaplikasikan tepat sesuai penamaan loop* tersebut, ya *alih-alih* ditautkan menuju iterasi dari *perputaran _loop_ yang paling sebelah dalam*. Paramater (_Loop labels must begin with a single quote_) wujud `loop label` wajib diawali berpadu dengan tipe rupa kutip-tunggal lho `single quote`. Simak di (*Here’s an example with two nested loops*):

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/src/main.rs}}
```

Paramater (The outer loop has the label 'counting_up, and it will count up from 0 to 2) dengan elemen di tataan tipe *loop terluar (_outer loop_)* punya sandi atau *label* `'counting_up`, dan parameter iterasi akan dihitungnya menapak angka 0 bersusun sampai menanjak (up from 0 to 2) di angka 2. Di rupa perulangan tipe sebelah _di dalam (`inner loop`) yang beroperasi tiada memakai sandi paramater _label_, bakal bekerja tipe operasi hitung parameternya sedari (counts down from 10 to 9). Bentuk perawakan perintah untuk _break_ yang mulanya berjalan *(The first break that doesn’t specify a label will exit the inner loop only)* lantas yang *(doesn’t specify a label)* tidak menge-set sandi atau paramater _label_, dipastikan parameter ini (will exit the inner loop only) cuma memutuskan putaran di lapisan sebelah _dalam (inner)_. Perintah (*The break 'counting_up; statement will exit the outer loop*) statemen dari *`break 'counting_up;`* tentu saja tipe operasinya (*will exit the outer loop*) menginterupsi wujud lapisan loop yang memagarinya di sisi (outer loop). Menelurkan pangkalan kode tercetak begini lho kelak (This code prints):

```console
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/output.txt}}
```

<!-- Old headings. Do not remove or links may break. -->
<a id="conditional-loops-with-while"></a>

#### Perulangan Kondisional Melalui `while` (Streamlining Conditional Loops with while)

Aplikasi sering dituntut buat merekayasa uji evaluasi wujud *kondisional* di pertengahan (*A program will often need to evaluate a condition within a loop*) ruang pengerjaan program di dalam suatu *perulangan*. Lantas semasa (*While the condition is true, the loop runs*) parameter kondisi perumpamaan ini wujud *sah (true)*, perulangan bakal melaju tiada hambatan lho *(the loop runs)*. Sesudah kondisi parameternya ini wujud kemustahilan nilainya atau *(When the condition ceases to be true, the program calls break, stopping the loop)* usai, tipe lantas dipanggil *break* sehingga mengunci parameter (stopping the loop). Meretas tipe dari operasi ini dimampukan saja diretas secara manual melalui racikan paduan komponen *loop*, `if`, *else*, lantas rupa *break*; apatah kelak dirimu rindu mengulik kehebatan *(you could try that now in a program, if you’d like)* rupa begini, sah-sah saja *(It’s possible to implement behavior like this using a combination of loop, if, else, and break)* lho ya. Karena lazimnya tipe parameter (However, this pattern is so common that Rust has a built-in language construct for it, called a while loop) pola wujud sedemikian rupa lazim ditemui penggunaannya, instrumen *Rust* di bekali kemampuan bawaan untuk hal operasional ini, *(called a while loop)* ia dipanggil memakai fitur `while` *loop*. Pada pangkalan model Listing berikut ini (*In Listing 3-3, we use while to loop the program three times, counting down each time, and then, after the loop, to print a message and exit*), memodelkan (*we use while to loop the program three times*) dengan fungsionalitas meng-eksekusi 3 jenis perulangan untuk hitung rupa (*counting down each time*), sebelum (*and then, after the loop*) memunculkan parameternya ke pen-cetakan *print* pesan usainya lantas operasi (*exit*).

<Listing number="3-3" file-name="src/main.rs" caption="Mendayagunakan *while loop* *(Using a while loop to run code while a condition evaluates to true)*">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-03/src/main.rs}}
```

</Listing>

Komponen bentuk konstruksi program gubahan tipe parameter (*This construct eliminates a lot of nesting that would be necessary if you used loop, if, else, and break, and it’s clearer*) seperti itu mengeliminasi serta menyapu rupa model percabangan parameter rumit tipe bertingkat di wujud dari tipe paramater kombinasi `loop`, *if*, lantas `else`, `break` sehingga menyejukkan ke pembacaan skripnya (it’s clearer). Selagi kondisinya *true*, ia akan terus jalan beroperasi (While a condition evaluates to true, the code runs; otherwise, it exits the loop) kalau tiada dijumpai sahnya (*otherwise*), wujudnya memutus dari *loop*-nya.

#### Mengulangi Kumpulan Melalui `for` (Looping Through a Collection with for)

Bisa dan boleh kiranya andai programer condong kepada tipe parameter *(You can choose to use the while construct to loop over the elements of a collection, such as an array)* tipe komponen struktur `while` demi memancing tatanan melaju melalui baris operasi komponen elemen ke satu rupa himpunan (`such as an array`) koleksinya. Umpama tipe (_For example, the loop in Listing 3-4 prints each element in the array a_) pengulangan parameter model 3-4 menghasilkan (*prints each element in the array a*).

<Listing number="3-4" file-name="src/main.rs" caption="Mengoperasikan pengulangan buat *loop* mendayagunakan rupa tipe instruksional di `while` *(Looping through each element of a collection using a while loop)*">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-04/src/main.rs}}
```

</Listing>

Tataan di (_Here, the code counts up through the elements in the array_). Ia (*It starts at index 0 and then loops until it reaches the final index in the array (that is, when index < 5 is no longer true)*) beranjak mendayagunakan (*starts at index 0*) titik nol lantas lari menelusuri wujud akhir parameternya (*until it reaches the final index in the array*). Pangkalan (Running this code will print every element in the array):

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-04/output.txt}}
```

Parameter `5` elemennya dari isian perawakan wadah *(All five array values appear in the terminal, as expected)* tersaji *(appear in the terminal)* berwujud sebagaimana kehendak semulanya. Biarpun parameter indeks akan merengkuh tipe poin angka (*Even though index will reach a value of 5 at some point, the loop stops executing before trying to fetch a sixth value from the array*) angka wujud `5` di sisi poin, lantas parameter bakal (*the loop stops executing before trying to fetch a sixth value from the array*).

Bagaimana pun juga model pendekatan rupa paramater *(However, this approach is error-prone; we could cause the program to panic if the index value or test condition is incorrect)* ini cukup membahayakan dan rentan lho ya *(error-prone)*; sangat ber-peluang disusupi (*we could cause the program to panic*) tipe *panic* andai nilai poin dan operasional (*index value or test condition is incorrect*). Umpama parameternya seperti (*For example, if you changed the definition of the a array to have four elements but forgot to update the condition to while index < 4, the code would panic*) jika peng-koder iseng mencoba men-utak atik pendefinisian paramater tipe rupa besaran *array `a`* namun kelupaan lantas tak merombak rentang spesifikasinya pada *kondisi parameter `while index < 4`*, wujud rentetannya *bakal lantas mogok paramaternya dan (panic)*. Selain berpeluang eror, tipe pendekatan begini juga cukup memeras operasional *(It’s also slow, because the compiler adds runtime code to perform the conditional check of whether the index is within the bounds of the array on every iteration through the loop)* berjalan sedikit lamban pasalnya alat penterjemah rupa parameter (`compiler adds runtime code to perform the conditional check`) menyelipkan wujud pengerjaan tipe evaluasi perawakan operasional pengadaiannya ditiap rentangan parameter putaran (*on every iteration through the loop*).

Mengerucut ke pilihan alternatif (*As a more concise alternative, you can use a for loop and execute some code for each item in a collection*) paramater bentuk rupa lain guna mengefisienkan bentuk dan merampingkan program, wujud dari *programmer* dibebaskan guna memanfaatkan wujud rupa tatanan parameter (_for loop_) untuk merambah serta memanggil eksekusi di baris (_execute some code for each item in a collection_). Perawakan elemen struktur (`A for loop looks like the code in Listing 3-5`) ditunjukkan di rupa Listing 3-5 lho:

<Listing number="3-5" file-name="src/main.rs" caption="Pengulangan menelusuri tiap wujud elemen dari pangkalan koleksi bermodalkan perawakan tatanan tipe instruksi `for` loop *(Looping through each element of a collection using a for loop)*">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-05/src/main.rs}}
```

</Listing>

Operasional penjalanan rupa kode program ini akan memunculkan nilai luaran lho (*When we run this code, we’ll see the same output as in Listing 3-4*). Nilai plus besar penggunaan parameter *(More importantly, we’ve now increased the safety of the code and eliminated the chance of bugs that might result from going beyond the end of the array or not going far enough and missing some items)* dari fungsi ini yakni wujud peretas tipe pangkalan kodemu dijamin *aman plus menihilkan kemunculan peluang error (bug)* manakala rentangan paramater *(going beyond the end of the array)* dipaksa menyampai tepian rentang wujud akhir *array* melainkan *tak melompat melebihi kapasitas rupa batas yang menaunginya dan kehilangan* dari jejak wujud komponen itemnya (*missing some items*). Tipe wujud rupa terapan (Machine code generated from for loops can be more efficient as well because the index doesn’t need to be compared to the length of the array at every iteration) sangat mumpuni mengkaryakan kecepatan efisien parameternya dari *mesin pengkodeannya* (Machine code) sebab tidak dipaksa senantiasa membandingkan ukuran panjang array-nya ke paramater (*doesn’t need to be compared to the length of the array at every iteration*).

Memanfaatkan fungsional di sistem instruksional tipe (`Using the for loop, you wouldn’t need to remember to change any other code if you changed the number of values in the array, as you would with the method used in Listing 3-4`) dari _for loop_ ini pun berbuah kenyamanan yakni kamu sudah tak direpotkan *apabila kelupaan atau tak ingat sama sekali (wouldn’t need to remember to change)* di wujud perombakan jajaran kode yang menyinggungnya andai besaran paramater rupa *(if you changed the number of values in the array)* di nilai array ada direvisi olehmu! Berlainan di (as you would with the method used in Listing 3-4).

Parameter keamanan plus jaminan efisiensi kepraktisan tipe ini lho (The safety and conciseness of for loops make them the most commonly used loop construct in Rust) meletakannya menduduki urutan wujud pertama dalam hal ke-seringannya paramater *construct loop* dipakai komunitas *Rust*. Malahan di banyak parameter (*Even in situations in which you want to run some code a certain number of times, as in the countdown example that used a while loop in Listing 3-3, most Rustaceans would use a for loop*) rupa simulasi layaknya perentangan *waktu berjalan hitung mundur* di wujud macam (*countdown example*) yang digarap meminjam fungsional parameter tipe instruksi `while` di parameter 3-3, pangkalan programer kawakan *Rust* (*most Rustaceans*) umumnya menyematkan andalan utamanya ke _for loop_ ya kawan!. Jalan peretas pangkalan (The way to do that would be to use a Range, provided by the standard library, which generates all numbers in sequence starting from one number and ending before another number) yang dimafhumi buat mewujudkannya direalisasikan memanfaatkan fungsional struktur *`Range`* dari layanan kepustakaan bawaannya (provided by the standard library) lantas di berfungsinya meng-generate seluruh poin penomoran ke tipe perawakan (*generates all numbers in sequence*) skema sekuens yang dipelopori menyentuh parameter *satu titik nilai dan stop menyentuh angka parameter belakang nilainya*.

Kira-kira begini parameter rancang dari pangkalan tipe (Here’s what the countdown would look like using a for loop and another method we’ve not yet talked about, rev, to reverse the range) skrip hitungan mundurnya kalau dipraktekkan mengandalkan tipe fitur `for loop` serta perpaduan bersama wujud alat fungsional baru (another method we’ve not yet talked about) dengan sebutan `rev` demi (reverse the range):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-34-for-range/src/main.rs}}
```

Tatanan skrip paramater dari tipe ini tampak jauh tambah keren plus rapi, tul bukan? (_This code is a bit nicer, isn’t it?_)

## Rangkuman (Summary)

Lega rasanya lho, kalian sukses menapak ke ujung wujud bagian pangkalan materi ya! (You made it!) Rentangan ulasan per-bab di parameter ini cukup melimpah dan panjang (This was a sizable chapter: You learned about variables, scalar and compound data types, functions, comments, if expressions, and loops!): Kalian mendalami ragam (You learned about) bentuk-bentuk *variabel (variables), tipe data tipe-tipe fungsional (scalar and compound data types)*, ulasan (functions, comments), ekpresi perumpamaan kondisional (*if expressions*), dan perputaran ulangnya juga (loops!). Untuk mempertajam di insting (To practice with the concepts discussed in this chapter, try building programs to do the following) paramater ini kalian boleh lho mematangkan rupa kemahirannya bereksperimen di pangkalan kode paramater begini:

- Mentransformasikan parameter tipe penghitungan untuk cuaca dan iklim di rupa derajat *Fahrenheit* menuju derajat ukur *Celsius* (*Convert temperatures between Fahrenheit and Celsius*).
- Mencetuskan tipe wujud nilai rentangan angka seri untuk perawakan sekuensi nilai `Fibonacci` *ke-n* (*Generate the nth Fibonacci number*).
- Meng-print tipe lirik pada nyanyian di paduan natal tradisional (Print the lyrics to the Christmas carol "The Twelve Days of Christmas," taking advantage of the repetition in the song).

Tatkala pen-skrip ini (When you’re ready to move on, we’ll talk about a concept in Rust that doesn’t commonly exist in other programming languages: ownership) kelak merasa sudah prima melangkahkan pangkalan pengetahuannya memijak wujud bab lalinnya, mari lantas kita menyongsong penjabaran paramater *(concept in Rust that doesn’t commonly exist in other programming languages)* suatu prinsip yang hanya tersematkan eksklusif secara spesifik tak ditemui parameter tipe serupa dengan pemrograman alat ekosistem rancang luar milik Rust ya lho itu dinamakan komponen *ownership*.

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
