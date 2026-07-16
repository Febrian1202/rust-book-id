# Pendahuluan

> Catatan: Edisi buku ini sama dengan [Bahasa Pemrograman Rust][nsprust]
> yang tersedia dalam format cetak dan ebook dari [No Starch
> Press][nsp].

[nsprust]: https://nostarch.com/rust-programming-language-3rd-edition
[nsp]: https://nostarch.com/

Selamat datang di _Bahasa Pemrograman Rust_, sebuah buku pengantar tentang Rust.
Bahasa pemrograman Rust membantu Anda menulis perangkat lunak yang lebih cepat dan lebih andal.
Ergonomi tingkat tinggi dan kontrol tingkat rendah sering kali bertentangan dalam
desain bahasa pemrograman; Rust menantang konflik tersebut. Melalui penyeimbangan
kapasitas teknis yang kuat dan pengalaman pengembang yang luar biasa, Rust memberi Anda opsi
untuk mengontrol detail tingkat rendah (seperti penggunaan memori) tanpa semua kerumitan
yang secara tradisional terkait dengan kontrol semacam itu.

## Untuk Siapa Rust Ini

Rust sangat ideal untuk banyak orang karena berbagai alasan. Mari kita lihat beberapa
kelompok yang paling penting.

### Tim Pengembang

Rust terbukti menjadi alat yang produktif untuk berkolaborasi di antara tim
pengembang besar dengan berbagai tingkat pengetahuan pemrograman sistem. Kode
tingkat rendah rentan terhadap berbagai bug yang tidak kentara, yang pada sebagian besar bahasa lain hanya dapat
ditangkap melalui pengujian ekstensif dan tinjauan kode yang cermat oleh pengembang
berpengalaman. Di Rust, kompiler bertindak sebagai penjaga gerbang dengan menolak untuk
mengkompilasi kode dengan bug yang sulit dipahami ini, termasuk bug konkurensi. Dengan bekerja
bersama kompiler, tim dapat menghabiskan waktunya untuk berfokus pada logika
program alih-alih mengejar bug.

Rust juga menghadirkan alat pengembang kontemporer ke dunia pemrograman sistem:

- Cargo, manajer dependensi dan alat pembuat yang disertakan, membuat penambahan,
  kompilasi, dan pengelolaan dependensi menjadi tidak menyakitkan dan konsisten di seluruh ekosistem
  Rust.
- Alat pemformatan `rustfmt` memastikan gaya pengkodean yang konsisten di seluruh
  pengembang.
- Rust Language Server mendukung integrasi lingkungan pengembangan terintegrasi (IDE)
  untuk penyelesaian kode dan pesan kesalahan sebaris.

Dengan menggunakan alat-alat ini dan lainnya dalam ekosistem Rust, pengembang dapat
produktif saat menulis kode tingkat sistem.

### Pelajar

Rust adalah untuk pelajar dan mereka yang tertarik belajar tentang konsep
sistem. Menggunakan Rust, banyak orang telah belajar tentang topik seperti pengembangan sistem
operasi. Komunitas ini sangat ramah dan senang menjawab
pertanyaan pelajar. Melalui upaya seperti buku ini, tim Rust ingin
membuat konsep sistem lebih mudah diakses oleh lebih banyak orang, terutama mereka yang baru
dalam pemrograman.

### Perusahaan

Ratusan perusahaan, besar dan kecil, menggunakan Rust dalam produksi untuk berbagai
tugas, termasuk alat baris perintah, layanan web, alat DevOps, perangkat tertanam,
analisis dan transcoding audio dan video, mata uang kripto,
bioinformatika, mesin pencari, aplikasi Internet of Things, pembelajaran mesin,
dan bahkan bagian utama dari peramban web Firefox.

### Pengembang Open Source

Rust adalah untuk orang-orang yang ingin membangun bahasa pemrograman Rust, komunitas,
alat pengembang, dan pustaka. Kami akan sangat senang jika Anda berkontribusi pada bahasa
Rust.

### Orang yang Menghargai Kecepatan dan Stabilitas

Rust adalah untuk orang-orang yang mendambakan kecepatan dan stabilitas dalam suatu bahasa. Dengan kecepatan, kami
bermaksud seberapa cepat kode Rust dapat berjalan dan kecepatan Rust memungkinkan Anda
menulis program. Pemeriksaan kompiler Rust memastikan stabilitas melalui penambahan fitur
dan pemfaktoran ulang (refactoring). Ini kontras dengan kode warisan rapuh dalam
bahasa tanpa pemeriksaan ini, yang sering kali ditakuti pengembang untuk diubah. Dengan
mengupayakan abstraksi tanpa biaya (zero-cost abstractions)—fitur tingkat lebih tinggi yang dikompilasi menjadi
kode tingkat lebih rendah secepat kode yang ditulis secara manual—Rust berusaha membuat kode
yang aman menjadi kode yang cepat juga.

Bahasa Rust berharap dapat mendukung banyak pengguna lain juga; mereka yang disebutkan
di sini hanyalah beberapa pemangku kepentingan terbesar. Secara keseluruhan, ambisi
terbesar Rust adalah untuk menghilangkan pengorbanan (trade-offs) yang telah diterima pemrogram selama
beberapa dekade dengan memberikan keamanan _dan_ produktivitas, kecepatan _dan_ ergonomi. Cobalah
Rust, dan lihat apakah pilihannya cocok untuk Anda.

## Untuk Siapa Buku Ini

Buku ini mengasumsikan bahwa Anda telah menulis kode dalam bahasa pemrograman lain, tetapi
buku ini tidak membuat asumsi apa pun tentang bahasa apa itu. Kami telah mencoba membuat
materi dapat diakses secara luas oleh mereka yang berasal dari berbagai latar belakang
pemrograman. Kami tidak menghabiskan banyak waktu berbicara tentang apa _itu_ pemrograman
atau bagaimana memikirkannya. Jika Anda benar-benar baru dalam pemrograman, Anda akan
lebih baik membaca buku yang secara khusus memberikan pengenalan ke
pemrograman.

## Cara Menggunakan Buku Ini

Secara umum, buku ini mengasumsikan bahwa Anda membacanya secara berurutan dari depan ke
belakang. Bab-bab selanjutnya dibangun di atas konsep dalam bab-bab sebelumnya, dan bab-bab
sebelumnya mungkin tidak mempelajari detail tentang topik tertentu tetapi akan meninjau kembali
topik tersebut di bab selanjutnya.

Anda akan menemukan dua jenis bab dalam buku ini: bab konsep dan bab proyek.
Dalam bab konsep, Anda akan belajar tentang aspek Rust. Dalam bab proyek,
kita akan membangun program kecil bersama, menerapkan apa yang telah Anda pelajari sejauh ini.
Bab 2, Bab 12, dan Bab 21 adalah bab proyek; sisanya adalah
bab konsep.

**Bab 1** menjelaskan cara menginstal Rust, cara menulis program "Halo, dunia!",
dan cara menggunakan Cargo, manajer paket dan alat pembuat (build tool) Rust. **Bab
2** adalah pengantar langsung untuk menulis program di Rust, dengan Anda membuat
permainan tebak angka. Di sini, kami membahas konsep pada tingkat tinggi, dan bab-bab
selanjutnya akan memberikan detail tambahan. Jika Anda ingin langsung mengotori tangan Anda,
Bab 2 adalah tempatnya. Jika Anda adalah pembelajar yang sangat
teliti yang lebih suka mempelajari setiap detail sebelum beralih ke
berikutnya, Anda mungkin ingin melompati Bab 2 dan langsung ke **Bab 3**, yang
membahas fitur Rust yang mirip dengan bahasa pemrograman lain;
kemudian, Anda dapat kembali ke Bab 2 saat Anda ingin mengerjakan proyek yang menerapkan
detail yang telah Anda pelajari.

Di **Bab 4**, Anda akan belajar tentang sistem kepemilikan (ownership system) Rust. **Bab 5**
membahas structs dan metode. **Bab 6** mencakup enums, ekspresi `match`,
dan konstruk alur kontrol `if let` serta `let...else`. Anda akan menggunakan structs
dan enums untuk membuat tipe kustom.

Di **Bab 7**, Anda akan belajar tentang sistem modul Rust dan tentang aturan privasi
untuk mengatur kode Anda dan antarmuka pemrograman aplikasi (API) publiknya.
**Bab 8** membahas beberapa struktur data koleksi umum yang disediakan
pustaka standar: vektor, string, dan hash map. **Bab 9**
menjelajahi filosofi dan teknik penanganan kesalahan (error-handling) Rust.

**Bab 10** menggali tipe generik, traits, dan lifetimes, yang memberi Anda
kekuatan untuk menentukan kode yang berlaku untuk berbagai tipe. **Bab 11** adalah semua
tentang pengujian (testing), yang bahkan dengan jaminan keamanan Rust diperlukan untuk memastikan
bahwa logika program Anda benar. Di **Bab 12**, kita akan membangun implementasi kita
sendiri dari subset fungsionalitas dari alat baris perintah `grep`
yang mencari teks dalam file. Untuk ini, kita akan menggunakan banyak konsep
yang kita bahas di bab-bab sebelumnya.

**Bab 13** menjelajahi closures dan iterator: fitur Rust yang berasal dari
bahasa pemrograman fungsional. Di **Bab 14**, kita akan memeriksa Cargo secara
lebih mendalam dan berbicara tentang praktik terbaik untuk membagikan pustaka Anda dengan
orang lain. **Bab 15** membahas smart pointers yang disediakan oleh pustaka standar
dan traits yang mengaktifkan fungsionalitasnya.

Di **Bab 16**, kita akan membahas berbagai model pemrograman
konkuren dan berbicara tentang bagaimana Rust membantu Anda memprogram di banyak thread
tanpa rasa takut (fearlessly). Di **Bab 17**, kita membangun di atas itu dengan mengeksplorasi sintaks async dan
await Rust, bersama dengan tasks, futures, dan streams, serta model konkurensi
ringan yang mereka aktifkan.

**Bab 18** melihat bagaimana idiom Rust dibandingkan dengan prinsip-prinsip pemrograman berorientasi objek
yang mungkin Anda kenal. **Bab 19** adalah referensi pada
pola (patterns) dan pencocokan pola, yang merupakan cara ampuh untuk mengekspresikan ide
di seluruh program Rust. **Bab 20** berisi kumpulan topik tingkat lanjut
yang menarik, termasuk unsafe Rust, macros, dan lebih banyak tentang lifetimes,
traits, tipe, fungsi, dan closures.

Di **Bab 21**, kita akan menyelesaikan proyek di mana kita akan mengimplementasikan
server web multithread tingkat rendah!

Akhirnya, beberapa apendiks berisi informasi berguna tentang bahasa ini dalam
format yang lebih seperti referensi. **Apendiks A** mencakup kata kunci Rust, **Apendiks
B** mencakup operator dan simbol Rust, **Apendiks C** mencakup derivable traits
yang disediakan oleh pustaka standar, **Apendiks D** mencakup beberapa alat pengembangan
yang berguna, dan **Apendiks E** menjelaskan edisi (editions) Rust. Di **Apendiks F**, Anda dapat
menemukan terjemahan buku ini, dan di **Apendiks G** kita akan membahas bagaimana Rust
dibuat dan apa itu nightly Rust.

Tidak ada cara yang salah untuk membaca buku ini: Jika Anda ingin melompat maju, lakukan saja!
Anda mungkin harus melompat kembali ke bab-bab sebelumnya jika Anda mengalami
kebingungan. Tetapi lakukan apa pun yang berhasil untuk Anda.

<span id="ferris"></span>

Bagian penting dari proses belajar Rust adalah belajar cara membaca
pesan kesalahan yang ditampilkan kompiler: Ini akan memandu Anda menuju kode yang berfungsi.
Karena itu, kami akan memberikan banyak contoh yang tidak dapat dikompilasi bersama dengan pesan kesalahan
yang akan ditunjukkan oleh kompiler dalam setiap situasi. Ketahuilah bahwa jika Anda memasukkan
dan menjalankan contoh acak, itu mungkin tidak dapat dikompilasi! Pastikan Anda membaca
teks di sekitarnya untuk melihat apakah contoh yang Anda coba jalankan dimaksudkan untuk
gagal (error). Dalam kebanyakan situasi, kami akan memandu Anda ke versi yang benar dari kode apa pun
yang tidak dapat dikompilasi. Ferris juga akan membantu Anda membedakan kode yang tidak
dimaksudkan untuk bekerja:

| Ferris                                                                                                           | Arti                                             |
| ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| <img src="img/ferris/does_not_compile.svg" class="ferris-explain" alt="Ferris dengan tanda tanya"/>              | Kode ini tidak dapat dikompilasi!                |
| <img src="img/ferris/panics.svg" class="ferris-explain" alt="Ferris mengangkat capitnya"/>                       | Kode ini panic (panik)!                          |
| <img src="img/ferris/not_desired_behavior.svg" class="ferris-explain" alt="Ferris dengan satu capit terangkat, mengangkat bahu"/> | Kode ini tidak menghasilkan perilaku yang diinginkan. |

Dalam kebanyakan situasi, kami akan memandu Anda ke versi yang benar dari kode apa pun yang
tidak dapat dikompilasi.

## Kode Sumber (Source Code)

File sumber dari mana buku ini dibuat dapat ditemukan di
[GitHub][book].

[book]: https://github.com/rust-lang/book/tree/main/src
