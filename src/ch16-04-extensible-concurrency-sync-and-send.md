<!-- Old headings. Do not remove or links may break. -->

<a id="extensible-concurrency-with-the-sync-and-send-traits"></a>
<a id="extensible-concurrency-with-the-send-and-sync-traits"></a>

## Mengekstensibilitas (Extensible) Konkurensi Memakai *Trait* Pada `Sync` dan `Send`

Hal yang cukup mengejutkan (Interestingly, almost every concurrency feature we’ve talked about so far in this chapter has been part of the standard library, not the language). Rupa dari (_Your options for handling concurrency are not limited to the language or the standard library; you can write your own concurrency features or use those written by others_).

Akan tetapi (_However, among the key concurrency concepts that are embedded in the language rather than the standard library are the `std::marker` traits `Send` and `Sync`_).

<!-- Old headings. Do not remove or links may break. -->

<a id="allowing-transference-of-ownership-between-threads-with-send"></a>

### Men-transfer Penguasaan Kepemilikan Lintas Threads (Transferring Ownership Between Threads)

Wujud dari (_The `Send` marker trait indicates that ownership of values of the type implementing `Send` can be transferred between threads_). Tipe dari (_Almost every Rust type implements `Send`, but there are some exceptions, including `Rc<T>`: This cannot implement `Send` because if you cloned an `Rc<T>` value and tried to transfer ownership of the clone to another thread, both threads might update the reference count at the same time_). Karena itulah (_For this reason, `Rc<T>` is implemented for use in single-threaded situations where you don’t want to pay the thread-safe performance penalty_).

Akibatnya (_Therefore, Rust’s type system and trait bounds ensure that you can never accidentally send an `Rc<T>` value across threads unsafely_). Saat (_When we tried to do this in Listing 16-14, we got the error `the trait Send is not implemented for Rc<Mutex<i32>>`_). Sewaktu (_When we switched to `Arc<T>`, which does implement `Send`, the code compiled_).

Tipe-tipe (_Any type composed entirely of `Send` types is automatically marked as `Send` as well_). Pangkalan (_Almost all primitive types are `Send`, aside from raw pointers, which we’ll discuss in Chapter 20_).

<!-- Old headings. Do not remove or links may break. -->

<a id="allowing-access-from-multiple-threads-with-sync"></a>

### Meretas Akses Berbarengan Lintas Multi Threads (Accessing from Multiple Threads)

Tanda (_The `Sync` marker trait indicates that it is safe for the type implementing `Sync` to be referenced from multiple threads_). Maksudnya (_In other words, any type `T` implements `Sync` if `&T` (an immutable reference to `T`) implements `Send`, meaning the reference can be sent safely to another thread_). Identik (_Similar to `Send`, primitive types all implement `Sync`, and types composed entirely of types that implement `Sync` also implement `Sync`_).

Pangkalan (_The smart pointer `Rc<T>` also doesn’t implement `Sync` for the same reasons that it doesn’t implement `Send`_). Bentuk (_The `RefCell<T>` type (which we talked about in Chapter 15) and the family of related `Cell<T>` types don’t implement `Sync`_). Eksekutor (_The implementation of borrow checking that `RefCell<T>` does at runtime is not thread-safe_). Komponen (_The smart pointer `Mutex<T>` implements `Sync` and can be used to share access with multiple threads, as you saw in "Shared Access to `Mutex<T>`"_).

### Menjejalkan Manual Trait `Send` & `Sync` Berisiko Tak Aman (Implementing Send and Sync Manually Is Unsafe)

Dikarenakan (_Because types composed entirely of other types that implement the `Send` and `Sync` traits also automatically implement `Send` and `Sync`, we don’t have to implement those traits manually_). Sebagai (_As marker traits, they don’t even have any methods to implement_). Berguna (_They’re just useful for enforcing invariants related to concurrency_).

Membuat (_Manually implementing these traits involves implementing unsafe Rust code_). Koder (_We’ll talk about using unsafe Rust code in Chapter 20; for now, the important information is that building new concurrent types not made up of `Send` and `Sync` parts requires careful thought to uphold the safety guarantees_). Rujukan (_"The Rustonomicon" has more information about these guarantees and how to uphold them_).

## Rangkuman (Summary)

Hal (_This isn’t the last you’ll see of concurrency in this book: The next chapter focuses on async programming, and the project in Chapter 21 will use the concepts in this chapter in a more realistic situation than the smaller examples discussed here_).

Sebagaimana (_As mentioned earlier, because very little of how Rust handles concurrency is part of the language, many concurrency solutions are implemented as crates_). Alat-alat (_These evolve more quickly than the standard library, so be sure to search online for the current, state-of-the-art crates to use in multithreaded situations_).

Pangkalan (_The Rust standard library provides channels for message passing and smart pointer types, such as `Mutex<T>` and `Arc<T>`, that are safe to use in concurrent contexts_). Eksekutor (_The type system and the borrow checker ensure that the code using these solutions won’t end up with data races or invalid references_). Apabila (_Once you get your code to compile, you can rest assured that it will happily run on multiple threads without the kinds of hard-to-track-down bugs common in other languages_). Konkurensi (_Concurrent programming is no longer a concept to be afraid of: Go forth and make your programs concurrent, fearlessly!_)

[shared-access]: ch16-03-shared-state.html#shared-access-to-mutext
[nomicon]: ../nomicon/index.html

{{#quiz quizzes/ch16-04-extensible-concurrency-send-and-sync.toml}}

