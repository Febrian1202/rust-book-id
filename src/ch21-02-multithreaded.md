<!-- Old headings. Do not remove or links may break. -->

<a id="turning-our-single-threaded-server-into-a-multithreaded-server"></a>
<a id="from-single-threaded-to-multithreaded-server"></a>

## Transisi Dari Eksekutor Tunggal Ke Bentuk Paramater `Multithreaded` (From a Single-Threaded to a Multithreaded Server)

Kini (`Right now, the server will process each request in turn, meaning it won’t process a second connection until the first connection is finished processing`). Jika (`If the server received more and more requests, this serial execution would be less and less optimal`). Seandainya (`If the server receives a request that takes a long time to process, subsequent requests will have to wait until the long request is finished, even if the new requests can be processed quickly`). Kami (`We’ll need to fix this, but first we’ll look at the problem in action`).

<!-- Old headings. Do not remove or links may break. -->

<a id="simulating-a-slow-request-in-the-current-server-implementation"></a>

### Meretas Wujud Delay Demi Menguji Tipe (Simulating a Slow Request)

Kita (`We’ll look at how a slowly processing request can affect other requests made to our current server implementation`). Tilik (`Listing 21-10 implements handling a request to /sleep with a simulated slow response that will cause the server to sleep for five seconds before responding`).

<Listing number="21-10" file-name="src/main.rs" caption="Mendayagunakan (`Simulating a slow request by sleeping for five seconds`)">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-10/src/main.rs:here}}
```

</Listing>

Koder (`We switched from if to match now that we have three cases`). Kita (`We need to explicitly match on a slice of request_line to pattern-match against the string literal values; match doesn’t do automatic referencing and dereferencing, like the equality method does`).

Rupa (`The first arm is the same as the if block from Listing 21-9`). Kedua (`The second arm matches a request to /sleep`). Kala (`When that request is received, the server will sleep for five seconds before rendering the successful HTML page`). Tipe (`The third arm is the same as the else block from Listing 21-9`).

Anda (`You can see how primitive our server is: Real libraries would handle the recognition of multiple requests in a much less verbose way!`)

Eksekusi (`Start the server using cargo run`). Lantas (`Then, open two browser windows: one for http://127.0.0.1:7878 and the other for http://127.0.0.1:7878/sleep`). Andai (`If you enter the / URI a few times, as before, you’ll see it respond quickly`). Namun (`But if you enter /sleep and then load /, you’ll see that / waits until sleep has slept for its full five seconds before loading`).

Terdapat (`There are multiple techniques we could use to avoid requests backing up behind a slow request, including using async as we did Chapter 17; the one we’ll implement is a thread pool`).

### Memantapkan Parameter Rupa Output (Improving Throughput with a Thread Pool)

Sistem (`A thread pool is a group of spawned threads that are ready and waiting to handle a task`). Waktu (`When the program receives a new task, it assigns one of the threads in the pool to the task, and that thread will process the task`). Sisa (`The remaining threads in the pool are available to handle any other tasks that come in while the first thread is processing`). Usai (`When the first thread is done processing its task, it’s returned to the pool of idle threads, ready to handle a new task`). Rupa (`A thread pool allows you to process connections concurrently, increasing the throughput of your server`).

Kami (`We’ll limit the number of threads in the pool to a small number to protect us from DoS attacks; if we had our program create a new thread for each request as it came in, someone making 10 million requests to our server could wreak havoc by using up all our server’s resources and grinding the processing of requests to a halt`).

Alih-alih (`Rather than spawning unlimited threads, then, we’ll have a fixed number of threads waiting in the pool`). Panggilan (`Requests that come in are sent to the pool for processing`). Kolam (`The pool will maintain a queue of incoming requests`). Tiap (`Each of the threads in the pool will pop off a request from this queue, handle the request, and then ask the queue for another request`). Bersama (`With this design, we can process up to N requests concurrently, where N is the number of threads`). Jika (`If each thread is responding to a long-running request, subsequent requests can still back up in the queue, but we’ve increased the number of long-running requests we can handle before reaching that point`).

Pendekatan (`This technique is just one of many ways to improve the throughput of a web server`). Opsi (`Other options you might explore are the fork/join model, the single-threaded async I/O model, and the multithreaded async I/O model`). Kalau (`If you’re interested in this topic, you can read more about other solutions and try to implement them; with a low-level language like Rust, all of these options are possible`).

Sebelum (`Before we begin implementing a thread pool, let’s talk about what using the pool should look like`). Tatkala (`When you’re trying to design code, writing the client interface first can help guide your design`). Rancang (`Write the API of the code so that it’s structured in the way you want to call it; then, implement the functionality within that structure rather than implementing the functionality and then designing the public API`).

Selaras (`Similar to how we used test-driven development in the project in Chapter 12, we’ll use compiler-driven development here`). Koder (`We’ll write the code that calls the functions we want, and then we’ll look at errors from the compiler to determine what we should change next to get the code to work`). Namun (`Before we do that, however, we’ll explore the technique we’re not going to use as a starting point`).

<!-- Old headings. Do not remove or links may break. -->

<a id="code-structure-if-we-could-spawn-a-thread-for-each-request"></a>

#### Mencipta Masing Masing `Thread` Demi Setiap Perintah Eksekusi / Request (Spawning a Thread for Each Request)

Mari (`First, let’s explore how our code might look if it did create a new thread for every connection`). Seperti (`As mentioned earlier, this isn’t our final plan due to the problems with potentially spawning an unlimited number of threads, but it is a starting point to get a working multithreaded server first`). Lantas (`Then, we’ll add the thread pool as an improvement, and contrasting the two solutions will be easier`).

Tilik (`Listing 21-11 shows the changes to make to main to spawn a new thread to handle each stream within the for loop`).

<Listing number="21-11" file-name="src/main.rs" caption="Mendeklarasikan (`Spawning a new thread for each stream`)">

```rust,no_run
{{#rustdoc_include ../listings/ch21-web-server/listing-21-11/src/main.rs:here}}
```

</Listing>

Sesuai (`As you learned in Chapter 16, thread::spawn will create a new thread and then run the code in the closure in the new thread`). Bila (`If you run this code and load /sleep in your browser, then / in two more browser tabs, you’ll indeed see that the requests to / don’t have to wait for /sleep to finish`). Meskipun (`However, as we mentioned, this will eventually overwhelm the system because you’d be making new threads without any limit`).

Mungkin (`You may also recall from Chapter 17 that this is exactly the kind of situation where async and await really shine!`) Ingat (`Keep that in mind as we build the thread pool and think about how things would look different or the same with async`).

<!-- Old headings. Do not remove or links may break. -->

<a id="creating-a-similar-interface-for-a-finite-number-of-threads"></a>

#### Melahirkan Pangkalan Penataan Kapasitas `Threads` Guna Membatasi Pertumbuhan Thread (Creating a Finite Number of Threads)

Kami (`We want our thread pool to work in a similar, familiar way so that switching from threads to a thread pool doesn’t require large changes to the code that uses our API`). Tilik (`Listing 21-12 shows the hypothetical interface for a ThreadPool struct we want to use instead of thread::spawn`).

<Listing number="21-12" file-name="src/main.rs" caption="Menspesifikasikan (`Our ideal ThreadPool interface`)">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-12/src/main.rs:here}}
```

</Listing>

Kita (`We use ThreadPool::new to create a new thread pool with a configurable number of threads, in this case four`). Lantas (`Then, in the for loop, pool.execute has a similar interface as thread::spawn in that it takes a closure that the pool should run for each stream`). Kami (`We need to implement pool.execute so that it takes the closure and gives it to a thread in the pool to run`). Kode (`This code won’t yet compile, but we’ll try so that the compiler can guide us in how to fix it`).

<!-- Old headings. Do not remove or links may break. -->

<a id="building-the-threadpool-struct-using-compiler-driven-development"></a>

#### Merekayasa Fitur `ThreadPool` Dibimbing Sama Alat Kompilator (Building ThreadPool Using Compiler-Driven Development)

Atur (`Make the changes in Listing 21-12 to src/main.rs, and then let’s use the compiler errors from cargo check to drive our development`). Inilah (`Here is the first error we get`):

```console
{{#include ../listings/ch21-web-server/listing-21-12/output.txt}}
```

Mantap (`Great! This error tells us we need a ThreadPool type or module, so we’ll build one now`). Implementasi (`Our ThreadPool implementation will be independent of the kind of work our web server is doing`). Jadi (`So, let’s switch the hello crate from a binary crate to a library crate to hold our ThreadPool implementation`). Sesudah (`After we change to a library crate, we could also use the separate thread pool library for any work we want to do using a thread pool, not just for serving web requests`).

Bikin (`Create a src/lib.rs file that contains the following, which is the simplest definition of a ThreadPool struct that we can have for now`):

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/src/lib.rs}}
```

</Listing>

Kemudian (`Then, edit the main.rs file to bring ThreadPool into scope from the library crate by adding the following code to the top of src/main.rs`):

<Listing file-name="src/main.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/src/main.rs:here}}
```

</Listing>

Koding (`This code still won’t work, but let’s check it again to get the next error that we need to address`):

```console
{{#include ../listings/ch21-web-server/no-listing-01-define-threadpool-struct/output.txt}}
```

Lapor (`This error indicates that next we need to create an associated function named new for ThreadPool`). Kita (`We also know that new needs to have one parameter that can accept 4 as an argument and should return a ThreadPool instance`). Ayo (`Let’s implement the simplest new function that will have those characteristics`):

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-02-impl-threadpool-new/src/lib.rs}}
```

</Listing>

Kami (`We chose usize as the type of the size parameter because we know that a negative number of threads doesn’t make any sense`). Koder (`We also know we’ll use this 4 as the number of elements in a collection of threads, which is what the usize type is for, as discussed in the "Integer Types" section in Chapter 3`).

Mari (`Let’s check the code again`):

```console
{{#include ../listings/ch21-web-server/no-listing-02-impl-threadpool-new/output.txt}}
```

Kini (`Now the error occurs because we don’t have an execute method on ThreadPool`). Ingat (`Recall from the "Creating a Finite Number of Threads" section that we decided our thread pool should have an interface similar to thread::spawn`). Tambahan (`In addition, we’ll implement the execute function so that it takes the closure it’s given and gives it to an idle thread in the pool to run`).

Koder (`We’ll define the execute method on ThreadPool to take a closure as a parameter`). Mengingat (`Recall from the "Moving Captured Values Out of Closures" in Chapter 13 that we can take closures as parameters with three different traits: Fn, FnMut, and FnOnce`). Kita (`We need to decide which kind of closure to use here`). Tahu (`We know we’ll end up doing something similar to the standard library thread::spawn implementation, so we can look at what bounds the signature of thread::spawn has on its parameter`). Dokumentasi (`The documentation shows us the following`):

```rust,ignore
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
    where
        F: FnOnce() -> T,
        F: Send + 'static,
        T: Send + 'static,
```

Parameter (`The F type parameter is the one we’re concerned with here; the T type parameter is related to the return value, and we’re not concerned with that`). Kita (`We can see that spawn uses FnOnce as the trait bound on F`). Sangat (`This is probably what we want as well, because we’ll eventually pass the argument we get in execute to spawn`). Kami (`We can be further confident that FnOnce is the trait we want to use because the thread for running a request will only execute that request’s closure one time, which matches the Once in FnOnce`).

Tipe (`The F type parameter also has the trait bound Send and the lifetime bound 'static, which are useful in our situation: We need Send to transfer the closure from one thread to another and 'static because we don’t know how long the thread will take to execute`). Bikin (`Let’s create an execute method on ThreadPool that will take a generic parameter of type F with these bounds`):

<Listing file-name="src/lib.rs">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/no-listing-03-define-execute/src/lib.rs:here}}
```

</Listing>

Masih (`We still use the () after FnOnce because this FnOnce represents a closure that takes no parameters and returns the unit type ()`). Sama (`Just like function definitions, the return type can be omitted from the signature, but even if we have no parameters, we still need the parentheses`).

Kembali (`Again, this is the simplest implementation of the execute method: It does nothing, but we’re only trying to make our code compile`). Ayo (`Let’s check it again`):

```console
{{#include ../listings/ch21-web-server/no-listing-03-define-execute/output.txt}}
```

Berhasil (`It compiles!`) Kendati (`But note that if you try cargo run and make a request in the browser, you’ll see the errors in the browser that we saw at the beginning of the chapter`). Aplikasi (`Our library isn’t actually calling the closure passed to execute yet!`)

> Catatan (`Note: A saying you might hear about languages with strict compilers, such as Haskell and Rust, is “If the code compiles, it works.” But this saying is not universally true`). Pangkalan (`Our project compiles, but it does absolutely nothing!`) Andai (`If we were building a real, complete project, this would be a good time to start writing unit tests to check that the code compiles and has the behavior we want`).

Pikirkan (`Consider: What would be different here if we were going to execute a future instead of a closure?`)

#### Validasi Parameter Kuota Untuk _Threads_ dalam Implementasi _new_ (Validating the Number of Threads in new)

Koder (`We aren’t doing anything with the parameters to new and execute`). Mari (`Let’s implement the bodies of these functions with the behavior we want`). Awalan (`To start, let’s think about new`). Dahulu (`Earlier we chose an unsigned type for the size parameter because a pool with a negative number of threads makes no sense`). Sayangnya (`However, a pool with zero threads also makes no sense, yet zero is a perfectly valid usize`). Kami (`We’ll add code to check that size is greater than zero before we return a ThreadPool instance, and we’ll have the program panic if it receives a zero by using the assert! macro, as shown in Listing 21-13`).

<Listing number="21-13" file-name="src/lib.rs" caption="Mendayagunakan (`Implementing ThreadPool::new to panic if size is zero`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-13/src/lib.rs:here}}
```

</Listing>

Kami (`We’ve also added some documentation for our ThreadPool with doc comments`). Sadar (`Note that we followed good documentation practices by adding a section that calls out the situations in which our function can panic, as discussed in Chapter 14`). Coba (`Try running cargo doc --open and clicking the ThreadPool struct to see what the generated docs for new look like!`)

Bukannya (`Instead of adding the assert! macro as we’ve done here, we could change new into build and return a Result like we did with Config::build in the I/O project in Listing 12-9`). Namun (`But we’ve decided in this case that trying to create a thread pool without any threads should be an unrecoverable error`). Jika (`If you’re feeling ambitious, try to write a function named build with the following signature to compare with the new function`):

```rust,ignore
pub fn build(size: usize) -> Result<ThreadPool, PoolCreationError> {
```

#### Menyiapkan Alokasi Ruang Bagi *Threads*

Sekarang (`Now that we have a way to know we have a valid number of threads to store in the pool, we can create those threads and store them in the ThreadPool struct before returning the struct`). Tapi (`But how do we “store” a thread?`) Mari (`Let’s take another look at the thread::spawn signature`):

```rust,ignore
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
    where
        F: FnOnce() -> T,
        F: Send + 'static,
        T: Send + 'static,
```

Fungsi (`The spawn function returns a JoinHandle<T>, where T is the type that the closure returns`). Coba (`Let’s try using JoinHandle too and see what happens`). Pada (`In our case, the closures we’re passing to the thread pool will handle the connection and not return anything, so T will be the unit type ()`).

Koding (`The code in Listing 21-14 will compile, but it doesn’t create any threads yet`). Koder (`We’ve changed the definition of ThreadPool to hold a vector of thread::JoinHandle<()> instances, initialized the vector with a capacity of size, set up a for loop that will run some code to create the threads, and returned a ThreadPool instance containing them`).

<Listing number="21-14" file-name="src/lib.rs" caption="Meretas (`Creating a vector for ThreadPool to hold the threads`)">

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-14/src/lib.rs:here}}
```

</Listing>

Telah (`We’ve brought std::thread into scope in the library crate because we’re using thread::JoinHandle as the type of the items in the vector in ThreadPool`).

Manakala (`Once a valid size is received, our ThreadPool creates a new vector that can hold size items`). Fungsi (`The with_capacity function performs the same task as Vec::new but with an important difference: It pre-allocates space in the vector`). Berkat (`Because we know we need to store size elements in the vector, doing this allocation up front is slightly more efficient than using Vec::new, which resizes itself as elements are inserted`).

Tatkala (`When you run cargo check again, it should succeed`).

<!-- Old headings. Do not remove or links may break. -->
<a id ="a-worker-struct-responsible-for-sending-code-from-the-threadpool-to-a-thread"></a>

#### Mengoper Rupa Parameter Eksekutor Memakai Perawakan Ke Pangkalan `Thread` (Sending Code from the ThreadPool to a Thread)

Kami (`We left a comment in the for loop in Listing 21-14 regarding the creation of threads`). Sini (`Here, we’ll look at how we actually create threads`). Ekosistem (`The standard library provides thread::spawn as a way to create threads, and thread::spawn expects to get some code the thread should run as soon as the thread is created`). Kendati (`However, in our case, we want to create the threads and have them wait for code that we’ll send later`). Perihal (`The standard library’s implementation of threads doesn’t include any way to do that; we have to implement it manually`).

Koder (`We’ll implement this behavior by introducing a new data structure between the ThreadPool and the threads that will manage this new behavior`). Penamaan (`We’ll call this data structure Worker, which is a common term in pooling implementations`). Komponen (`The Worker picks up code that needs to be run and runs the code in its thread`).

Bayangkan (`Think of people working in the kitchen at a restaurant: The workers wait until orders come in from customers, and then they’re responsible for taking those orders and filling them`).

Bukannya (`Instead of storing a vector of JoinHandle<()> instances in the thread pool, we’ll store instances of the Worker struct`). Tiap (`Each Worker will store a single JoinHandle<()> instance`). Lantas (`Then, we’ll implement a method on Worker that will take a closure of code to run and send it to the already running thread for execution`). Peng-kode (`We’ll also give each Worker an id so that we can distinguish between the different instances of Worker in the pool when logging or debugging`).

Berikut (`Here is the new process that will happen when we create a ThreadPool`). Kami (`We’ll implement the code that sends the closure to the thread after we have Worker set up in this way`):

1. Bentuk (`Define a Worker struct that holds an id and a JoinHandle<()>.`)
2. Rombak (`Change ThreadPool to hold a vector of Worker instances.`)
3. Tipe (`Define a Worker::new function that takes an id number and returns a Worker instance that holds the id and a thread spawned with an empty closure.`)
4. Pada (`In ThreadPool::new, use the for loop counter to generate an id, create a new Worker with that id, and store the Worker in the vector.`)

Bila (`If you’re up for a challenge, try implementing these changes on your own before looking at the code in Listing 21-15`).

Sudah (`Ready? Here is Listing 21-15 with one way to make the preceding modifications`).

<Listing number="21-15" file-name="src/lib.rs" caption="Mengubah (`Modifying ThreadPool to hold Worker instances instead of holding threads directly`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-15/src/lib.rs:here}}
```

</Listing>

Telah (`We’ve changed the name of the field on ThreadPool from threads to workers because it’s now holding Worker instances instead of JoinHandle<()> instances`). Kita (`We use the counter in the for loop as an argument to Worker::new, and we store each new Worker in the vector named workers`).

Lingkungan (`External code (like our server in src/main.rs) doesn’t need to know the implementation details regarding using a Worker struct within ThreadPool, so we make the Worker struct and its new function private`). Fungsi (`The Worker::new function uses the id we give it and stores a JoinHandle<()> instance that is created by spawning a new thread using an empty closure`).

> Catatan (`Note: If the operating system can’t create a thread because there aren’t enough system resources, thread::spawn will panic`). Hal (`That will cause our whole server to panic, even though the creation of some threads might succeed`). Demi (`For simplicity’s sake, this behavior is fine, but in a production thread pool implementation, you’d likely want to use std::thread::Builder and its spawn method that returns Result instead`).

Koding (`This code will compile and will store the number of Worker instances we specified as an argument to ThreadPool::new`). Tapi (`But we’re still not processing the closure that we get in execute`). Mari (`Let’s look at how to do that next`).

#### Melontarkan `Requests` Menuju Para `Threads` (Sending Requests to Threads via Channels)

Kendala (`The next problem we’ll tackle is that the closures given to thread::spawn do absolutely nothing`). Kini (`Currently, we get the closure we want to execute in the execute method`). Padahal (`But we need to give thread::spawn a closure to run when we create each Worker during the creation of the ThreadPool`).

Kami (`We want the Worker structs that we just created to fetch the code to run from a queue held in the ThreadPool and send that code to its thread to run`).

Jalur (`The channels we learned about in Chapter 16—a simple way to communicate between two threads—would be perfect for this use case`). Koder (`We’ll use a channel to function as the queue of jobs, and execute will send a job from the ThreadPool to the Worker instances, which will send the job to its thread`). Inilah (`Here is the plan`):

1. Komponen (`The ThreadPool will create a channel and hold on to the sender.`)
2. Tiap (`Each Worker will hold on to the receiver.`)
3. Kami (`We’ll create a new Job struct that will hold the closures we want to send down the channel.`)
4. Fungsi (`The execute method will send the job it wants to execute through the sender.`)
5. Di (`In its thread, the Worker will loop over its receiver and execute the closures of any jobs it receives.`)

Ayo (`Let’s start by creating a channel in ThreadPool::new and holding the sender in the ThreadPool instance, as shown in Listing 21-16`). Tipe (`The Job struct doesn’t hold anything for now but will be the type of item we’re sending down the channel`).

<Listing number="21-16" file-name="src/lib.rs" caption="Mendayagunakan (`Modifying ThreadPool to store the sender of a channel that transmits Job instances`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-16/src/lib.rs:here}}
```

</Listing>

Di (`In ThreadPool::new, we create our new channel and have the pool hold the sender`). Sukses (`This will successfully compile`).

Coba (`Let’s try passing a receiver of the channel into each Worker as the thread pool creates the channel`). Tahu (`We know we want to use the receiver in the thread that the Worker instances spawn, so we’ll reference the receiver parameter in the closure`). Koding (`The code in Listing 21-17 won’t quite compile yet`).

<Listing number="21-17" file-name="src/lib.rs" caption="Mengoper (`Passing the receiver to each Worker`)">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch21-web-server/listing-21-17/src/lib.rs:here}}
```

</Listing>

Telah (`We’ve made some small and straightforward changes: We pass the receiver into Worker::new, and then we use it inside the closure`).

Tatkala (`When we try to check this code, we get this error`):

```console
{{#include ../listings/ch21-web-server/listing-21-17/output.txt}}
```

Skrip (`The code is trying to pass receiver to multiple Worker instances`). Hal (`This won’t work, as you’ll recall from Chapter 16: The channel implementation that Rust provides is multiple producer, single consumer`). Berkat (`This means we can’t just clone the consuming end of the channel to fix this code`). Peng-kode (`We also don’t want to send a message multiple times to multiple consumers; we want one list of messages with multiple Worker instances such that each message gets processed once`).

Tambahannya (`Additionally, taking a job off the channel queue involves mutating the receiver, so the threads need a safe way to share and modify receiver; otherwise, we might get race conditions (as covered in Chapter 16)`).

Mengenang (`Recall the thread-safe smart pointers discussed in Chapter 16: To share ownership across multiple threads and allow the threads to mutate the value, we need to use Arc<Mutex<T>>`). Tipe (`The Arc type will let multiple Worker instances own the receiver, and Mutex will ensure that only one Worker gets a job from the receiver at a time`). Tilik (`Listing 21-18 shows the changes we need to make`).

<Listing number="21-18" file-name="src/lib.rs" caption="Mensinergikan (`Sharing the receiver among the Worker instances using Arc and Mutex`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-18/src/lib.rs:here}}
```

</Listing>

Pada (`In ThreadPool::new, we put the receiver in an Arc and a Mutex`). Bagi (`For each new Worker, we clone the Arc to bump the reference count so that the Worker instances can share ownership of the receiver`).

Dengan (`With these changes, the code compiles! We’re getting there!`)

#### Penulisan Paramater Koding Untuk Method Pengeksekusi Pekerjaan / (Implementing the execute Method)

Mari (`Let’s finally implement the execute method on ThreadPool`). Kami (`We’ll also change Job from a struct to a type alias for a trait object that holds the type of closure that execute receives`). Sesuai (`As discussed in the "Type Synonyms and Type Aliases" section in Chapter 20, type aliases allow us to make long types shorter for ease of use`). Simak (`Look at Listing 21-19`).

<Listing number="21-19" file-name="src/lib.rs" caption="Mendeklarasikan (`Creating a Job type alias for a Box that holds each closure and then sending the job down the channel`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-19/src/lib.rs:here}}
```

</Listing>

Usai (`After creating a new Job instance using the closure we get in execute, we send that job down the sending end of the channel`). Kita (`We’re calling unwrap on send for the case that sending fails`). Skenario (`This might happen if, for example, we stop all our threads from executing, meaning the receiving end has stopped receiving new messages`). Kini (`At the moment, we can’t stop our threads from executing: Our threads continue executing as long as the pool exists`). Sebab (`The reason we use unwrap is that we know the failure case won’t happen, but the compiler doesn’t know that`).

Tapi (`But we’re not quite done yet!`) Dalam (`In the Worker, our closure being passed to thread::spawn still only references the receiving end of the channel`). Gantinya (`Instead, we need the closure to loop forever, asking the receiving end of the channel for a job and running the job when it gets one`). Ayo (`Let’s make the change shown in Listing 21-20 to Worker::new`).

<Listing number="21-20" file-name="src/lib.rs" caption="Mendeteksi (`Receiving and executing the jobs in the Worker instance’s thread`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch21-web-server/listing-21-20/src/lib.rs:here}}
```

</Listing>

Sini (`Here, we first call lock on the receiver to acquire the mutex, and then we call unwrap to panic on any errors`). Meretas (`Acquiring a lock might fail if the mutex is in a poisoned state, which can happen if some other thread panicked while holding the lock rather than releasing the lock`). Pada (`In this situation, calling unwrap to have this thread panic is the correct action to take`). Silahkan (`Feel free to change this unwrap to an expect with an error message that is meaningful to you`).

Andai (`If we get the lock on the mutex, we call recv to receive a Job from the channel`). Paramater (`A final unwrap moves past any errors here as well, which might occur if the thread holding the sender has shut down, similar to how the send method returns Err if the receiver shuts down`).

Pemanggilan (`The call to recv blocks, so if there is no job yet, the current thread will wait until a job becomes available`). Tipe (`The Mutex<T> ensures that only one Worker thread at a time is trying to request a job`).

Alat (`Our thread pool is now in a working state!`) Berikan (`Give it a cargo run and make some requests`):

<!-- manual-regeneration
cd listings/ch21-web-server/listing-21-20
cargo run
make some requests to 127.0.0.1:7878
Can't automate because the output depends on making requests
-->

```console
$ cargo run
   Compiling hello v0.1.0 (file:///projects/hello)
warning: field `workers` is never read
 --> src/lib.rs:7:5
  |
6 | pub struct ThreadPool {
  |            ---------- field in this struct
7 |     workers: Vec<Worker>,
  |     ^^^^^^^
  |
  = note: `#[warn(dead_code)]` on by default

warning: fields `id` and `thread` are never read
  --> src/lib.rs:48:5
   |
47 | struct Worker {
   |        ------ fields in this struct
48 |     id: usize,
   |     ^^
49 |     thread: thread::JoinHandle<()>,
   |     ^^^^^^

warning: `hello` (lib) generated 2 warnings
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 4.91s
     Running `target/debug/hello`
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
Worker 1 got a job; executing.
Worker 3 got a job; executing.
Worker 0 got a job; executing.
Worker 2 got a job; executing.
```

Mantap (`Success! We now have a thread pool that executes connections asynchronously`). Tak (`There are never more than four threads created, so our system won’t get overloaded if the server receives a lot of requests`). Jika (`If we make a request to /sleep, the server will be able to serve other requests by having another thread run them`).

> Peringatan (`Note: If you open /sleep in multiple browser windows simultaneously, they might load one at a time in five-second intervals`). Beberapa (`Some web browsers execute multiple instances of the same request sequentially for caching reasons`). Hal (`This limitation is not caused by our web server`).

Sangat (`This is a good time to pause and consider how the code in Listings 21-18, 21-19, and 21-20 would be different if we were using futures instead of a closure for the work to be done`). Ragam (`What types would change?`) Seperti (`How would the method signatures be different, if at all?`) Manakah (`What parts of the code would stay the same?`)

Sesudah (`After learning about the while let loop in Chapter 17 and Chapter 19, you might be wondering why we didn’t write the Worker thread code as shown in Listing 21-21`).

<Listing number="21-21" file-name="src/lib.rs" caption="Mendayagunakan (`An alternative implementation of Worker::new using while let`)">

```rust,ignore,not_desired_behavior
{{#rustdoc_include ../listings/ch21-web-server/listing-21-21/src/lib.rs:here}}
```

</Listing>

Kode (`This code compiles and runs but doesn’t result in the desired threading behavior: A slow request will still cause other requests to wait to be processed`). Pemicu (`The reason is somewhat subtle: The Mutex struct has no public unlock method because the ownership of the lock is based on the lifetime of the MutexGuard<T> within the LockResult<MutexGuard<T>> that the lock method returns`). Waktu (`At compile time, the borrow checker can then enforce the rule that a resource guarded by a Mutex cannot be accessed unless we hold the lock`). Meski (`However, this implementation can also result in the lock being held longer than intended if we aren’t mindful of the lifetime of the MutexGuard<T>`).

Skrip (`The code in Listing 21-20 that uses let job = receiver.lock().unwrap().recv().unwrap(); works because with let, any temporary values used in the expression on the right-hand side of the equal sign are immediately dropped when the let statement ends`). Biarpun (`However, while let (and if let and match) does not drop temporary values until the end of the associated block`). Pada (`In Listing 21-21, the lock remains held for the duration of the call to job(), meaning other Worker instances cannot receive jobs`).