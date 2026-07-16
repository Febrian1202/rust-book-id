## Alur Kontrol (Control Flow)

Kecerdasan kapabilitas (The ability to run some code depending on whether a condition is true and the ability to run some code repeatedly while a condition is true are basic building blocks in most programming languages) piranti agar mengeksekusi parameter entitas pangkalan skrip dan program tertentu bertautkan rupa berlandaskan apakah kondisional maupun persyaratannya bersifat _true_ dan kekuatan rupa untuk lantas menjalankan kembali di pangkalan skrip (run some code repeatedly) dengan pola repetitif tatkala suatu tatanan kondisional ini memegang status (true are basic building blocks in most programming languages). Sejumlah dari model wujud paramater pondasi atau rupa kerangka _constructs_ paling membumi (`The most common constructs that let you control the flow of execution of Rust code are if expressions and loops`) lazim disematkan demi memudahkan rupa modifikator pada pengaturan parameter tipe operasional (control the flow of execution) rentangan operasional penjalanan aplikasi pangkalan (*Rust code are if expressions and loops*).

### Ekspresi `if` (if Expressions)

Ragam paramater perawakan tipe di (`An if expression allows you to branch your code depending on conditions`) atau `if` memberi kesempatan luwes demi membuat tataan parameter sistem percabangan atau (_branch your code_) ditopang dan merujuk bergantung ke pada posisi keadaan prasyarat wujud kondisional atau (`conditions`). Peng-kode senantiasa (_You provide a condition and then state, “If this condition is met, run this block of code. If the condition is not met, do not run this block of code.”_) harus menjabarkan serta mensuplai (provide a condition) persyaratan rupa-rupanya setelah itu mendaulat atau menitahkan _state_, "Jika jajaran pemenuhan wujud persyaratan _condition is met_, tolong jalankan area pada barisan modul area _block of code_. Umpama rupa pemenuhan persyaratannya parameter gagal digapai atau _is not met_, abaikan _do not run this_ untuk beroperasinya komponen (block of code) ini."

Bentuk buat rupa direktori ranah baru ke rupa tatanan _branches_ / di pangkalan (projects directory to explore the if expression) direktori *projects* buat diolah di pengamatan ekspresi. Lewat koding perangkaian parameter dalam di rupa (`src/main.rs`) berikan isian pengetikan (input the following):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/src/main.rs}}
```

Seluruh rupa perwujudan ekpresi (`All if expressions start with the keyword if, followed by a condition`) bentuk parameter (if expressions) dipelopori ke wujud panggilan lewat perawakan keyword / kata unik `if`, lantas di ekori di belakang (followed by a condition). Pada tahap rupa komponen (In this case, the condition checks whether or not the variable number has a value less than 5) kasus ini, pengecekan prasyarat memverifikasi menelisik apatah tidak atau (whether or not the variable number has a value less than 5). Para programer (We place the block of code to execute if the condition is true immediately after the condition inside curly brackets) menyelipkan porsi rentangan modul parameter wujud rupa yang dikerjai lantas dioperasikan seandainya jajaran di perwujudan kondisinya itu sah di _true_ dan ditempatkan tanpa sekat jarak (immediately) dari pembubuhan jajaran di parameter wujud condisional yang dibarengi dalam batas pagar kurawal pelengkung (`curly brackets`). Bidang ruang (Blocks of code associated with the conditions in `if` expressions are sometimes called _arms_, just like the arms in `match` expressions that we discussed in the "Comparing the Guess to the Secret Number" section of Chapter 2) di ranah dari blok pangkalan area tipe berkait paut bersandingan atau rupa (conditions in if expressions) dinamai beserta di bahasakan layaknya `arms` _arms_ / porsi rentang tangan cabang, selayaknya bagian komponen tipe _arms_ dalam pangkalan atribut ranah parameter wujud (`match expressions`) mirip layaknya di sesi wujud ulasan ["Membandingkan Tebakan (Guess) Dengan Angka Rahasia (Secret Number)"][comparing-the-guess-to-the-secret-number]<!-- ignore --> dalam (section of) rentangan bagian bab ke-2.

Apabila berminat / (Optionally, we can also include an `else` expression, which we chose to do here, to give the program an alternative block of code to execute should the condition evaluate to `false`) modifikator bisa opsi alternatif buat mensisipkan model tipe dan (*else expression*), sejalan dan mirip dalam pengerjaan hal ke rupa yang kita usung ini di sana (here), demi mensuplai program lantas sebuah perwujudan di `alternative block of code to execute should the condition evaluate to false`. Bilamana pengguna luput dan enggan (*If you don’t provide an `else` expression and the condition is `false`, the program will just skip the `if` block and move on to the next bit of code*) melampirkan ekspresi (_else expression_) lantas kondisionalnya wujud dari kondisi _false_, program akan melenggang dan melewati parameter (if block and move on to the next bit of code).

Terapkan proses eksekusinya (Try running this code; you should see the following output):

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-26-if-true/output.txt}}
```

Usaha memodifikasi tipe di penamaaan (Let’s try changing the value of number to a value that makes the condition false to see what happens) dari wujud variabel penamaan _number_ lantas bermutasi dari nilainya dan menciptakan wujud kondisinya `false`:

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/src/main.rs:here}}
```

Eksekusi sekali lagi lalu intip rupa hasil akhirnya (look at the output):

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-27-if-false/output.txt}}
```

Sangat krusial direnungkan jika dan ditandai bahwasanya tataan (It’s also worth noting that the condition in this code must be a `bool`) tipe wujud dari parameter kondisional pada atribut rupa tipe bentuk _must_ (wajib) mendaulat dirinya bertipe rupa wujud `bool`. Apabila prasyaratnya wujudnya berbelok (_If the condition isn’t a `bool`, we’ll get an error_), hal tak diinginkan (error) pastilah (error) di raup. Misalnya seumpama coba (*For example, try running the following code*):

<span class="filename">Filename: src/main.rs</span>

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/src/main.rs}}
```

Kondisi untuk `if` (The `if` condition evaluates to a value of 3 this time, and Rust throws an error) akan diretas lantas dievaluasikan dengan memunculkan pangkalan wujud parameternya pada letak parameter `3` ini di rentang waktu wujud ini, karena (*Rust throws an error*):

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-28-if-condition-must-be-bool/output.txt}}
```

Kesalahan pada wujud pesannya ini menyibakkan info ke rupa (The error indicates that Rust expected a `bool` but got an integer). Bertolak belakang dengan banyak jenis arsitek instrumen rancangan seperti (Unlike languages such as Ruby and JavaScript, Rust will not automatically try to convert non-Boolean types to a Boolean) ekosistem JavaScript, bahasa perancang dari Rust tiada otomatis atau senantiasa (_not automatically try to convert_) mengubah rupa tipe paramater bukan tipe Boolean menjadi rupa wujud Boolean. Pemakainya wajib berlaku (`You must be explicit and always provide if with a Boolean as its condition`) eksklusif mendetail atau sangat gamblang lalu tak lupa menggaransinya ke tipe `if` lewat serangkaian parameter (Boolean as its condition). Andai (If we want the if code block to run only when a number is not equal to 0, for example, we can change the if expression to the following) ada kemauan pemrogram menyasar agar pangkalan bagian jajaran di rentangan *if code block* supaya beroperasi ke parameter eksklusifnya pangkalan angka tidak persis setara `0`, model contoh, pengguna leluasa meng-amendemen tataan parameter (expression to the following):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-29-if-not-equal-0/src/main.rs}}
```

Eksekusinya tipe perintah paramater dan peng-kompilan (`Running this code will print number was something other than zero`).

#### Menangani Kondisi Berganda Melalui `else if` (Handling Multiple Conditions with else if)

Pengguna bisa saja memadankan pemakaian macam (You can use multiple conditions by combining if and else in an else if expression) wujud berlipatnya prasyarat kondisional yang merangkaikan tataan gabungan (if and else) secara terpadu di tipe parameter wadah (else if expression). Sebagai permisalan wujud berikut ini:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/src/main.rs}}
```

Koding eksekutor pada rupa (This program has four possible paths it can take) program ini berpotensi merengkuh pada setidaknya 4 jajaran ragam bentuk paramater celah parameter lajurnya. Usai pengaktifan per-programannya (After running it, you should see the following output):

```console
{{#include ../listings/ch03-common-programming-concepts/no-listing-30-else-if/output.txt}}
```

Tatkala proses beroperasi rupa instrumen di parameter pangkalan kode pada program itu membedah pertiap wujud dari parameter di tiap ekspresi (When this program executes, it checks each if expression in turn and executes the first body for which the condition evaluates to true) pada urutan yang sejalur dan (executes the first body for which the condition evaluates to true) wujud kondisi ini dinilai. Pahamilah jikalau realitasnya meskipun di bagian besaran pada angka 6 (even though 6 is divisible by 2, we don’t see the output number is divisible by 2, nor do we see the number is not divisible by 4, 3, or 2 text from the else block) dapat luput ter-bagian dalam perputaran nilai per 2. Bahwa musababnya (That’s because Rust only executes the block for the first true condition, and once it finds one, it doesn’t even check the rest) dikarenakan ke-khususan wujud alat penterjemah dari (Rust) bertugas hanya merealisasikan dan menjalankan proses pengerjaan (executes the block for the first) bagian parameter bertipe ke (true) pada tahapan kondisional perdana, sedetik saat komponen ini di lantas dapati komponen yang ini, lantas ya otomatis abai akan sisanya (it doesn’t even check the rest).

Penyebaran eksploitasi perawakan ekpresi `else if` rupa-rupa lantas secara (Using too many else if expressions can clutter your code, so if you have more than one, you might want to refactor your code) overdosis di area penyebaran malah menumpuk kesemrawutan (_clutter_) di lingkungan peranti lunak pangkalan parametermu (code, so if you have more than one, you might want to refactor your code). [Bab 6] memaparkan komponen paramater nan (Chapter 6 describes a powerful Rust branching construct called match for these cases) tangguh handal dari wujud alat atau wujud komponen pemisah bercabang (_branching construct called match_) di tataan-tataan model permasalahan tersebut.

#### Mendayagunakan `if` ke Bentuk Rentang Peruntukkan Pernyataan tipe `let` (Using if in a let Statement)

(Because if is an expression, we can use it on the right side of a let statement to assign the outcome to a variable, as in Listing 3-2) Karena tipe parameter fungsionalitas ekspresi di komponen _if_ pada hakekat rupa bentuk parameternya wujud tipe di *expression*, koder sanggup memanfaatkan ke jajaran bidang letak rentangan sebelahnya yang paramater (right side of a let statement) pangkalan buat rupa wujud perolehan ke suatu (_variable_), bak layaknya (Listing 3-2).

<Listing number="3-2" file-name="src/main.rs" caption="Menetapkan bentuk perwujudan data di (Assigning the result of an if expression to a variable)">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-02/src/main.rs}}
```

</Listing>

(The number variable will be bound to a value based on the outcome of the if expression) Komponen elemen di parameter penamaan variabel rupa `number` secara kelak paramater berjalannya digandeng (bound) agar bersinergi ke wujud berisikan entitas dengan mendasar atas hasil keluaran di (if expression). Jalankan kode eksekusi tipe parameter rupa ini buat niteni apa perubahannya:

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-02/output.txt}}
```

Selalu ingat jikalau perihal bentuk seksi wujud dan jajaran bagian (`Remember that blocks of code evaluate to the last expression in them, and numbers by themselves are also expressions`) mengevaluasikan nilainya di ujung akhir ekspresinya, plus komponen entitas wujud nilai numeriknya (numbers by themselves are also expressions). Pada pangkalan parameter wujud hal saat ini di per-kasus (In this case, the value of the whole if expression depends on which block of code executes), rupa nominal isi dari keseluruh perangkai dan jajar wujud ekspresi *if* itu murni dipatok sejalan dengan tataan di jajaran mana program itu aktif _executes_. Wujud inilah me-nyampaikan makna rupa rentangan nilai ber-kapabilitas serta parameter dengan (This means the values that have the potential to be results from each arm of the if must be the same type; in Listing 3-2, the results of both the if arm and the else arm were i32 integers) yang bisa mendatangkan rupa kembalian baliknya atas seantero rupa jajaran dan lengan tipe / varian *if* secara harfiah *must be* seragam parameter datanya tipe (the same type); dan ke wujud (Listing 3-2, the results of both the if arm and the else arm were i32 integers). Apatah jenis tipenya berselisih secara perawakan / berlainan tipenya (If the types are mismatched, as in the following example, we’ll get an error), semacam tipe macam contoh, eror di tangan:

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

Menghadirkan eksekusi pada wujud rupa tipe penempatan rentangan di pangkalan jajaran dari tipe barisan jajaran baris lebih _often useful to execute a block of code more than once_ dari satu perputaran sangatlah berdaya-guna. Supaya kelak tercapai tujuan fungsional demikian rupa (For this task, Rust provides several loops, which will run through the code inside the loop body to the end and then start immediately back at the beginning), wujud kompilasi ini menyediakan sejumlah perwakilan _loops_ / perulangan, kelak hal fungsional rupa variasi tataan tersebut bertugas keliling menelusup dari ujung parameter beroperasinya (inside the loop body) rupa dalam paramater _loop_ sehingga berhentilah hingga letaknya _end_ kemudian sedetik di posisi yang (start immediately) balik di depan (back at the beginning). Bereksperimen (To experiment with loops, let’s make a new project called loops) pada koding _loops_, buat _loops_.

(Rust has three kinds of loops: loop, while, and for) Ada (3) berwujud tipe rupa: di antaranya, _loop, while_, lantas *for*. Monggo kita tes jajal rupa-rupa ini (Let’s try each one).

#### Menjalankan Ulang Koding Menggunakan `loop` (Repeating Code with loop)

Keyword `loop` mensyaratkan kepada komputer pangkalan (The loop keyword tells Rust to execute a block of code over and over again either forever or until you explicitly tell it to stop) buat operasi menggarap sebuah perentangan wujud modul lantas dari per-tataan paramater tersebut berkeliling memutari koding tanpa wujud pangkalan henti yang secara rupa kekal / perulangan panjang (`forever`) melainkan / lantas di (until you explicitly tell it to stop).

Di pengibaratan rupa tipe contoh ini (As an example, change the src/main.rs file in your loops directory to look like this), sesuaikan pada parameter rupa wujud rupa dari:

<span class="filename">Filename: src/main.rs</span>

```rust,ignore
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-loop/src/main.rs}}
```

Ketika (When we run this program, we’ll see again! printed over and over continuously until we stop the program manually) tataan koding program bekerja, rupa di *again!* menyelimuti tampilan _printed over and over continuously_ lantas kita putus koneksi di manual. (Most terminals support the keyboard shortcut ctrl-C to interrupt a program that is stuck in a continual loop) Kebanyakan dari perawakan antarmuka wujud CLI mensokong perintah rentangan potong-pintasan tombol pintas (`keyboard shortcut`) <kbd>ctrl</kbd>-<kbd>C</kbd> merampas paksa serta menyetop aplikasi rupa (`interrupt a program`) bilamana tipe yang (stuck in a continual loop). Ayo (Give it a try):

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

Parameter pencerminan tanda simbol `^C` menghadirkan (The symbol ^C represents where you pressed ctrl-C) posisi tombol ketuk.

Parameter kemungkinan Anda dihadapkan dengan wujud ataupun (You may or may not see the word again! printed after the ^C, depending on where the code was in the loop when it received the interrupt signal).

Untungnya, ada jalan terang rupa pengerjaan di (Fortunately, Rust also provides a way to break out of a loop using code) ekosistemnya demi meronta membebaskan pangkalan sistem menembus ke parameter keluar rentang _loop_ memakai `code`. Peng-skrip dihalalkan buat menaruh pemakaian dari inisiasi (`You can place the break keyword within the loop to tell the program when to stop executing the loop`). Masih segar di benak seingat koder jika dahulu kala pernah bereksperimen dengan wujud (Recall that we did this in the guessing game in the "Quitting After a Correct Guess" section of Chapter 2 to exit the program when the user won the game by guessing the correct number) Bab 2.

(We also used continue in the guessing game, which in a loop tells the program to skip over any remaining code in this iteration of the loop and go to the next iteration) Koder telah memboyong bentuk `continue` dari bentuk dan simulasi yang (`skip over any remaining code in this iteration of the loop and go to the next iteration`).

#### Nilai Kembalian pada Rupa Loop (Returning Values from Loops)

Satu variasi di (One of the uses of a loop is to retry an operation you know might fail, such as checking whether a thread has completed its job) kegunaan `loop` ialah di metode meretas pengerjaan operasi kembali andai diduga di perawakan di tipe operasinya gagal berpeluang (*retry an operation you know might fail*). Di tipe parameternya rupa komponen ini mungkin (*You might also need to pass the result of that operation out of the loop to the rest of your code*), kamu harus mendeliver (*pass the result of that operation out*) tipe di rentangan wujud perolehan ke luar (_out of the loop_). Demi parameter menggenapinya (_To do this, you can add the value you want returned after the break expression you use to stop the loop; that value will be returned out of the loop so that you can use it, as shown here_):

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-33-return-value-from-loop/src/main.rs}}
```

Pada pra pangkalan (`Before the loop, we declare a variable named counter and initialize it to 0`), mendeklarasikannya ke rupa rentangan di (counter). Melangkah lagi (Then, we declare a variable named result to hold the value returned from the loop). Dari porsi _loop_, kami memberikan (_On every iteration of the loop, we add 1 to the counter variable, and then check whether the counter is equal to 10_). Jikalau pas, maka peranti rupa _keyword_ tipe wujud dari pangkalan (`When it is, we use the break keyword with the value counter * 2`). Membelakangi rentangan parameter tipe (`After the loop, we use a semicolon to end the statement that assigns the value to result`). Parameternya (_Finally, we print the value in result, which in this case is 20_).

Bisa pula (You can also return from inside a loop. While break only exits the current loop, return always exits the current function).

<!-- Old headings. Do not remove or links may break. -->
<a id="loop-labels-to-disambiguate-between-multiple-loops"></a>

#### Mengurai Ambiguitas Memakai Loop Labels (Disambiguating with Loop Labels)

Apabila pangkalan dari (If you have loops within loops, break and continue apply to the innermost loop at that point). Peng-koder luwes merengkuh opsionalitas di wujud (You can optionally specify a loop label on a loop that you can then use with break or continue to specify that those keywords apply to the labeled loop instead of the innermost loop) meretas fungsional penyematan atribut ke rupa `loop label` lantas dikaitkannya memakai parameter komponen dari rupa wujud `break` lantas disatukannya parameter (specify that those keywords apply to the labeled loop instead of the innermost loop). Paramater (Loop labels must begin with a single quote) _Loop labels_ wujud wajib merengkuh `single quote`. Simak di (Here’s an example with two nested loops):

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/src/main.rs}}
```

Paramater (The outer loop has the label 'counting_up, and it will count up from 0 to 2) dengan elemen di tataan (_outer loop_). Di rupa (The inner loop without a label counts down from 10 to 9). Bentuk perawakan wujud yang memegang label wujud dari per-baris (_The first break that doesn’t specify a label will exit the inner loop only_). Parameter (The break 'counting_up; statement will exit the outer loop). Menelurkan pangkalan (This code prints):

```console
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-32-5-loop-labels/output.txt}}
```

<!-- Old headings. Do not remove or links may break. -->
<a id="conditional-loops-with-while"></a>

#### Perulangan Kondisional Melalui `while` (Streamlining Conditional Loops with while)

Aplikasi rupa (A program will often need to evaluate a condition within a loop) program sangat banyak frekuensi merengkuh rupa-rupa pengerjaan evaluasi _condition_. Paramater per-selagi (_While the condition is true, the loop runs_). Sesudah kondisi (_When the condition ceases to be true, the program calls break, stopping the loop_). Meretas tipe dari operasi (It’s possible to implement behavior like this using a combination of loop, if, else, and break; you could try that now in a program, if you’d like). Di rupa ekosistem Rust hal ini sangat lazim rupa parameternya (_However, this pattern is so common that Rust has a built-in language construct for it, called a while loop_). Pada pangkalan tipe bentuk parameter (_In Listing 3-3, we use while to loop the program three times, counting down each time, and then, after the loop, to print a message and exit_).

<Listing number="3-3" file-name="src/main.rs" caption="Mendayagunakan (Using a `while` loop to run code while a condition evaluates to `true`)">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-03/src/main.rs}}
```

</Listing>

Komponen bentuk (`This construct eliminates a lot of nesting that would be necessary if you used loop, if, else, and break, and it’s clearer`). Selagi masih `true`, beroperasilah (While a condition evaluates to true, the code runs; otherwise, it exits the loop).

#### Mengulangi Kumpulan Melalui `for` (Looping Through a Collection with for)

Bisa dan boleh berandai programer condong tipe dari wujud (`You can choose to use the while construct to loop over the elements of a collection, such as an array`). Umpama tipe (_For example, the loop in Listing 3-4 prints each element in the array a_).

<Listing number="3-4" file-name="src/main.rs" caption="Menjadikan Loop di (_Looping through each element of a collection using a while loop_)">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-04/src/main.rs}}
```

</Listing>

Tataan di (_Here, the code counts up through the elements in the array_). Ia rupa (`It starts at index 0 and then loops until it reaches the final index in the array (that is, when index < 5 is no longer true)`). Pangkalan (Running this code will print every element in the array):

```console
{{#include ../listings/ch03-common-programming-concepts/listing-03-04/output.txt}}
```

Parameter `5` elemennya tipe dari isian array memancar rupa (`All five array values appear in the terminal, as expected`). Biarpun (_Even though index will reach a value of 5 at some point, the loop stops executing before trying to fetch a sixth value from the array_).

Bagaimana pun juga model pendekatan ini cukup membahayakan dan ber-peluang disusupi kelalaian manusia pengembang (*However, this approach is error-prone; we could cause the program to panic if the index value or test condition is incorrect*). Umpama wujudnya seperti (*For example, if you changed the definition of the a array to have four elements but forgot to update the condition to while index < 4, the code would panic*). Selain berpeluang eror, tipe yang begini menggerogoti kecepatan dan berjalan lamban (*It’s also slow, because the compiler adds runtime code to perform the conditional check of whether the index is within the bounds of the array on every iteration through the loop*).

Mengerucut ke pilihan di tipe tatanan lain rupa untuk mempercepat program dan ringkas (*As a more concise alternative, you can use a for loop and execute some code for each item in a collection*). Perawakan di (`A for loop looks like the code in Listing 3-5`).

<Listing number="3-5" file-name="src/main.rs" caption="Pengulangan _Looping through each element of a collection using a for loop_">

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/listing-03-05/src/main.rs}}
```

</Listing>

Operasional tataan program (*When we run this code, we’ll see the same output as in Listing 3-4*). Nilai plus besarnya parameter dari tipe ini yakni (*More importantly, we’ve now increased the safety of the code and eliminated the chance of bugs that might result from going beyond the end of the array or not going far enough and missing some items*). Tipe wujud pangkalan (Machine code generated from for loops can be more efficient as well because the index doesn’t need to be compared to the length of the array at every iteration).

Melibatkan fungsional di pangkalan (`Using the for loop, you wouldn’t need to remember to change any other code if you changed the number of values in the array, as you would with the method used in Listing 3-4`).

Parameter nilai rupa dari tameng pengawas (The safety and conciseness of for loops make them the most commonly used loop construct in Rust). Malahan di rupa (Even in situations in which you want to run some code a certain number of times, as in the countdown example that used a while loop in Listing 3-3, most Rustaceans would use a for loop). Jalannya peretas pangkalan (The way to do that would be to use a Range, provided by the standard library, which generates all numbers in sequence starting from one number and ending before another number).

Kira-kira beginilah tipe rancangan rupa koding (_Here’s what the countdown would look like using a for loop and another method we’ve not yet talked about, rev, to reverse the range_):

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch03-common-programming-concepts/no-listing-34-for-range/src/main.rs}}
```

Tataan wujud skrip ini kian rapi plus mempesona lho, hemm (_This code is a bit nicer, isn’t it?_)

## Rangkuman (Summary)

Anda sukses menggapainya (You made it)! Rentangan bab paramater pada modul lumayan tebal (`This was a sizable chapter: You learned about variables, scalar and compound data types, functions, comments, if expressions, and loops!`). Dari penguasaan (_To practice with the concepts discussed in this chapter, try building programs to do the following_):

- Mentransisikan temperatur pengukur Fahrenheit dan Celsius (Convert temperatures between Fahrenheit and Celsius).
- Mencetuskan tipe di deret (Generate the nth Fibonacci number).
- Meng-print tipe syair perawakan dari nyanyian di (Print the lyrics to the Christmas carol "The Twelve Days of Christmas," taking advantage of the repetition in the song).

Tatkala pen-skrip sanggup memantapkan hatinya merapat lantas bermigrasi ke bab lalinnya (_When you’re ready to move on, we’ll talk about a concept in Rust that doesn’t commonly exist in other programming languages: ownership_).

[comparing-the-guess-to-the-secret-number]: ch02-00-guessing-game-tutorial.html#comparing-the-guess-to-the-secret-number
[quitting-after-a-correct-guess]: ch02-00-guessing-game-tutorial.html#quitting-after-a-correct-guess


{{#quiz quizzes/ch03-05-control-flow-sec1-if.toml}}

{{#quiz quizzes/ch03-05-control-flow-sec2-loops.toml}}

