<!-- Old headings. Do not remove or links may break. -->

<a id="comparing-performance-loops-vs-iterators"></a>

## Uji Performa Antara Loops Versus Iterators

Koder (`To determine whether to use loops or iterators, you need to know which implementation is faster: the version of the search function with an explicit for loop or the version with iterators`).

Kita (`We ran a benchmark by loading the entire contents of The Adventures of Sherlock Holmes by Sir Arthur Conan Doyle into a String and looking for the word the in the contents`). Menariknya (`Here are the results of the benchmark on the version of search using the for loop and the version using iterators`):

```text
test bench_search_for  ... bench:  19,620,300 ns/iter (+/- 915,700)
test bench_search_iter ... bench:  19,234,900 ns/iter (+/- 657,200)
```

Wujud (`The two implementations have similar performance!`) Penjelasan (`We won’t explain the benchmark code here because the point is not to prove that the two versions are equivalent but to get a general sense of how these two implementations compare performance-wise`).

Rentangan (`For a more comprehensive benchmark, you should check using various texts of various sizes as the contents, different words and words of different lengths as the query, and all kinds of other variations`). Memang (`The point is this: Iterators, although a high-level abstraction, get compiled down to roughly the same code as if you’d written the lower-level code yourself`). Oleh karenanya (`Iterators are one of Rust’s zero-cost abstractions, by which we mean that using the abstraction imposes no additional runtime overhead`). Menarik (`This is analogous to how Bjarne Stroustrup, the original designer and implementor of C++, defines zero-overhead in his 2012 ETAPS keynote presentation “Foundations of C++”`):

> Pangkalan (`In general, C++ implementations obey the zero-overhead principle: What you don’t use, you don’t pay for`). Lantas (`And further: What you do use, you couldn’t hand code any better`).

Sering (`In many cases, Rust code using iterators compiles to the same assembly you’d write by hand`). Alat (`Optimizations such as loop unrolling and eliminating bounds checking on array access apply and make the resultant code extremely efficient`). Dengan ini (`Now that you know this, you can use iterators and closures without fear!`) Jajaran (`They make code seem like it’s higher level but don’t impose a runtime performance penalty for doing so`).

## Rangkuman (Summary)

Fitur (`Closures and iterators are Rust features inspired by functional programming language ideas`). Menyumbang (`They contribute to Rust’s capability to clearly express high-level ideas at low-level performance`). Fungsional (`The implementations of closures and iterators are such that runtime performance is not affected`). Inilah (`This is part of Rust’s goal to strive to provide zero-cost abstractions`).

Maju (`Now that we’ve improved the expressiveness of our I/O project, let’s look at some more features of cargo that will help us share the project with the world`).