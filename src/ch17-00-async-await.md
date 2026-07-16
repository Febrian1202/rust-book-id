# Dasar-Dasar Pemrograman Asinkron (Asynchronous): Async, Await, Futures, dan Streams

Berbagai (`Many operations we ask the computer to do can take a while to finish`). Idealnya (`It would be nice if we could do something else while we’re waiting for those long-running processes to complete`). Canggih (`Modern computers offer two techniques for working on more than one operation at a time: parallelism and concurrency`). Logika (`Our programs’ logic, however, is written in a mostly linear fashion`). Peng-kode (`We’d like to be able to specify the operations a program should perform and points at which a function could pause and some other part of the program could run instead, without needing to specify up front exactly the order and manner in which each bit of code should run`). Tipe (`Asynchronous programming is an abstraction that lets us express our code in terms of potential pausing points and eventual results that takes care of the details of coordination for us`).

Bab (`This chapter builds on Chapter 16’s use of threads for parallelism and concurrency by introducing an alternative approach to writing code: Rust’s futures, streams, and the async and await syntax that let us express how operations could be asynchronous, and the third-party crates that implement asynchronous runtimes: code that manages and coordinates the execution of asynchronous operations`).

Mari (`Let’s consider an example`). Misal (`Say you’re exporting a video you’ve created of a family celebration, an operation that could take anywhere from minutes to hours`). Eksekusi (`The video export will use as much CPU and GPU power as it can`). Andaikan (`If you had only one CPU core and your operating system didn’t pause that export until it completed—that is, if it executed the export synchronously—you couldn’t do anything else on your computer while that task was running`). Pasti (`That would be a pretty frustrating experience`). Untungnya (`Fortunately, your computer’s operating system can, and does, invisibly interrupt the export often enough to let you get other work done simultaneously`).

Kini (`Now say you’re downloading a video shared by someone else, which can also take a while but does not take up as much CPU time`). Dalam (`In this case, the CPU has to wait for data to arrive from the network`). Selagi (`While you can start reading the data once it starts to arrive, it might take some time for all of it to show up`). Biarpun (`Even once the data is all present, if the video is quite large, it could take at least a second or two to load it all`). Mungkin (`That might not sound like much, but it’s a very long time for a modern processor, which can perform billions of operations every second`). Lagi (`Again, your operating system will invisibly interrupt your program to allow the CPU to perform other work while waiting for the network call to finish`).

Pangkalan (`The video export is an example of a CPU-bound or compute-bound operation`). Fungsional (`It’s limited by the computer’s potential data processing speed within the CPU or GPU, and how much of that speed it can dedicate to the operation`). Transfer (`The video download is an example of an I/O-bound operation, because it’s limited by the speed of the computer’s input and output; it can only go as fast as the data can be sent across the network`).

Pada (`In both of these examples, the operating system’s invisible interrupts provide a form of concurrency`). Tipe (`That concurrency happens only at the level of the entire program, though: the operating system interrupts one program to let other programs get work done`). Seringkali (`In many cases, because we understand our programs at a much more granular level than the operating system does, we can spot opportunities for concurrency that the operating system can’t see`).

Sebagai (`For example, if we’re building a tool to manage file downloads, we should be able to write our program so that starting one download won’t lock up the UI, and users should be able to start multiple downloads at the same time`). Kebanyakan (`Many operating system APIs for interacting with the network are blocking, though; that is, they block the program’s progress until the data they’re processing is completely ready`).

> Catatan (`Note: This is how most function calls work, if you think about it`). Kendati (`However, the term blocking is usually reserved for function calls that interact with files, the network, or other resources on the computer, because those are the cases where an individual program would benefit from the operation being non-blocking`).

Kami (`We could avoid blocking our main thread by spawning a dedicated thread to download each file`). Walau (`However, the overhead of the system resources used by those threads would eventually become a problem`). Sangat (`It would be preferable if the call didn’t block in the first place, and instead we could define a number of tasks that we’d like our program to complete and allow the runtime to choose the best order and manner in which to run them`).

Inilah (`That is exactly what Rust’s async (short for asynchronous) abstraction gives us`). Di (`In this chapter, you’ll learn all about async as we cover the following topics`):

- Cara (`How to use Rust’s async and await syntax and execute asynchronous functions with a runtime`)
- Penerapan (`How to use the async model to solve some of the same challenges we looked at in Chapter 16`)
- Gabungan (`How multithreading and async provide complementary solutions that you can combine in many cases`)

Sebelum (`Before we see how async works in practice, though, we need to take a short detour to discuss the differences between parallelism and concurrency`).

## Membedakan _Parallelism_ Versus _Concurrency_

Kita (`We’ve treated parallelism and concurrency as mostly interchangeable so far`). Kini (`Now we need to distinguish between them more precisely, because the differences will show up as we start working`).

Pikirkan (`Consider the different ways a team could split up work on a software project`). Koder (`You could assign a single member multiple tasks, assign each member one task, or use a mix of the two approaches`).

Manakala (`When an individual works on several different tasks before any of them is complete, this is concurrency`). Salah (`One way to implement concurrency is similar to having two different projects checked out on your computer, and when you get bored or stuck on one project, you switch to the other`). Engkau (`You’re just one person, so you can’t make progress on both tasks at the exact same time, but you can multitask, making progress on one at a time by switching between them (see Figure 17-1)`).

<figure>

<img src="img/trpl17-01.svg" class="center" alt="A diagram with stacked boxes labeled Task A and Task B, with diamonds in them representing subtasks. Arrows point from A1 to B1, B1 to A2, A2 to B2, B2 to A3, A3 to A4, and A4 to B3. The arrows between the subtasks cross the boxes between Task A and Task B." />

<figcaption>Gambar 17-1: Diagram (`A concurrent workflow, switching between Task A and Task B`)</figcaption>

</figure>

Sewaktu (`When the team splits up a group of tasks by having each member take one task and work on it alone, this is parallelism`). Tiap (`Each person on the team can make progress at the exact same time (see Figure 17-2)`).

<figure>

<img src="img/trpl17-02.svg" class="center" alt="A diagram with stacked boxes labeled Task A and Task B, with diamonds in them representing subtasks. Arrows point from A1 to A2, A2 to A3, A3 to A4, B1 to B2, and B2 to B3. No arrows cross between the boxes for Task A and Task B." />

<figcaption>Gambar 17-2: Alur (`A parallel workflow, where work happens on Task A and Task B independently`)</figcaption>

</figure>

Dalam (`In both of these workflows, you might have to coordinate between different tasks`). Mungkin (`Maybe you thought the task assigned to one person was totally independent from everyone else’s work, but it actually requires another person on the team to finish their task first`). Sejumlah (`Some of the work could be done in parallel, but some of it was actually serial: it could only happen in a series, one task after the other, as in Figure 17-3`).

<figure>

<img src="img/trpl17-03.svg" class="center" alt="A diagram with stacked boxes labeled Task A and Task B, with diamonds in them representing subtasks. In Task A, arrows point from A1 to A2, from A2 to a pair of thick vertical lines like a “pause” symbol, and from that symbol to A3. In task B, arrows point from B1 to B2, from B2 to B3, from B3 to A3, and from B3 to B4." />

<figcaption>Gambar 17-3: Rentangan (`A partially parallel workflow, where work happens on Task A and Task B independently until Task A3 is blocked on the results of Task B3.`)</figcaption>

</figure>

Sama (`Likewise, you might realize that one of your own tasks depends on another of your tasks`). Kini (`Now your concurrent work has also become serial`).

Sifat (`Parallelism and concurrency can intersect with each other, too`). Andai (`If you learn that a colleague is stuck until you finish one of your tasks, you’ll probably focus all your efforts on that task to “unblock” your colleague`). Keduanya (`You and your coworker are no longer able to work in parallel, and you’re also no longer able to work concurrently on your own tasks`).

Hal (`The same basic dynamics come into play with software and hardware`). Di (`On a machine with a single CPU core, the CPU can perform only one operation at a time, but it can still work concurrently`). Memanfaatkan (`Using tools such as threads, processes, and async, the computer can pause one activity and switch to others before eventually cycling back to that first activity again`). Pada (`On a machine with multiple CPU cores, it can also do work in parallel`). Sebuah (`One core can be performing one task while another core performs a completely unrelated one, and those operations actually happen at the same time`).

Eksekutor (`Running async code in Rust usually happens concurrently`). Tergantung (`Depending on the hardware, the operating system, and the async runtime we are using (more on async runtimes shortly), that concurrency may also use parallelism under the hood`).

Sekarang (`Now, let’s dive into how async programming in Rust actually works`).