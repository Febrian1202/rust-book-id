# Konsep Pemrograman Umum (Common Programming Concepts)

Bab ini membahas berbagai konsep yang muncul di hampir semua bahasa pemrograman beserta cara kerja mereka di dalam bahasa Rust. Pada dasarnya, banyak bahasa pemrograman berbagi bermacam persamaan konsep. Konsep-konsep yang dihadirkan pada bab ini tidak semata-mata dikhususkan dan eksklusif untuk Rust semata, tetapi kita akan membicarakan mereka di ranah bahasa Rust beserta konvensi penulisannya.

Secara spesifik, materi ini akan membimbing tentang pengertian variabel (*variables*), tipe dasar (*basic types*), fungsi-fungsi (*functions*), penggunaan komentar (*comments*), beserta pengenalan mengenai alur kontrol (*control flow*). Kerangka kerja mendasar ini akan senantiasa digunakan di dalam setiap penulisan program Rust, dan mempelajarinya sejak dini akan memberimu fondasi pemrograman yang kuat di masa mendatang.

> #### Kata Kunci (Keywords)
>
> Layaknya bahasa pemrograman lain, bahasa pemrograman Rust membekali dengan sejumlah _kata kunci (keywords)_ khusus sebagai instruksi internal bahasa. Pastikan Anda mengingatnya dan dilarang untuk menjadikannya sebagai penamaan variabel maupun nama dari suatu fungsi. Kebanyakan dari *keyword* yang ada ini menspesifikasikan berbagai tugas dalam kode Rust, dan beberapa di antaranya tidak memiliki fungsi langsung saat ini melainkan hanya disiapkan (di-*reserved*) karena fungsionalitasnya diproyeksikan akan dikembangkan di masa mendatang. Anda dapat menemukan rincian informasinya lewat referensi [Appendix A][appendix_a]<!-- ignore -->.

[appendix_a]: appendix-01-keywords.md