## Menutup Paramater Operasional Server Secara Pakem Plus Rupa Pembersihan `Shutdown` (Graceful Shutdown and Cleanup)

Skrip (`The code in Listing 21-20 is responding to requests asynchronously through the use of a thread pool, as we intended`). Kita (`We get some warnings about the workers, id, and thread fields that we’re not using in a direct way that reminds us we’re not cleaning up anything`). Saat (`When we use the less elegant ctrl-C method to halt the main thread, all other threads are stopped immediately as well, even if they’re in the middle of serving a request`).

Lantas (`Next, then, we’ll implement the Drop trait to call join on each of the threads in the pool so that they can finish the requests they’re working on before closing`). Kemudian (`Then, we’ll implement a way to tell the threads they should stop accepting new requests and shut down`). Guna (`To see this code in action, we’ll modify our server to accept only two requests before gracefully shutting down its thread pool`).

Satu (`One thing to notice as we go: None of this affects the parts of the code that handle executing the closures, so everything here would be the same if we were using a thread pool for an async runtime`).

### Implementasi Operasi `Drop` Dalam `ThreadPool`

Mari (`Let’s start with implementing Drop on our thread pool`). Sewaktu (`When the pool is dropped, our threads should all join to make sure they finish their work`). Tilik (`Listing 21-22 shows a first attempt at a Drop implementation; this code won’t quite work yet`).

<Listing number="21-22" file-name="src/lib.rs" caption="Mendeklarasikan (`Joining each thread when the thread pool goes out of scope`)">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-22/src/lib.rs:here}}
```

</Listing>

Awalnya (`First, we loop through each of the thread pool workers`). Kami (`We use &mut for this because self is a mutable reference, and we also need to be able to mutate worker`). Buat (`For each worker, we print a message saying that this particular Worker instance is shutting down, and then we call join on that Worker instance’s thread`). Jika (`If the call to join fails, we use unwrap to make Rust panic and go into an ungraceful shutdown`).

Inilah (`Here is the error we get when we compile this code`):

```console
{{#include ../listings/ch21-web-server/listing-21-22/output.txt}}
```

Pesan (`The error tells us we can’t call join because we only have a mutable borrow of each worker and join takes ownership of its argument`). Demi (`To solve this issue, we need to move the thread out of the Worker instance that owns thread so that join can consume the thread`). Salah (`One way to do this is to take the same approach we took in Listing 18-15`). Andaikan (`If Worker held an Option<thread::JoinHandle<()>>, we could call the take method on the Option to move the value out of the Some variant and leave a None variant in its place`). Artinya (`In other words, a Worker that is running would have a Some variant in thread, and when we wanted to clean up a Worker, we’d replace Some with None so that the Worker wouldn’t have a thread to run`).

Walaupun (`However, the only time this would come up would be when dropping the Worker`). Sebagai (`In exchange, we’d have to deal with an Option<thread::JoinHandle<()>> anywhere we accessed worker.thread`). Gaya (`Idiomatic Rust uses Option quite a bit, but when you find yourself wrapping something you know will always be present in an Option as a workaround like this, it’s a good idea to look for alternative approaches to make your code cleaner and less error-prone`).

Pada (`In this case, a better alternative exists: the Vec::drain method`). Fungsi (`It accepts a range parameter to specify which items to remove from the vector and returns an iterator of those items`). Penggunaan (`Passing the .. range syntax will remove every value from the vector`).

Jadi (`So, we need to update the ThreadPool drop implementation like this`):

<Listing file-name="src/lib.rs">

```rust
{{#rustdoc_include ../listings/ch21-web-server/no-listing-04-update-drop-definition/src/lib.rs:here}}
```

</Listing>

Ini (`This resolves the compiler error and does not require any other changes to our code`). Camkan (`Note that, because drop can be called when panicking, the unwrap could also panic and cause a double panic, which immediately crashes the program and ends any cleanup in progress`). Pendekatan (`This is fine for an example program, but it isn’t recommended for production code`).

### Memberi Paramater Signal Buat Menyudahi Layanan `Threads` (Signaling to the Threads to Stop Listening for Jobs)

Bersama (`With all the changes we’ve made, our code compiles without any warnings`). Kendati (`However, the bad news is that this code doesn’t function the way we want it to yet`). Inti (`The key is the logic in the closures run by the threads of the Worker instances: At the moment, we call join, but that won’t shut down the threads, because they loop forever looking for jobs`). Andaikata (`If we try to drop our ThreadPool with our current implementation of drop, the main thread will block forever, waiting for the first thread to finish`).

Guna (`To fix this problem, we’ll need a change in the ThreadPool drop implementation and then a change in the Worker loop`).

Mulanya (`First, we’ll change the ThreadPool drop implementation to explicitly drop the sender before waiting for the threads to finish`). Tilik (`Listing 21-23 shows the changes to ThreadPool to explicitly drop sender`). Beda (`Unlike with the thread, here we do need to use an Option to be able to move sender out of ThreadPool with Option::take`).

<Listing number="21-23" file-name="src/lib.rs" caption="Mendayagunakan (`Explicitly dropping sender before joining the Worker threads`)">

```rust,noplayground,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-23/src/lib.rs:here}}
```

</Listing>

Menjatuhkan (`Dropping sender closes the channel, which indicates no more messages will be sent`). Tatkala (`When that happens, all the calls to recv that the Worker instances do in the infinite loop will return an error`). Di (`In Listing 21-24, we change the Worker loop to gracefully exit the loop in that case, which means the threads will finish when the ThreadPool drop implementation calls join on them`).

<Listing number="21-24" file-name="src/lib.rs" caption="Mengeksploitasi (`Explicitly breaking out of the loop when recv returns an error`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-24/src/lib.rs:here}}
```

</Listing>

Agar (`To see this code in action, let’s modify main to accept only two requests before gracefully shutting down the server, as shown in Listing 21-25`).

<Listing number="21-25" file-name="src/main.rs" caption="Memodifikasi (`Shutting down the server after serving two requests by exiting the loop`)">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/listing-21-25/src/main.rs:here}}
```

</Listing>

Pasti (`You wouldn’t want a real-world web server to shut down after serving only two requests`). Koding (`This code just demonstrates that the graceful shutdown and cleanup is in working order`).

Fungsi (`The take method is defined in the Iterator trait and limits the iteration to the first two items at most`). Tipe (`The ThreadPool will go out of scope at the end of main, and the drop implementation will run`).

Jalankan (`Start the server with cargo run and make three requests`). Rupa (`The third request should error, and in your terminal, you should see output similar to this`):

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-25
cargo run
curl http://127.0.0.1:7878
curl http://127.0.0.1:7878
curl http://127.0.0.1:7878
third request will error because server will have shut down
copy output below
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.41s
     Running `target/debug/hello`
Worker 0 got a job; executing.
Shutting down.
Shutting down worker 0
Worker 3 got a job; executing.
Worker 1 disconnected; shutting down.
Worker 2 disconnected; shutting down.
Worker 3 disconnected; shutting down.
Worker 0 disconnected; shutting down.
Shutting down worker 1
Shutting down worker 2
Shutting down worker 3
```

Mungkin (`You might see a different ordering of Worker IDs and messages printed`). Kami (`We can see how this code works from the messages: Worker instances 0 and 3 got the first two requests`). Sistem (`The server stopped accepting connections after the second connection, and the Drop implementation on ThreadPool starts executing before Worker 3 even starts its job`). Melepas (`Dropping the sender disconnects all the Worker instances and tells them to shut down`). Tiap (`The Worker instances each print a message when they disconnect, and then the thread pool calls join to wait for each Worker thread to finish`).

Perhatikan (`Notice one interesting aspect of this particular execution: The ThreadPool dropped the sender, and before any Worker received an error, we tried to join Worker 0`). Pangkalan (`Worker 0 had not yet gotten an error from recv, so the main thread blocked, waiting for Worker 0 to finish`). Sementara (`In the meantime, Worker 3 received a job and then all threads received an error`). Saat (`When Worker 0 finished, the main thread waited for the rest of the Worker instances to finish`). Pada (`At that point, they had all exited their loops and stopped`).

Selamat (`Congrats! We’ve now completed our project; we have a basic web server that uses a thread pool to respond asynchronously`). Kita (`We’re able to perform a graceful shutdown of the server, which cleans up all the threads in the pool`).

Ini (`Here’s the full code for reference`):

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/no-listing-07-final-code/src/main.rs}}
```

</Listing>

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-07-final-code/src/lib.rs}}
```

</Listing>

Koder (`We could do more here! If you want to continue enhancing this project, here are some ideas`):

- Bubuhkan (`Add more documentation to ThreadPool and its public methods.`)
- Tambah (`Add tests of the library’s functionality.`)
- Rombak (`Change calls to unwrap to more robust error handling.`)
- Guna (`Use ThreadPool to perform some task other than serving web requests.`)
- Temukan (`Find a thread pool crate on crates.io and implement a similar web server using the crate instead. Then, compare its API and robustness to the thread pool we implemented.`)

## Rangkuman (Summary)

Luar biasa (`Well done! You’ve made it to the end of the book!`) Kami (`We want to thank you for joining us on this tour of Rust`). Koder (`You’re now ready to implement your own Rust projects and help with other people’s projects`). Selalu (`Keep in mind that there is a welcoming community of other Rustaceans who would love to help you with any challenges you encounter on your Rust journey`).