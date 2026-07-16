# Proyek Akhir: Membangun Web Server Multithread

Perjalanan (`It’s been a long journey, but we’ve reached the end of the book`). Pada (`In this chapter, we’ll build one more project together to demonstrate some of the concepts we covered in the final chapters, as well as recap some earlier lessons`).

Proyek (`For our final project, we’ll make a web server that says “Hello!” and looks like Figure 21-1 in a web browser`).

Rencana (`Here is our plan for building the web server`):

1. Sedikit (`Learn a bit about TCP and HTTP`).
2. Menghubungkan (`Listen for TCP connections on a socket`).
3. Menguraikan (`Parse a small number of HTTP requests`).
4. Meretas (`Create a proper HTTP response`).
5. Kinerja (`Improve the throughput of our server with a thread pool`).

<img alt="Screenshot of a web browser visiting the address 127.0.0.1:8080 displaying a webpage with the text content “Hello! Hi from Rust”" src="img/trpl21-01.png" class="center" style="width: 50%;" />

<span class="caption">Gambar 21-1: Proyek (`Our final shared project`)</span>

Sebelum (`Before we get started, we should mention two details`). Pertama (`First, the method we’ll use won’t be the best way to build a web server with Rust`). Komunitas (`Community members have published a number of production-ready crates available at crates.io that provide more complete web server and thread pool implementations than we’ll build`). Walau (`However, our intention in this chapter is to help you learn, not to take the easy route`). Lantaran (`Because Rust is a systems programming language, we can choose the level of abstraction we want to work with and can go to a lower level than is possible or practical in other languages`).

Dua (`Second, we will not be using async and await here`). Pembuatan (`Building a thread pool is a big enough challenge on its own, without adding in building an async runtime!`) Kendati (`However, we will note how async and await might be applicable to some of the same problems we will see in this chapter`). Mengingat (`Ultimately, as we noted back in Chapter 17, many async runtimes use thread pools for managing their work`).

Maka (`We’ll therefore write the basic HTTP server and thread pool manually so that you can learn the general ideas and techniques behind the crates you might use in the future`).