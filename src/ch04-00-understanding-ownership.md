# Memahami Kepemilikan (Ownership)

Konsep Kepemilikan (Ownership) adalah fitur Rust yang paling unik dan memiliki implikasi mendalam bagi seluruh
bahasa ini. Ia memungkinkan Rust untuk memberikan jaminan keamanan memori (memory safety) tanpa
membutuhkan _garbage collector_, sehingga sangat penting untuk memahami bagaimana *ownership*
bekerja. Dalam bab ini, kita akan membahas mengenai *ownership* serta beberapa fitur
terkait: peminjaman (borrowing), *slices*, dan bagaimana Rust menyusun data di dalam memori.