<!-- Old headings. Do not remove or links may break. -->

<a id="digging-into-the-traits-for-async"></a>

## Mengeksplorasi Seluk-beluk `Traits` pada Pemrograman Async (A Closer Look at the Traits for Async)

Tatkala (`Throughout the chapter, we’ve used the Future, Stream, and StreamExt traits in various ways`). Kendati (`So far, though, we’ve avoided getting too far into the details of how they work or how they fit together, which is fine most of the time for your day-to-day Rust work`). Meski (`Sometimes, though, you’ll encounter situations where you’ll need to understand a few more of these traits’ details, along with the Pin type and the Unpin trait`). Seksi (`In this section, we’ll dig in just enough to help in those scenarios, still leaving the really deep dive for other documentation`).

<!-- Old headings. Do not remove or links may break. -->

<a id="future"></a>

### Menelisik Trait `Future`

Mari (`Let’s start by taking a closer look at how the Future trait works`). Tilik (`Here’s how Rust defines it`):

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

Rancangan (`That trait definition includes a bunch of new types and also some syntax we haven’t seen before, so let’s walk through the definition piece by piece`).

Langkah (`First, Future’s associated type Output says what the future resolves to`). Mirip (`This is analogous to the Item associated type for the Iterator trait`). Kedua (`Second, Future has the poll method, which takes a special Pin reference for its self parameter and a mutable reference to a Context type, and returns a Poll<Self::Output>`). Kami (`We’ll talk more about Pin and Context in a moment`). Kini (`For now, let’s focus on what the method returns, the Poll type`):

```rust
pub enum Poll<T> {
    Ready(T),
    Pending,
}
```

Koder (`This Poll type is similar to an Option`). Ia (`It has one variant that has a value, Ready(T), and one that does not, Pending`). Meski (`Poll means something quite different from Option, though!`) Varian (`The Pending variant indicates that the future still has work to do, so the caller will need to check again later`). Satunya (`The Ready variant indicates that the Future has finished its work and the T value is available`).

> Peringatan (`Note: It’s rare to need to call poll directly, but if you do need to, keep in mind that with most futures, the caller should not call poll again after the future has returned Ready`). Seringkali (`Many futures will panic if polled again after becoming ready`). Dokumentasi (`Futures that are safe to poll again will say so explicitly in their documentation`). Eksekusi (`This is similar to how Iterator::next behaves`).

Tatkala (`When you see code that uses await, Rust compiles it under the hood to code that calls poll`). Jika (`If you look back at Listing 17-4, where we printed out the page title for a single URL once it resolved, Rust compiles it into something kind of (although not exactly) like this`):

```rust,ignore
match page_title(url).poll() {
    Ready(page_title) => match page_title {
        Some(title) => println!("The title for {url} was {title}"),
        None => println!("{url} had no title"),
    }
    Pending => {
        // But what goes here?
    }
}
```

Lantas (`What should we do when the future is still Pending?`) Kami (`We need some way to try again, and again, and again, until the future is finally ready`). Artinya (`In other words, we need a loop`):

```rust,ignore
let mut page_title_fut = page_title(url);
loop {
    match page_title_fut.poll() {
        Ready(value) => match page_title {
            Some(title) => println!("The title for {url} was {title}"),
            None => println!("{url} had no title"),
        }
        Pending => {
            // continue
        }
    }
}
```

Andaikan (`If Rust compiled it to exactly that code, though, every await would be blocking—exactly the opposite of what we were going for!`) Alih-alih (`Instead, Rust ensures that the loop can hand off control to something that can pause work on this future to work on other futures and then check this one again later`). Sebagaimana (`As we’ve seen, that something is an async runtime, and this scheduling and coordination work is one of its main jobs`).

Dalam (`In the "Sending Data Between Two Tasks Using Message Passing" section, we described waiting on rx.recv`). Eksekutor (`The recv call returns a future, and awaiting the future polls it`). Kami (`We noted that a runtime will pause the future until it’s ready with either Some(message) or None when the channel closes`). Dengan (`With our deeper understanding of the Future trait, and specifically Future::poll, we can see how that works`). Alat (`The runtime knows the future isn’t ready when it returns Poll::Pending`). Sebaliknya (`Conversely, the runtime knows the future is ready and advances it when poll returns Poll::Ready(Some(message)) or Poll::Ready(None)`).

Detail (`The exact details of how a runtime does that are beyond the scope of this book, but the key is to see the basic mechanics of futures: a runtime polls each future it is responsible for, putting the future back to sleep when it is not yet ready`).

<!-- Old headings. Do not remove or links may break. -->

<a id="pinning-and-the-pin-and-unpin-traits"></a>
<a id="the-pin-and-unpin-traits"></a>

### Meretas Kestabilan Tipe `Pin` Bersama Trait `Unpin`

Balik (`Back in Listing 17-13, we used the trpl::join! macro to await three futures`). Walau (`However, it’s common to have a collection such as a vector containing some number of futures that won’t be known until runtime`). Ayo (`Let’s change Listing 17-13 to the code in Listing 17-23 that puts the three futures into a vector and calls the trpl::join_all function instead, which won’t compile yet`).

<Listing number="17-23" caption="Mengeksekusi (`Awaiting futures in a collection`)"  file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch17-async-await/listing-17-23/src/main.rs:here}}
```

</Listing>

Koder (`We put each future within a Box to make them into trait objects, just as we did in the “Returning Errors from run” section in Chapter 12`). Penjelasan (`(We’ll cover trait objects in detail in Chapter 18.)`) Penggunaan (`Using trait objects lets us treat each of the anonymous futures produced by these types as the same type, because all of them implement the Future trait`).

Barangkali (`This might be surprising`). Lagi pula (`After all, none of the async blocks returns anything, so each one produces a Future<Output = ()>`). Ingat (`Remember that Future is a trait, though, and that the compiler creates a unique enum for each async block, even when they have identical output types`). Selayaknya (`Just as you can’t put two different handwritten structs in a Vec, you can’t mix compiler-generated enums`).

Lantas (`Then we pass the collection of futures to the trpl::join_all function and await the result`). Meski (`However, this doesn’t compile; here’s the relevant part of the error messages`).

<!-- manual-regeneration
cd listings/ch17-async-await/listing-17-23
cargo build
copy *only* the final `error` block from the errors
-->

```text
error[E0277]: `dyn Future<Output = ()>` cannot be unpinned
  --> src/main.rs:48:33
   |
48 |         trpl::join_all(futures).await;
   |                                 ^^^^^ the trait `Unpin` is not implemented for `dyn Future<Output = ()>`
   |
   = note: consider using the `pin!` macro
           consider using `Box::pin` if you need to access the pinned value outside of the current scope
   = note: required for `Box<dyn Future<Output = ()>>` to implement `Future`
note: required by a bound in `futures_util::future::join_all::JoinAll`
  --> file:///home/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/futures-util-0.3.30/src/future/join_all.rs:29:8
   |
27 | pub struct JoinAll<F>
   |            ------- required by a bound in this struct
28 | where
29 |     F: Future,
   |        ^^^^^^ required by this bound in `JoinAll`
```

Info (`The note in this error message tells us that we should use the pin! macro to pin the values, which means putting them inside the Pin type that guarantees the values won’t be moved in memory`). Laporan (`The error message says pinning is required because dyn Future<Output = ()> needs to implement the Unpin trait and it currently does not`).

Eksekutor (`The trpl::join_all function returns a struct called JoinAll`). Bentuk (`That struct is generic over a type F, which is constrained to implement the Future trait`). Menanti (`Directly awaiting a future with await pins the future implicitly`). Itulah (`That’s why we don’t need to use pin! everywhere we want to await futures`).

Namun (`However, we’re not directly awaiting a future here`). Alih-alih (`Instead, we construct a new future, JoinAll, by passing a collection of futures to the join_all function`). Deklarasi (`The signature for join_all requires that the types of the items in the collection all implement the Future trait, and Box<T> implements Future only if the T it wraps is a future that implements the Unpin trait`).

Luar (`That’s a lot to absorb!`) Demi (`To really understand it, let’s dive a little further into how the Future trait actually works, in particular around pinning`). Tilik (`Look again at the definition of the Future trait`):

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

pub trait Future {
    type Output;

    // Required method
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}
```

Parameter (`The cx parameter and its Context type are the key to how a runtime actually knows when to check any given future while still being lazy`). Lagi (`Again, the details of how that works are beyond the scope of this chapter, and you generally only need to think about this when writing a custom Future implementation`). Kita (`We’ll focus instead on the type for self, as this is the first time we’ve seen a method where self has a type annotation`). Tipe (`A type annotation for self works like type annotations for other function parameters but with two key differences`):

- Ini (`It tells Rust what type self must be for the method to be called`).
- Tak (`It can’t be just any type`). Dibatasi (`It’s restricted to the type on which the method is implemented, a reference or smart pointer to that type, or a Pin wrapping a reference to that type`).

Kelak (`We’ll see more on this syntax in Chapter 18`). Kini (`For now, it’s enough to know that if we want to poll a future to check whether it is Pending or Ready(Output), we need a Pin-wrapped mutable reference to the type`).

Pelindung (`Pin is a wrapper for pointer-like types such as &, &mut, Box, and Rc`). Teknisnya (`(Technically, Pin works with types that implement the Deref or DerefMut traits, but this is effectively equivalent to working only with references and smart pointers.)`) Dia (`Pin is not a pointer itself and doesn’t have any behavior of its own like Rc and Arc do with reference counting; it’s purely a tool the compiler can use to enforce constraints on pointer usage`).

Mengingat (`Recalling that await is implemented in terms of calls to poll starts to explain the error message we saw earlier, but that was in terms of Unpin, not Pin`). Terus (`So how exactly does Pin relate to Unpin, and why does Future need self to be in a Pin type to call poll?`)

Awasi (`Remember from earlier in this chapter that a series of await points in a future get compiled into a state machine, and the compiler makes sure that state machine follows all of Rust’s normal rules around safety, including borrowing and ownership`). Guna (`To make that work, Rust looks at what data is needed between one await point and either the next await point or the end of the async block`). Lantas (`It then creates a corresponding variant in the compiled state machine`). Tiap (`Each variant gets the access it needs to the data that will be used in that section of the source code, whether by taking ownership of that data or by getting a mutable or immutable reference to it`).

Selama (`So far, so good: if we get anything wrong about the ownership or references in a given async block, the borrow checker will tell us`). Tatkala (`When we want to move around the future that corresponds to that block—like moving it into a Vec to pass to join_all—things get trickier`).

Manakala (`When we move a future—whether by pushing it into a data structure to use as an iterator with join_all or by returning it from a function—that actually means moving the state machine Rust creates for us`). Beda (`And unlike most other types in Rust, the futures Rust creates for async blocks can end up with references to themselves in the fields of any given variant, as shown in the simplified illustration in Figure 17-4`).

<figure>

<img alt="A single-column, three-row table representing a future, fut1, which has data values 0 and 1 in the first two rows and an arrow pointing from the third row back to the second row, representing an internal reference within the future." src="img/trpl17-04.svg" class="center" />

<figcaption>Gambar 17-4: Sebuah (`A self-referential data type`)</figcaption>

</figure>

Standarnya (`By default, though, any object that has a reference to itself is unsafe to move, because references always point to the actual memory address of whatever they refer to (see Figure 17-5)`). Jika (`If you move the data structure itself, those internal references will be left pointing to the old location`). Meski (`However, that memory location is now invalid`). Kesatu (`For one thing, its value will not be updated when you make changes to the data structure`). Kedua (`For another—more important—thing, the computer is now free to reuse that memory for other purposes!`) Koder (`You could end up reading completely unrelated data later`).

<figure>

<img alt="Two tables, depicting two futures, fut1 and fut2, each of which has one column and three rows, representing the result of having moved a future out of fut1 into fut2. The first, fut1, is grayed out, with a question mark in each index, representing unknown memory. The second, fut2, has 0 and 1 in the first and second rows and an arrow pointing from its third row back to the second row of fut1, representing a pointer that is referencing the old location in memory of the future before it was moved." src="img/trpl17-05.svg" class="center" />

<figcaption>Gambar 17-5: Bahaya (`The unsafe result of moving a self-referential data type`)</figcaption>

</figure>

Secara teori (`Theoretically, the Rust compiler could try to update every reference to an object whenever it gets moved, but that could add a lot of performance overhead, especially if a whole web of references needs updating`). Andai (`If we could instead make sure the data structure in question doesn’t move in memory, we wouldn’t have to update any references`). Inilah (`This is exactly what Rust’s borrow checker is for: in safe code, it prevents you from moving any item with an active reference to it`).

Pin (`Pin builds on that to give us the exact guarantee we need`). Saat (`When we pin a value by wrapping a pointer to that value in Pin, it can no longer move`). Maka (`Thus, if you have Pin<Box<SomeType>>, you actually pin the SomeType value, not the Box pointer`). Tilik (`Figure 17-6 illustrates this process`).

<figure>

<img alt="Three boxes laid out side by side. The first is labeled “Pin”, the second “b1”, and the third “pinned”. Within “pinned” is a table labeled “fut”, with a single column; it represents a future with cells for each part of the data structure. Its first cell has the value “0”, its second cell has an arrow coming out of it and pointing to the fourth and final cell, which has the value “1” in it, and the third cell has dashed lines and an ellipsis to indicate there may be other parts to the data structure. All together, the “fut” table represents a future which is self-referential. An arrow leaves the box labeled “Pin”, goes through the box labeled “b1” and terminates inside the “pinned” box at the “fut” table." src="img/trpl17-06.svg" class="center" />

<figcaption>Gambar 17-6: Mengunci (`Pinning a Box that points to a self-referential future type`)</figcaption>

</figure>

Kenyataannya (`In fact, the Box pointer can still move around freely`). Ingat (`Remember: we care about making sure the data ultimately being referenced stays in place`). Andai (`If a pointer moves around, but the data it points to is in the same place, as in Figure 17-7, there’s no potential problem`). Rupa (`(As an independent exercise, look at the docs for the types as well as the std::pin module and try to work out how you’d do this with a Pin wrapping a Box.)`) Poin (`The key is that the self-referential type itself cannot move, because it is still pinned`).

<figure>

<img alt="Four boxes laid out in three rough columns, identical to the previous diagram with a change to the second column. Now there are two boxes in the second column, labeled “b1” and “b2”, “b1” is grayed out, and the arrow from “Pin” goes through “b2” instead of “b1”, indicating that the pointer has moved from “b1” to “b2”, but the data in “pinned” has not moved." src="img/trpl17-07.svg" class="center" />

<figcaption>Gambar 17-7: Mentransfer (`Moving a Box which points to a self-referential future type`)</figcaption>

</figure>

Walau (`However, most types are perfectly safe to move around, even if they happen to be behind a Pin pointer`). Kami (`We only need to think about pinning when items have internal references`). Komponen (`Primitive values such as numbers and Booleans are safe because they obviously don’t have any internal references`).
Jajaran (`Neither do most types you normally work with in Rust`). Pengguna (`You can move around a Vec, for example, without worrying`). Berbekal (`Given what we have seen so far, if you have a Pin<Vec<String>>, you’d have to do everything via the safe but restrictive APIs provided by Pin, even though a Vec<String> is always safe to move if there are no other references to it`). Koder (`We need a way to tell the compiler that it’s fine to move items around in cases like this—and that’s where Unpin comes into play`).

Unpin (`Unpin is a marker trait, similar to the Send and Sync traits we saw in Chapter 16, and thus has no functionality of its own`). Ciri (`Marker traits exist only to tell the compiler it’s safe to use the type implementing a given trait in a particular context`). Dia (`Unpin informs the compiler that a given type does not need to uphold any guarantees about whether the value in question can be safely moved`).

<!--
  The inline `<code>` in the next block is to allow the inline `<em>` inside it,
  matching what NoStarch does style-wise, and emphasizing within the text here
  that it is something distinct from a normal type.
-->

Sama (`Just as with Send and Sync, the compiler implements Unpin automatically for all types where it can prove it is safe`). Suatu (`A special case, again similar to Send and Sync, is where Unpin is not implemented for a type`). Notasi (`The notation for this is impl !Unpin for SomeType, where SomeType is the name of a type that does need to uphold those guarantees to be safe whenever a pointer to that type is used in a Pin`).

Bahasanya (`In other words, there are two things to keep in mind about the relationship between Pin and Unpin`). Mulanya (`First, Unpin is the “normal” case, and !Unpin is the special case`). Lantas (`Second, whether a type implements Unpin or !Unpin only matters when you’re using a pinned pointer to that type like Pin<&mut SomeType>`).

Guna (`To make that concrete, think about a String: it has a length and the Unicode characters that make it up`). Koder (`We can wrap a String in Pin, as seen in Figure 17-8`). Meski (`However, String automatically implements Unpin, as do most other types in Rust`).

<figure>

<img alt="A box labeled “Pin” on the left with an arrow going from it to a box labeled “String” on the right. The “String” box contains the data 5usize, representing the length of the string, and the letters “h”, “e”, “l”, “l”, and “o” representing the characters of the string “hello” stored in this String instance. A dotted rectangle surrounds the “String” box and its label, but not the “Pin” box." src="img/trpl17-08.svg" class="center" />

<figcaption>Gambar 17-8: Memposisikan (`Pinning a String; the dotted line indicates that the String implements the Unpin trait and thus is not pinned`)</figcaption>

</figure>

Hasilnya (`As a result, we can do things that would be illegal if String implemented !Unpin instead, such as replacing one string with another at the exact same location in memory as in Figure 17-9`). Operasi (`This doesn’t violate the Pin contract, because String has no internal references that make it unsafe to move around`). Maka (`That is precisely why it implements Unpin rather than !Unpin`).

<figure>

<img alt="The same “hello” string data from the previous example, now labeled “s1” and grayed out. The “Pin” box from the previous example now points to a different String instance, one that is labeled “s2”, is valid, has a length of 7usize, and contains the characters of the string “goodbye”. s2 is surrounded by a dotted rectangle because it, too, implements the Unpin trait." src="img/trpl17-09.svg" class="center" />

<figcaption>Gambar 17-9: Menimpa (`Replacing the String with an entirely different String in memory`)</figcaption>

</figure>

Sekarang (`Now we know enough to understand the errors reported for that join_all call from back in Listing 17-23`). Awal (`We originally tried to move the futures produced by async blocks into a Vec<Box<dyn Future<Output = ()>>>, but as we’ve seen, those futures may have internal references, so they don’t automatically implement Unpin`). Tatkala (`Once we pin them, we can pass the resulting Pin type into the Vec, confident that the underlying data in the futures will not be moved`). Tilik (`Listing 17-24 shows how to fix the code by calling the pin! macro where each of the three futures are defined and adjusting the trait object type`).

<Listing number="17-24" caption="Melabuhkan (`Pinning the futures to enable moving them into the vector`)">

```rust
{{#rustdoc_include ../listings/ch17-async-await/listing-17-24/src/main.rs:here}}
```

</Listing>

Tipe (`This example now compiles and runs, and we could add or remove futures from the vector at runtime and join them all`).

Duo (`Pin and Unpin are mostly important for building lower-level libraries, or when you’re building a runtime itself, rather than for day-to-day Rust code`). Waktu (`When you see these traits in error messages, though, now you’ll have a better idea of how to fix your code!`)

> Info (`Note: This combination of Pin and Unpin makes it possible to safely implement a whole class of complex types in Rust that would otherwise prove challenging because they’re self-referential`). Barisan (`Types that require Pin show up most commonly in async Rust today, but every once in a while, you might see them in other contexts, too`).
>
> Rincian (`The specifics of how Pin and Unpin work, and the rules they’re required to uphold, are covered extensively in the API documentation for std::pin, so if you’re interested in learning more, that’s a great place to start`).
>
> Bila (`If you want to understand how things work under the hood in even more detail, see Chapters 2 and 4 of Asynchronous Programming in Rust`).

### Seluk-beluk `Stream` Trait

Kini (`Now that you have a deeper grasp on the Future, Pin, and Unpin traits, we can turn our attention to the Stream trait`). Tilik (`As you learned earlier in the chapter, streams are similar to asynchronous iterators`). Meski (`Unlike Iterator and Future, however, Stream has no definition in the standard library as of this writing, but there is a very common definition from the futures crate used throughout the ecosystem`).

Mari (`Let’s review the definitions of the Iterator and Future traits before looking at how a Stream trait might merge them together`). Sedari (`From Iterator, we have the idea of a sequence: its next method provides an Option<Self::Item>`). Pada (`From Future, we have the idea of readiness over time: its poll method provides a Poll<Self::Output>`). Demi (`To represent a sequence of items that become ready over time, we define a Stream trait that puts those features together`):

```rust
use std::pin::Pin;
use std::task::{Context, Poll};

trait Stream {
    type Item;

    fn poll_next(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>
    ) -> Poll<Option<Self::Item>>;
}
```

Bentuk (`The Stream trait defines an associated type called Item for the type of the items produced by the stream`). Selaras (`This is similar to Iterator, where there may be zero to many items, and unlike Future, where there is always a single Output, even if it’s the unit type ()`).

Trait (`Stream also defines a method to get those items`). Koder (`We call it poll_next, to make it clear that it polls in the same way Future::poll does and produces a sequence of items in the same way Iterator::next does`). Tipe (`Its return type combines Poll with Option`). Luar (`The outer type is Poll, because it has to be checked for readiness, just as a future does`). Dalam (`The inner type is Option, because it needs to signal whether there are more messages, just as an iterator does`).

Suatu (`Something very similar to this definition will likely end up as part of Rust’s standard library`). Di (`In the meantime, it’s part of the toolkit of most runtimes, so you can rely on it, and everything we cover next should generally apply!`)

Pada (`In the examples we saw in the "Streams: Futures in Sequence" section, though, we didn’t use poll_next or Stream, but instead used next and StreamExt`). Peng-kode (`We could work directly in terms of the poll_next API by hand-writing our own Stream state machines, of course, just as we could work with futures directly via their poll method`). Pemakaian (`Using await is much nicer, though, and the StreamExt trait supplies the next method so we can do just that`):

```rust
{{#rustdoc_include ../listings/ch17-async-await/no-listing-stream-ext/src/lib.rs:here}}
```

<!--
TODO: update this if/when tokio/etc. update their MSRV and switch to using async functions
in traits, since the lack thereof is the reason they do not yet have this.
-->

> Catatan (`Note: The actual definition we used earlier in the chapter looks slightly different than this, because it supports versions of Rust that did not yet support using async functions in traits`). Konsekuensi (`As a result, it looks like this`):
>
> ```rust,ignore
> fn next(&mut self) -> Next<'_, Self> where Self: Unpin;
> ```
>
> Barisan (`That Next type is a struct that implements Future and allows us to name the lifetime of the reference to self with Next<'_, Self>, so that await can work with this method`).

Alat (`The StreamExt trait is also the home of all the interesting methods available to use with streams`). Implementasi (`StreamExt is automatically implemented for every type that implements Stream, but these traits are defined separately to enable the community to iterate on convenience APIs without affecting the foundational trait`).

Dalam (`In the version of StreamExt used in the trpl crate, the trait not only defines the next method but also supplies a default implementation of next that correctly handles the details of calling Stream::poll_next`). Hal (`This means that even when you need to write your own streaming data type, you only have to implement Stream, and then anyone who uses your data type can use StreamExt and its methods with it automatically`).

Semua (`That’s all we’re going to cover for the lower-level details on these traits`). Menutup (`To wrap up, let’s consider how futures (including streams), tasks, and threads all fit together!`)

[message-passing]: ch17-02-concurrency-with-async.md#sending-data-between-two-tasks-using-message-passing
[ch-18]: ch18-00-oop.html
[async-book]: https://rust-lang.github.io/async-book/
[under-the-hood]: https://rust-lang.github.io/async-book/02_execution/01_chapter.html
[pinning]: https://rust-lang.github.io/async-book/04_pinning/01_chapter.html
[first-async]: ch17-01-futures-and-syntax.html#our-first-async-program
[any-number-futures]: ch17-03-more-futures.html#working-with-any-number-of-futures
[streams]: ch17-04-streams.html

{{#quiz quizzes/async-05-traits-for-async.toml}}

