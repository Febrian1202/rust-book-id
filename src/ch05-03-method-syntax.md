## Metode (Methods)

_Methods_ (Metode) sangat mirip dengan sebuah fungsi biasa (functions): Kita mendeklarasikannya dengan _keyword_ `fn` beserta namanya, mereka dapat memuat ragam parameter dan sebuah nilai kembalian (*return value*), dan mereka juga memiliki sepotong kode yang akan dijalankan ketika metode tersebut dipanggil dari tempat lain. Berbeda dari sekadar sebuah fungsi, _methods_ didefinisikan ke dalam konteks sebuah _struct_ (ataupun sebuah tipe enum dan _trait object_, yang berturut-turut bakal kita bahas pada porsi Bab 6 dan Bab 18), di mana porsi parameter pertama milik _method_ haruslah senantiasa bernama `self`, yang merepresentasikan wujud khusus *instance* pada sebuah _struct_ dimana _method_ (metode) tersebut dipanggil.

<!-- Old headings. Do not remove or links may break. -->

<a id="defining-methods"></a>

### Sintaks Metode (Method Syntax)

Ayo kita ubah fungsi `area` yang semula menggunakan *instance* `Rectangle` sebagai parameternya menjadi sebuah metode `area` yang terdefinisi pada tipe *struct* `Rectangle`, layaknya porsi Listing 5-13.

<Listing number="5-13" file-name="src/main.rs" caption="Mendefinisikan *method* bernama `area` di pangkalan *struct* milik `Rectangle`">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-13/src/main.rs}}
```

</Listing>

Untuk mendefinisikan sebuah fungsional di dalam ruang ekosistem tipe `Rectangle`, kita menyusun sebuah blok awalan penulisan `impl` (implementation / implementasi) dikhususkan untuk entitas `Rectangle`. Semua yang bernaung di internal kurungan blok `impl` ini pasti ditautkan atau terafiliasi dengan tipe khusus pangkalan entitas untuk tipe data pada wujud `Rectangle`. Lantas sehabis itu, barulah kita memboyong wujud fungsional dari `area` ini agar pindah lantas nyemplung bersarang di kurung kurawal `impl`, sembari memodifikasi susunan parameter perdananya (dan dalam konteks ini, merupakan *satu-satunya* paramater) yang berada di dalam *signature* dan seisi *body*-nya guna memakai *keyword* sakti bernama `self`. Di dalam blok lingkup `main`, di baris mana kita dulunya memanggil *function* (fungsi) `area` lantas memboyongnya melintasi rupa tipe argumen `rect1`, kini koder leluasa menggunakan notasi gaya ber-sintaks metode (*method syntax*) murni guna memanggil `area` tersebut dan menargetkannya *nempel* ke *instance* (instans) rupa `Rectangle` punya kita. Kaidah cara peletakan parameter wujud sintaks tipe metodenya yaitu berlokasi persis susul-menyusul sehabis pangkalan tipe di (*instance*): Kita tambahkan setitik simbol noktah titik disusul rentang nama metode, lantas dilengkapi tanda pasang kurung, plus embel argumen andai ada.

Di lingkup dari (_signature_) milik tipe rupa wujud `area`, koder mematok wujud argumen `&self` ketimbang menggunakan rentangan gaya lama `rectangle: &Rectangle`. Ketahuilah paramater format rupa `&self` merupakan sekedar *short* (sintaks tulisan kepanjangan ringkas) untuk pendefinisian rupa `self: &Self`. Di lingkup pedalaman suatu struktur (`impl` block), entitas dari jenis tipe rupa penamaan tipe rupa `Self` itu wujud samaran (*alias*) merujuk tipe murni milik blok `impl` itu didedikasikan untuknya. Rupa aturan wajib dalam penamaan parameter jenis tipe metode yakni harus mencantumkan tipe yang wajib dilabeli *self* (_Methods must have a parameter named self of type Self for their first parameter_) sebagai urutan sulungnya. Rust ngasih kelonggaran programer guna _abbreviate_ (mempersingkat) dan meletakkannya ringkas cuma melalui penamaan parameter `self` teruntuk poin tipe parameter nomor satu. Mohon camkan bahwa wujud pengisyaratan (_we still need to use the `&` in front of the `self` shorthand to indicate that this method borrows the `Self` instance_) peminjaman tipe _instance_ milik `Self` kudu dijabarkan plus diterangkan kentara pakai lambang `&` mengawal persis awal dari posisi rentang letak `self`, hal identik selayaknya saat kita melakukan rupa perlakuan di `rectangle: &Rectangle`. Selayaknya jenis *function* pada (*parameters*), tipe _methods_ (Methods can take ownership of `self`, borrow `self` immutably) sangat dimampukan guna mencaplok hak _ownership_ dari `self`, me-minjam kepemilikan *immutable* atas wujud tipe pangkalan parameter ini (`self`) seperti porsi contoh tersebut, atau boleh pun meminjam di paramater wujudnya via jalur parameter secara *mutably* juga.

Kita memakai rupa `&self` disini bertumpu di (_same reason we used `&Rectangle` in the function version_): Kita sungguh tidak mendamba rupa ke pengambilan hak dari kepemilikan lantas (*take ownership*), karena orientasi kita sepenuhnya membaca (_read_) sajian muatan data tersemat dalam perawakan _struct_ itu, pantang sampai menyuntingnya lantas melakukan rupa wujud penulisan (_write_). Jikalau koder (If we wanted to change the instance that we’ve called the method on as part of what the method does, we’d use `&mut self` as the first parameter). Mendasarkan fungsional dari wujud rancang perawakan (Having a method that takes ownership of the instance by using just `self` as the first parameter is rare); tipe teknik laku sedemikian rata lazim terpakai sewaktu entitas wujud rupa tipe _method transforms `self` into something else_ (bermaksud beralih wujud lantas bersalin rupa jadi rupa paramater baru) kemudian desainer dari rupa program kodingan pengen mencegah supaya pengeksekusi fungsi _caller_ (*from using the original instance after the transformation*) dari pengoperasionalannya.

Alasan mendasar (_The main reason for using methods instead of functions_) peng-implementasian tipe metode, selain menawarkan wujud notasi *method syntax* dan ketidakharusan lapor melulu tipe rupa pengulangan wujud `self` di tiap _signature_-nya, adalah menilik faktor pengorganisasian lantas tata pengelolaan. Kita (We’ve put all the things we can do with an instance of a type in one impl block) beraksi mencurahkan rupa fungsi rentang dan semua rupa tindakan di fungsional wujud parameter pangkalan ini pada wujud sebuah *impl block* dan hal rentangan parameter semacam ginian dipandang mantap daripada bikin si para pemakai kode gundah berkelana mencari-cari ragam tipe _capabilities of Rectangle_ disebar acak-acakan berantakan dalam jajaran rupa direktori fungsional di pangkalan rupa pedalaman _library_.

Sebagai informasi parameter rupa _(Note that we can choose to give a method the same name as one of the struct’s fields)_. Umpamanya rupa bentuk tipe dari (_For example, we can define a method on `Rectangle` that is also named `width`_):

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-06-method-field-interaction/src/main.rs:here}}
```

</Listing>

Di konteks wujud rentangan tipe wujud di atas (_Here, we’re choosing to make the `width` method return `true` if the value in the instance’s `width` field is greater than `0` and `false` if the value is `0`: We can use a field within a method of the same name for any purpose_). Saat (`In main, when we follow rect1.width with parentheses, Rust knows we mean the method width`). Sedangkan apabila (*When we don’t use parentheses, Rust knows we mean the field width*).

Seringkali (_Often, but not always, when we give a method the same name as a field we want it to only return the value in the field and do nothing else_). Metode berperilaku _(Methods like this are called getters, and Rust does not implement them automatically for struct fields as some other languages do)_. Manfaatnya wujud entitas _(Getters are useful because you can make the field private but the method public and thus enable read-only access to that field as part of the type’s public API)_. Pemahaman perihal rupa ini (_We will discuss what public and private are and how to designate a field or method as public or private in Chapter 7_).

> ### Kemanakah Larinya Tipe Rupa Operator `->`?
>
> Di lingkungan tatanan program rupa bahasa layaknya C dan C++, ada dua jenis operator yang sering dikerahkan dalam pemanggilan metode (_In C and C++, two different operators are used for calling methods: You use . if you’re calling a method on the object directly and -> if you’re calling the method on a pointer to the object and need to dereference the pointer first_). Padanan parameternya yaitu (In other words, if `object` is a pointer, `object->something()` is similar to `(*object).something()`).
>
> Nah untuk tatanan bahasa Rust tidak ada operator penanda (*Rust doesn’t have an equivalent to the `->` operator*); alih-alih memakai rupa-rupa simbol rumit itu, Rust mengakomodir fungsional pintar bernama (automatic referencing and dereferencing). Wujud panggil rupa penamaan metode (Calling methods is one of the few places in Rust with this behavior).
>
> Tata alur ekosistem operasional rentang begini wujud parameter fungsinya (Here’s how it works: When you call a method with `object.something()`, Rust automatically adds in `&`, `&mut`, or `*` so that `object` matches the signature of the method). Pendeknya, ragam eksekusi paramater di rupa pangkalan koding berikut (_In other words, the following are the same_):
>
> <!-- CAN'T EXTRACT SEE BUG https://github.com/rust-lang/mdBook/issues/1127 -->
>
> ```rust
> # #[derive(Debug,Copy,Clone)]
> # struct Point {
> #     x: f64,
> #     y: f64,
> # }
> #
> # impl Point {
> #    fn distance(&self, other: &Point) -> f64 {
> #        let x_squared = f64::powi(other.x - self.x, 2);
> #        let y_squared = f64::powi(other.y - self.y, 2);
> #
> #        f64::sqrt(x_squared + y_squared)
> #    }
> # }
> # let p1 = Point { x: 0.0, y: 0.0 };
> # let p2 = Point { x: 5.0, y: 6.5 };
> p1.distance(&p2);
> (&p1).distance(&p2);
> ```
>
> Rentangan perawakan sulung di atas (_The first one looks much cleaner_). Fungsional tipe kenyamanan referensi rentang parameternya ber-_automatic_ ini dipicu atas (*This automatic referencing behavior works because methods have a clear receiver—the type of `self`*). Dibekali rupa instrumen dari penanda (*receiver*) serta penamaan untuk metode rupa (_Given the receiver and name of a method, Rust can figure out definitively whether the method is reading (`&self`), mutating (`&mut self`), or consuming (`self`)_). Penerapan wujud atas fungsional di pangkalan tipe untuk fungsionalitas peminjaman (*borrowing*) bernada implisit dari rupa metode (*implicit for method receivers is a big part of making ownership ergonomic in practice*) ialah poin terbesar dalam mendesain kepemilikan lantas *ownership* terasa memikat buat digunakan pada skala pemograman faktual (*ergonomic in practice*).

### Metode dengan Lebih Banyak Parameter (Methods with More Parameters)

Mari asah paramater tipe pada latihan mengemas rupa-rupa (*Let’s practice using methods by implementing a second method on the `Rectangle` struct*). Pada eksperimen kali ini, (This time we want an instance of `Rectangle` to take another instance of `Rectangle` and return `true` if the second `Rectangle` can fit completely within `self` (the first `Rectangle`); otherwise, it should return `false`). Ringkas kata, sehabis kita mendefinisikan metode `can_hold`, kita bermaksud ingin mampu menulis kode program seperti yang ditunjukkan di Listing 5-14.

<Listing number="5-14" file-name="src/main.rs" caption="Mensimulasikan pemberdayaan *method* `can_hold` yang kini masih urung kita rintis wujud tipenya">

```rust,ignore
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-14/src/main.rs}}
```

</Listing>

Ekspektasi luaran tampilannya akan semacam ini, mengingat kedua dimensi `rect2` berukuran lebih mini ketimbang ukuran pada `rect1`, namun dimensi bujur sangkar `rect3` rupanya melebihi lebar `rect1`:

```text
Can rect1 hold rect2? true
Can rect1 hold rect3? false
```

Pasti maklum jikalau di rupa wujud perawakan tipe komponen fungsional ini, karena kita berurusan (We know we want to define a method), rupa tatanannya wajib mengendap di lingkup ekosistem blok (*so it will be within the `impl Rectangle` block*). Nama dari tipe *method* wujud penamaan _The method name will be `can_hold`, and it will take an immutable borrow of another `Rectangle` as a parameter_. Kita amati wujud (_We can tell what the type of the parameter will be by looking at the code that calls the method: `rect1.can_hold(&rect2)` passes in `&rect2`, which is an immutable borrow to `rect2`, an instance of `Rectangle`_). Merasuk paramater wujud logikanya lantaran (_This makes sense because we only need to read `rect2` (rather than write, which would mean we’d need a mutable borrow), and we want `main` to retain ownership of `rect2` so that we can use it again after calling the `can_hold` method_). Rupa wujud kembalian lantas (The return value of `can_hold` will be a Boolean, and the implementation will check whether the width and height of `self` are greater than the width and height of the other `Rectangle`, respectively). Mari suntik dan (_Let’s add the new `can_hold` method to the `impl` block from Listing 5-13, shown in Listing 5-15_).

<Listing number="5-15" file-name="src/main.rs" caption="Merealisasikan lantas menjabarkan wujud *method* tipe fungsional `can_hold` pada rupa _instance_ untuk wadah dari entitas pangkalan struktur (Rectangle) dengan meretas wujud isian masukan dari _Rectangle instance_ selaku tipe _parameter_">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-15/src/main.rs:here}}
```

</Listing>

Tatkala dieksekusi bersamaan (*When we run this code with the `main` function in Listing 5-14, we’ll get our desired output*), programnya bakal memuntahkan *output* (keluaran) persis seperti apa yang kita angankan. *Method-method* (metode) lumrahnya (*Methods can take multiple parameters that we add to the signature after the `self` parameter*), mampu dipasangi banyak parameter tambahan yang ditancapkan pas setelah peletakan *keyword* `self` pada tatanan *signature*-nya, dan kelak parameter tambahan tersebut bakal beroperasi layaknya *parameter* biasa seperti halnya sewaktu Anda memakai fungsi reguler.

### Fungsi Terkait (Associated Functions)

Semua rentetan deklarasi *functions* (fungsi) yang bersemayam dalam rentang cakupan sebuah pangkalan *impl block* disebut sebagai wujud _associated functions_ (fungsi terkait) sebab mereka terafiliasi dengan tipe perawakan yang sama persis sesuai letak penamaan struktur di sebelah *keyword* `impl` tersebut. Para _koder_ diperbolehkan mendefinisikan *associated functions* yang absen menempatkan *keyword* parameter rupa `self` sebagai urutan awalan argumen perdananya (*and thus are not methods*), sehingga otomatis ini menganulir derajatnya sebagai tipe _method_; fungsionalnya diturunkan sebatas fungsi bawaan pangkalan (*because they don’t need an instance of the type to work with*) karena jenis ini terbebas dari pengkondisian mewajibkan hadirnya sebuah *instance* tipe dalam operasinya. Kita lumayan kerap lho mendayagunakan fungsional parameter wujud macam begini: umpamanya sewaktu koder memanggil entitas *function* bertipe `String::from` yang secara terdedikasi direkatkan melekat di tipe bawaan wujud tipe `String`.

Deretan jenis _associated functions_ (fungsi terkait) yang absen dari status _method_ acapkali dipekerjakan layaknya alat pembuat _constructors_ (konstruktor) yang berperan krusial dalam melahirkan dan memantulkan kembalian tipe (_return a new instance of the struct_) wujud baru bagi entitas _struct_ miliknya. Sebutannya yang amat populer dipakai kalangan luas umumnya dinamakan dengan wujud alias nama rupa _`new`_, padahal sungguh perawakan tata nama semacam kata `new` ini tak memiliki *previlege* (keistimewaan khusus) layaknya _keyword_ pangkalan di ekosistem sintaks Rust yang di-*built-in* dari sononya. Contoh penggambarannya semisal begini: kita difasilitasi kebebasan membikin *associated function* beralias wujud nama tipe _(`square`)_ yang mana perawakan ini cuma menelan satu _parameter_ saja (yakni ukuran dimensinya), lantas parameter isian dimensinya digandakan pemakaiannya untuk parameter pengisi rentangan isian untuk lebar (_width_) sekaligus buat wujud rentangan tinggi (_height_). Teknik rupa demikian pastinya meringankan _(making it easier to create a square `Rectangle` rather than having to specify the same value twice)_ langkah dalam melahirkan suatu tipe *Rectangle* (segi empat), tanpa dituntut bertele-tele mendaftarkan rentangan tipe nilai ukurannya sejumlah *twice* (dua) kali:

<span class="filename">Filename: src/main.rs</span>

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/no-listing-03-associated-functions/src/main.rs:here}}
```

Pemakaian wujud kata kunci `Self` di tipe pengembalian rupa parameter maupun porsi _body_ (_return type and in the body of the function are aliases for the type that appears after the `impl` keyword, which in this case is `Rectangle`_) sesungguhnya ialah perawakan dari fungsi peng-aliasan tipe semata yang diletakkan pasca pendefinisian blok awalan dari `impl` tersebut, kalau mengacu padanan studi di tipe wujud atas itu berarti nama alias ini menggaung ke rentangan untuk rupa tipe nama *Rectangle*.

Demi memanggil entitas pangkalan tipe *associated function* tersebut, kita senantiasa mematuhi regulasi peletakan format pangkalan (*use the `::` syntax with the struct name; `let sq = Rectangle::square(3);` is an example*) pemisah `::` (simbol *double colon*). Fungsi perawakan (*This function is namespaced by the struct: The `::` syntax is used for both associated functions and namespaces created by modules*) bernaung dan ter-indeks (ter-*namespaced*) dengan penamaan wadah *struct* asalnya. Lambang pangkalan wujud (simbol `::`) dikerahkan melayani tak cuma di ranah _associated functions_ semata melainkan buat rupa ranah rute pendakian _namespaces_ bentukan atas komponen di wujud _modules_. Kita segera mendalami perihal paramater seluk beluk tentang (*We’ll discuss modules in Chapter 7*) komponen fitur dari rentangan tipe rupa *modules* dalam ulasan Bab ke-7 kelak.

### Lebih Dari Satu Blok `impl` (Multiple impl Blocks)

Seluruh tipe-tipe struct (*Each struct is allowed to have multiple `impl` blocks*) di legalkan dalam pemanfaatan jumlah struktur tatanan tipe ber-blok `impl` lebih dari satu buah *block*. Sebagai contoh (*For example, Listing 5-15 is equivalent to the code shown in Listing 5-16, which has each method in its own `impl` block*), tipe pangkalan contoh Listing 5-15 sepadan bentuk rentangan nilai tipe porsinya disaat koder mensandingkannya bersebelahan bersama *source code* Listing 5-16 ini, di mana di perawakan tersebut penempatan wujud *method* dideklarasikan murni pada rupa bentuk ruang kurungan wadah *impl block*-nya mandiri.

<Listing number="5-16" caption="Merombak wujud perawakan tipe Listing 5-15 dengan mendayagunakan rupa pemanfaatan bentuk lebih dari satu *impl blocks*">

```rust
{{#rustdoc_include ../listings/ch05-using-structs-to-structure-related-data/listing-05-16/src/main.rs:here}}
```

</Listing>

Tanpa porsi dari desakan rupa argumen yang genting (_There’s no reason to separate these methods into multiple `impl` blocks here, but this is valid syntax_), sesungguhnya memang tak wajar dan sia-sia rasanya menyekat fungsional tataan tipe _methods_ pangkalan semacam ginian pada ragam rupa bentuk bilik wujud blok parameter `impl` ganda (*multiple*), biar demikian wujud tata penulisan begini sah (_valid syntax_) di mata mesin *compiler*. Koder bakal merasakan (We’ll see a case in which multiple `impl` blocks are useful in Chapter 10) kepraktisan pendayagunaan atas pemecahan model wujud blok `impl` seperti pada materi rupa di pedalaman ulasan Bab 10 esok, spesifiknya sewaktu kita bertualang menjelajahi seluk beluk ekosistem untuk (_we discuss generic types and traits_).

## Rangkuman (Summary)

Entitas *struct* mengizinkan Anda untuk membidani pencetakan format-format tipe baru (*let you create custom types that are meaningful for your domain*) sehingga rancangan di aplikasi milik *domain* ekosistem buatan Anda terasa kian personal. Berkat peran peruntukan fitur *struct* ini _(By using structs, you can keep associated pieces of data connected to each other and name each piece to make your code clear)_, programer disenangkan dan dijembatani buat menggembok lantas menali keterikatan elemen data supaya selaras senada sebangun rupa fungsionalnya, sembari turut melabeli (memberi nama spesifik) kepada pecahan data parameternya, dan ini mutlak meringankan pemahaman koding untuk terkesan wujud kode paramater koding yang brilian plus *clear* (transparan). Pada rentang bilik wadah pangkalan paramater blok `impl` (_In `impl` blocks, you can define functions that are associated with your type_), koder difasilitasi menetapkan fungsi-fungsi tambahan khusus diracik untuk menjamah serta menemani ekosistem rupa dari parameter tipe itu bernaung. Adapun tatanan rentangan fungsionalitas tipe pangkalan dari sebuah perawakan *method* merupakan perpanjangan peran pada rentangan *associated function* semata, perwujudannya (metode) amat vital dalam upaya Anda mendaulat tingkah polah (_let you specify the behavior that instances of your structs have_) spesifik bagi semua per-wujud-an ragam instans dari turunan tipe wujud *structs* andalan koder.

Kendati rupa tipe _(But structs aren’t the only way you can create custom types: Let’s turn to Rust’s enum feature to add another tool to your toolbox)_ fungsionalitas dan khasiat fitur ini luar biasa membantunya, faktanya (*structs*) tak sendirian dinobatkan sebagai pemain pamungkas guna melahirkan bentuk koding paramater perancangan *custom types* (tipe kostumisasi sendiri). Ayo lantas mari kita selami lembar-lembar petualangan terbaru melongok rupa dari tipe wujud fitur ke-*enum*-an di ruang persenjataan bahasa *Rust*, bersiaplah menambahkan senjata rahasia (fitur `enum`) anyar di koper seperangkat gawai _toolbox_ Anda!

[enums]: ch06-00-enums.html
[trait-objects]: ch18-02-trait-objects.md
[public]: ch07-03-paths-for-referring-to-an-item-in-the-module-tree.html#exposing-paths-with-the-pub-keyword
[modules]: ch07-02-defining-modules-to-control-scope-and-privacy.html

{{#quiz quizzes/ch05-03-method-syntax-sec1.toml}}

{{#quiz quizzes/ch05-03-method-syntax-sec2.toml}}

