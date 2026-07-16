# Memahami Kepemilikan (*Ownership*)

Kepemilikan (*ownership*) adalah fitur Rust yang paling unik dan berdampak besar pada bahasa ini secara keseluruhan. Fitur inilah yang memungkinkan Rust menjamin keamanan memori (*memory safety*) tanpa perlu menggunakan *garbage collector*, sehingga sangat penting bagi kita untuk memahami cara kerjanya. Pada bab ini, kita akan membahas *ownership* beserta beberapa fitur yang berkaitan dengannya: peminjaman (*borrowing*), *slices*, dan bagaimana Rust menyimpan data di dalam memori.
