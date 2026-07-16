## Mengumpulkan Semuanya: Perbandingan Kombinasi Memakai `Futures`, `Tasks`, dan `Threads` (Putting It All Together: Futures, Tasks, and Threads)

Sesuai (`As we saw in Chapter 16, threads provide one approach to concurrency`). Kita (`We’ve seen another approach in this chapter: using async with futures and streams`). Bila (`If you’re wondering when to choose one method over the other, the answer is: it depends!`) Seringkali (`And in many cases, the choice isn’t threads or async but rather threads and async`).

Sebagian (`Many operating systems have supplied threading-based concurrency models for decades now, and many programming languages support them as a result`). Namun (`However, these models are not without their tradeoffs`). Pada (`On many operating systems, they use a fair bit of memory for each thread`). Parameter (`Threads are also only an option when your operating system and hardware support them`). Kontras (`Unlike mainstream desktop and mobile computers, some embedded systems don’t have an OS at all, so they also don’t have threads`).

Sistem (`The async model provides a different—and ultimately complementary—set of tradeoffs`). Dalam (`In the async model, concurrent operations don’t require their own threads`). Bukannya (`Instead, they can run on tasks, as when we used trpl::spawn_task to kick off work from a synchronous function in the streams section`). Tipe (`A task is similar to a thread, but instead of being managed by the operating system, it’s managed by library-level code: the runtime`).

Pasti (`There’s a reason the APIs for spawning threads and spawning tasks are so similar`). Komponen (`Threads act as a boundary for sets of synchronous operations; concurrency is possible between threads`). Rupa (`Tasks act as a boundary for sets of asynchronous operations; concurrency is possible both between and within tasks, because a task can switch between futures in its body`). Akhirnya (`Finally, futures are Rust’s most granular unit of concurrency, and each future may represent a tree of other futures`). Lingkungan (`The runtime—specifically, its executor—manages tasks, and tasks manage futures`). Pada (`In that regard, tasks are similar to lightweight, runtime-managed threads with added capabilities that come from being managed by a runtime instead of by the operating system`).

Ini (`This doesn’t mean that async tasks are always better than threads (or vice versa)`). Eksekusi (`Concurrency with threads is in some ways a simpler programming model than concurrency with async`). Hal (`That can be a strength or a weakness`). Tipe (`Threads are somewhat “fire and forget”; they have no native equivalent to a future, so they simply run to completion without being interrupted except by the operating system itself`).

Lalu (`And it turns out that threads and tasks often work very well together, because tasks can (at least in some runtimes) be moved around between threads`). Faktanya (`In fact, under the hood, the runtime we’ve been using—including the spawn_blocking and spawn_task functions—is multithreaded by default!`) Sejumlah (`Many runtimes use an approach called work stealing to transparently move tasks around between threads, based on how the threads are currently being utilized, to improve the system’s overall performance`). Pendekatan (`That approach actually requires threads and tasks, and therefore futures`).

Sewaktu (`When thinking about which method to use when, consider these rules of thumb`):

- Jika (`If the work is very parallelizable (that is, CPU-bound), such as processing a bunch of data where each part can be processed separately, threads are a better choice`).
- Apabila (`If the work is very concurrent (that is, I/O-bound), such as handling messages from a bunch of different sources that may come in at different intervals or different rates, async is a better choice`).

Dan (`And if you need both parallelism and concurrency, you don’t have to choose between threads and async`). Peng-kode (`You can use them together freely, letting each play the part it’s best at`). Misal (`For example, Listing 17-25 shows a fairly common example of this kind of mix in real-world Rust code`).

<Listing number="17-25" caption="Mentransfer (`Sending messages with blocking code in a thread and awaiting the messages in an async block`)" file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-25/src/main.rs:all}}
```

</Listing>

Kami (`We begin by creating an async channel, then spawning a thread that takes ownership of the sender side of the channel using the move keyword`). Di (`Within the thread, we send the numbers 1 through 10, sleeping for a second between each`). Pamungkasnya (`Finally, we run a future created with an async block passed to trpl::block_on just as we have throughout the chapter`). Pada (`In that future, we await those messages, just as in the other message-passing examples we have seen`).

Merujuk (`To return to the scenario we opened the chapter with, imagine running a set of video encoding tasks using a dedicated thread (because video encoding is compute-bound) but notifying the UI that those operations are done with an async channel`). Terdapat (`There are countless examples of these kinds of combinations in real-world use cases`).

## Rangkuman (Summary)

Hal (`This isn’t the last you’ll see of concurrency in this book`). Program (`The project in Chapter 21 will apply these concepts in a more realistic situation than the simpler examples discussed here and compare problem-solving with threading versus tasks and futures more directly`).

Terlepas (`No matter which of these approaches you choose, Rust gives you the tools you need to write safe, fast, concurrent code—whether for a high-throughput web server or an embedded operating system`).

Maju (`Next, we’ll talk about idiomatic ways to model problems and structure solutions as your Rust programs get bigger`). Tambahan (`In addition, we’ll discuss how Rust’s idioms relate to those you might be familiar with from object-oriented programming`).

[ch16]: ch16-00-concurrency.html
[combining-futures]: ch17-03-more-futures.html#building-our-own-async-abstractions
[streams]: ch17-04-streams.html#composing-streams
[ch21]: ch21-00-final-project-a-web-server.html