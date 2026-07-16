# Menggunakan Structs untuk Menyusun Data Terkait

Sebuah _struct_, atau _struktur_, adalah sebuah tipe data kustom yang memungkinkan Anda memaketkan (package)
bersama dan menamai beberapa nilai terkait yang membentuk kelompok yang bermakna. Jika
Anda terbiasa dengan bahasa berorientasi objek (object-oriented language), struct itu layaknya atribut data dari sebuah objek. 
Dalam bab ini, kita akan membandingkan dan membedakan antara tuple dan
struct untuk mengembangkan hal yang telah Anda ketahui serta mendemonstrasikan kapan struct merupakan
cara yang lebih baik untuk mengelompokkan data.

Kita akan mendemonstrasikan cara mendefinisikan dan membuat instans (instantiate) struct. Kita akan membahas cara
mendefinisikan fungsi terkait (associated functions), terutama jenis fungsi terkait yang disebut
sebagai _methods_ (metode), untuk menentukan perilaku (behavior) yang terkait dengan sebuah tipe struct. Struct dan enum
(dibahas pada Bab 6) merupakan blok bangunan dasar untuk membuat tipe-tipe baru dalam
domain program Anda demi memaksimalkan pemeriksaan tipe kompilasi (compile-time type checking) milik Rust.