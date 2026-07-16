## Referensi dan Peminjaman (References and Borrowing)

Kendala dengan kode *tuple* di Listing 4-5 adalah kita harus mengembalikan (return)
tipe `String` ke fungsi pemanggil (calling function) agar kita masih dapat menggunakan `String` tersebut setelah
pemanggilan `calculate_length`, karena tipe `String` tersebut telah dipindahkan (moved) ke dalam
`calculate_length`. Sebagai gantinya, kita bisa memberikan sebuah *reference* (referensi) ke nilai `String` tersebut.
Sebuah *reference* layaknya sebuah pointer dalam hal ia merupakan sebuah alamat yang bisa kita ikuti untuk mengakses
data yang tersimpan di alamat tersebut; data tersebut dimiliki (owned) oleh variabel lain.
Tidak seperti pointer, sebuah referensi dijamin akan menunjuk (point) ke sebuah nilai yang sah (valid) dari
tipe tertentu selama masa pakai referensi tersebut.

Berikut adalah bagaimana Anda akan mendefinisikan dan menggunakan fungsi `calculate_length` yang memiliki
sebuah referensi ke sebuah objek sebagai sebuah parameter daripada mengambil kepemilikan (taking ownership) dari nilai tersebut:

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-07-reference/src/main.rs:all}}
```

</Listing>

Pertama, perhatikan bahwa semua kode *tuple* di bagian deklarasi variabel dan pada
nilai kembalian fungsi (function return value) sudah lenyap. Kedua, perhatikanlah bahwa kita meng-oper `&s1` ke dalam
`calculate_length` dan, pada definisinya, kita mengambil tipe data `&String` daripada sekadar
`String`. Tanda-tanda *ampersand* (simbol &) ini melambangkan sebuah referensi (references), dan tanda tersebut mengizinkan Anda untuk merujuk ke
sebuah nilai tanpa harus mengambil alih kepemilikannya (taking ownership of it). Gambar 4-6 melukiskan ilustrasi untuk konsep ini.

<img alt="Three tables: the table for s contains only a pointer to the table
for s1. The table for s1 contains the stack data for s1 and points to the
string data on the heap." src="img/trpl04-06.svg" class="center" />

<span class="caption">Gambar 4-6: Diagram visual dari tipe `&String` `s` yang menunjuk ke
arah `String` `s1`</span>

> Catatan: Kebalikan (The opposite) dari referencing (mereferensikan) dengan memakai simbol `&` adalah _dereferencing_ (mendereferensikan), yang
> diselesaikan melalui bantuan operator *dereference*, `*`. Kita kelak akan menjumpai beberapa pendayagunaan akan
> operator dereferensi pada Bab 8 dan mendiskusikan berbagai rincian dari *dereferencing* pada
> Bab 15.

Mari telusuri lebih dekat tentang pemanggilan fungsi tersebut:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-07-reference/src/main.rs:here}}
```

Sintaks `&s1` memungkinkan kita untuk membuat referensi yang merujuk pada nilai `s1`
tetapi tidak mengambil alih kepemilikannya (does not own it). Karena tidak mengambil alih kepemilikan, nilai yang dirujuk oleh referensi ini tidak akan dihapus (dropped) saat referensi tersebut berhenti digunakan.

Demikian pula, penanda (*signature*) dari fungsi tersebut menggunakan `&` untuk menunjukkan
bahwa tipe parameter `s` adalah sebuah referensi. Mari kita tambahkan beberapa penjelasan:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-08-reference-with-annotations/src/main.rs:here}}
```

Cakupan (*scope*) variabel `s` sama halnya seperti parameter fungsi pada umumnya, tetapi nilai yang ditunjuk oleh referensi tidak akan dihapus (dropped)
ketika `s` berhenti digunakan, karena `s` tidak memilikinya (doesn't have ownership). Ketika sebuah fungsi memiliki parameter berupa referensi alih-alih nilai aktual, kita tidak perlu mengembalikan nilai tersebut untuk mengembalikan kepemilikannya, karena kita tidak pernah mengambil kepemilikannya sedari awal.

Tindakan membuat referensi ini kita sebut sebagai peminjaman (*borrowing*). Seperti halnya di dunia nyata, jika seseorang memiliki sesuatu,
Anda dapat meminjamnya. Setelah selesai meminjam, Anda harus mengembalikannya. Anda tidak memilikinya.

Lantas, apa yang terjadi jika kita mencoba mengubah sesuatu yang sedang kita pinjam? Cobalah kode pada Listing 4-6. Peringatan: Kode ini tidak akan jalan!

<Listing number="4-6" file-name="src/main.rs" caption="Mencoba untuk memodifikasi sebuah nilai pinjaman">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/listing-04-06/src/main.rs}}
```

</Listing>

Berikut pesan galat (error) yang didapat:

```console
{{#include ../listings/ch04-understanding-ownership/listing-04-06/output.txt}}
```

Sama halnya dengan variabel yang secara bawaan (*default*) tidak dapat diubah (*immutable*), begitu pula dengan referensi. Kita tidak diizinkan untuk mengubah nilai dari sebuah referensi.

### Referensi *Mutable* (Dapat Diubah) / Mutable References

Kita bisa memperbaiki kode dari Listing 4-6 sehingga memungkinkan kita untuk memodifikasi nilai pinjaman hanya dengan beberapa perubahan kecil, yakni dengan menggunakan referensi yang dapat diubah (*mutable reference*):

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-09-fixes-listing-04-06/src/main.rs}}
```

</Listing>

Pertama, kita ubah `s` menjadi `mut`. Lalu, kita membuat referensi *mutable* (dapat diubah) dengan `&mut s` pada saat kita memanggil fungsi `change`, dan memperbarui *signature* (penanda) fungsinya agar menerima sebuah referensi *mutable* menggunakan `some_string: &mut String`. Ini dengan jelas menunjukkan bahwa fungsi `change` akan memodifikasi (mutate) nilai yang dipinjamnya.

Referensi *mutable* memiliki satu batasan besar: Jika Anda memiliki referensi *mutable* ke sebuah nilai, Anda tidak boleh memiliki referensi lain ke nilai tersebut. Kode yang mencoba membuat dua referensi *mutable* ke `s` ini akan gagal dikompilasi:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-10-multiple-mut-not-allowed/src/main.rs:here}}
```

</Listing>

Berikut pesan galatnya:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-10-multiple-mut-not-allowed/output.txt}}
```

Pesan error ini menyatakan bahwa kode tersebut tidak valid karena kita tidak dapat meminjam `s` sebagai referensi mutable lebih dari satu kali secara bersamaan. Peminjaman *mutable* pertama dilakukan di `r1` dan harus bertahan hingga ia digunakan dalam fungsi `println!`, tetapi antara saat pembuatan referensi *mutable* itu dan penggunaannya, kita mencoba membuat referensi *mutable* lain di `r2` yang meminjam data yang sama seperti `r1`.

Batasan yang mencegah beberapa referensi *mutable* ke data yang sama pada saat bersamaan ini memungkinkan modifikasi (*mutation*), namun dalam kontrol yang sangat ketat. Hal ini adalah sesuatu yang sering membuat pengguna baru Rust (*Rustaceans*) kesulitan, karena sebagian besar bahasa memperbolehkan Anda melakukan modifikasi kapan pun Anda mau. Keuntungan dari pembatasan ini adalah Rust dapat mencegah terjadinya keadaan balapan (data race) pada saat *compile time* (waktu kompilasi). Sebuah *data race* (keadaan balapan) mirip dengan *race condition*, dan terjadi saat ketiga perilaku ini muncul:

- Dua pointer atau lebih mengakses data yang sama pada saat yang sama.
- Setidaknya salah satu dari pointer tersebut digunakan untuk menulis (write) data.
- Tidak ada mekanisme sinkronisasi (synchronize) akses ke data tersebut.

*Data race* menyebabkan perilaku yang tidak terdefinisi (undefined behavior) dan bisa menjadi sulit untuk diidentifikasi serta diperbaiki saat Anda melacaknya pada saat *runtime*; Rust mencegah masalah ini dengan menolak mengkompilasi kode yang berpotensi memiliki *data race*.

Seperti biasa, kita bisa menggunakan kurung kurawal `{}` untuk membuat cakupan (*scope*) baru, yang memungkinkan kita memiliki beberapa referensi *mutable*, asalkan mereka tidak ada secara bersamaan:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-11-muts-in-separate-scopes/src/main.rs:here}}
```

Rust juga menerapkan aturan serupa dalam menggabungkan referensi mutable dan immutable. Kode di bawah ini akan memicu error:

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-12-immutable-and-mutable-not-allowed/src/main.rs:here}}
```

Berikut pesannya:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-12-immutable-and-mutable-not-allowed/output.txt}}
```

Hore! Kita tidak diperbolehkan memiliki referensi *mutable* sementara kita masih memiliki referensi *immutable* ke nilai yang sama.

Pengguna dari referensi *immutable* pasti tidak mengharapkan nilainya tiba-tiba berubah begitu saja tanpa sepengetahuan mereka! Namun, memiliki beberapa referensi *immutable* secara bersamaan masih diizinkan karena siapapun yang sekadar membaca datanya, tidak akan punya kuasa untuk memengaruhi pengguna lain yang sedang membaca data tersebut.

Perhatikan bahwa cakupan (scope) dari suatu referensi berawal saat ia diperkenalkan dan akan berakhir sesaat setelah referensi tersebut terakhir kali digunakan. Sebagai contoh, kode ini akan berhasil dikompilasi karena penggunaan terakhir dari referensi *immutable* berada di *statement* `println!`, yaitu sebelum referensi *mutable* dideklarasikan:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-13-reference-scope-ends/src/main.rs:here}}
```

Cakupan dari referensi *immutable* `r1` dan `r2` berakhir sesudah `println!` ketika mereka untuk terakhir kalinya digunakan, dan penggunaan terakhir ini terjadi sebelum referensi *mutable* `r3` dibuat. Cakupan mereka tidak tumpang tindih (*overlap*), jadi kode ini diizinkan: Kompiler dapat memastikan bahwa referensi tersebut tidak lagi digunakan sebelum akhir dari suatu lingkup (*scope*).

Meskipun memecahkan pesan error _borrowing_ terkadang membuat frustrasi, ingatlah bahwa kompiler Rust sedang menunjukkan potensi keberadaan *bug* lebih awal (saat kompilasi, bukan *runtime*) dan ia menunjukkan dengan akurat di mana masalahnya. Lantas, Anda tidak perlu repot-repot melacak mengapa nilai datanya tidak sesuai dengan apa yang Anda perkirakan.

### Referensi Dangling / Menggantung (Dangling References)

Pada bahasa yang mendukung pointer, mudah sekali membuat kesalahan dengan menciptakan *dangling pointer* secara tak sengaja—yakni sebuah pointer yang menunjuk (reference) ke lokasi di memori yang mungkin telah diberikan ke orang lain—dengan cara membebaskan (freeing) sebagian memori dan tetap membiarkan pointer menunjuk ke memori tersebut. Sebaliknya pada Rust, kompilernya menjamin referensi tidak akan pernah berstatus _dangling reference_: Jika Anda memiliki sebuah referensi ke suatu data, kompilernya akan menjamin bahwa datanya tidak akan keluar dari *scope* (*out of scope*) sebelum referensinya juga terhapus.

Mari kita coba membuat *dangling reference* untuk melihat bagaimana Rust mencegah hal ini melalui sebuah laporan kompilasi:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-14-dangling-reference/src/main.rs}}
```

</Listing>

Berikut pesannya:

```console
{{#include ../listings/ch04-understanding-ownership/no-listing-14-dangling-reference/output.txt}}
```

Pesan error ini menyinggung sebuah fitur yang belum kita bahas: *lifetimes* (masa hidup/waktu pakai). Nanti kita akan membahas *lifetimes* secara terperinci di Bab 10. Namun, jika Anda abaikan perihal *lifetimes*, pesannya mencakup informasi penting terkait mengapa kode ini bermasalah:

```text
this function's return type contains a borrowed value, but there is no value
for it to be borrowed from
```
(Tipe kembali fungsi ini berisi sebuah nilai yang dipinjam, tetapi tak ada lagi nilainya)

Mari telaah lebih dekat tentang apa yang terjadi pada setiap langkah di dalam kode pengecoh (*dangle code*) ini:

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-15-dangling-reference-annotated/src/main.rs:here}}
```

</Listing>

Karena `s` dibuat di dalam fungsi `dangle`, maka saat kodenya selesai dieksekusi, nilai `s` akan di-dealokasikan / dibersihkan. Tetapi, kita malah mencoba mengembalikan (*return*) referensinya. Hal ini berarti referensi tersebut akan merujuk ke tipe `String` yang sudah tidak sah (invalid). Sungguh tak patut! Rust tak akan membiarkannya.

Solusi dari persoalan ini adalah dengan mengembalikan `String`-nya secara langsung:

```rust
{{#rustdoc_include ../listings/ch04-understanding-ownership/no-listing-16-no-dangle/src/main.rs:here}}
```

Kode ini berjalan tanpa hambatan. Kepemilikan (*ownership*) akan dipindahkan (*moved*), dan tidak ada sesuatu yang di-dealokasikan (dibersihkan).

### Aturan-Aturan Mengenai Referensi (The Rules of References)

Mari rekap kembali apa saja yang telah kita pelajari dari referensi (*references*):

- Pada saat kapanpun, Anda hanya diizinkan untuk memiliki tepat satu referensi mutable *atau* memiliki referensi *immutable* sebanyak apapun.
- Referensi haruslah senantiasa menunjuk (*valid*).

Selanjutnya, mari berlanjut ke perihal rupa jenis dari tipe referensi lainnya: *slices* (potongan).

{{#quiz quizzes/ch04-02-references-sec1-basics.toml}}

{{#quiz quizzes/ch04-02-references-sec2-perms.toml}}

{{#quiz quizzes/ch04-02-references-sec3-safety.toml}}

