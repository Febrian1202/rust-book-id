# Konsep Pemrograman Umum (Common Programming Concepts)

Bab ini membahas berbagai konsep yang muncul di hampir semua bahasa pemrograman (programming language)
beserta (and) cara kerja mereka di dalam bahasa Rust. Pada hakikat (core) paling mendasarnya, sejumlah varian (Many) bahasa penulisan program berbagi bermacam persamaan konsep. Tanpa kecuali (None of) dari deretan beragam hal (the concepts presented in this chapter are unique to Rust) yang tak terbatas, di buku (but we’ll discuss them) ini akan dijabarkan seputar pembahasan di (in the) ranah Rust beserta penerjemahan tentang ragam panduannya (explain the conventions)
berkaitan dengan penggunaan mereka.

Lebih rincinya, (Specifically,) materi bakal membimbing tentang pengertian variabel (variables), basic types (tipe dasar), functions (fungsi-fungsi), penggunaan ulasan comments (komentar),
beserta hal pengenalan tentang alur kontrol (`control flow`). Kerangka kerja krusial dan mendasar demikian akan diimplementasikan (`These foundations will be`) senantiasa di berbagai tipe fungsi / file ber-(in every) ekstensi kode per-programan Rust, karena meresapinya semenjak di fase (and learning)
bawah (`them early`) mampu menghadiahi suatu struktur (will give you a strong) bangunan (core) yang kokoh bagi masa ke depan nanti.

> #### Kata Kunci (Keywords)
>
> Layaknya ragam banyak perbendaharaan pada berbagai jenis macam alat program bahasa kodingan lainnya (much as in other languages), pada bahasa perakit / pengembangan kode program yaitu pada Rust membekali dengan banyak himpunan (a set of) _kata kunci (keywords)_ khusus sebagai bahasa internal (_keywords_ that are reserved for use by the language only). Jangan lengah agar jangan lupa bahwasanya hal ini pun lantas (Keep in mind that you cannot use) tidak diperkenankan buat dicatut begitu saja jadi alat buat label nama atau inisial baik itu (these words as names of variables or) pada objek penamaan `variables` dan fungsinya. Segala rupa kumpulan _keywords_ banyak dispesifikkan demi menyasar serta mengerjakan sejumlah rupa instruksi spesial / istimewa (Most of the keywords have special meanings, and you’ll be using them to do various tasks in your Rust programs); selain adapula dari beberapa kata sandi kata unik (_a few_) padanya tak (have no current) berkaitan langsung sama metode fitur operasionalitas kekinian saat ini akan tetapi (but have been reserved for functionality that might be added to Rust in the future) sudah dikunci sebagai landasan fondasi seumpama sewaktu-waktu bakal dipergunakan ke (added to) Rust kelak di hari depan. Kamu akan dengan lapang menjumpai ragam daftaran macam (You can find the list of the keywords in) kata unik pada referensi [Appendix A][appendix_a]<!-- ignore -->.

[appendix_a]: appendix-01-keywords.md