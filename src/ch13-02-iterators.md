## Memproses Sekumpulan Barisan Komponen Berurutan Berbekal `Iterators` (Processing a Series of Items with Iterators)

Pola (`The iterator pattern allows you to perform some task on a sequence of items in turn`). Pengatur (`An iterator is responsible for the logic of iterating over each item and determining when the sequence has finished`). Saat (`When you use iterators, you don’t have to reimplement that logic yourself`).

Pada (`In Rust, iterators are lazy, meaning they have no effect until you call methods that consume the iterator to use it up`). Umpama (`For example, the code in Listing 13-10 creates an iterator over the items in the vector v1 by calling the iter method defined on Vec<T>`). Skrip (`This code by itself doesn’t do anything useful`).

<Listing number="13-10" file-name="src/main.rs" caption="Mencipta (`Creating an iterator`)">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-10/src/main.rs:here}}
```

</Listing>

Tipe (`The iterator is stored in the v1_iter variable`). Setelah (`Once we’ve created an iterator, we can use it in a variety of ways`). Di (`In Listing 3-5, we iterated over an array using a for loop to execute some code on each of its items`). Di bawah (`Under the hood, this implicitly created and then consumed an iterator, but we glossed over how exactly that works until now`).

Dalam (`In the example in Listing 13-11, we separate the creation of the iterator from the use of the iterator in the for loop`). Tatkala (`When the for loop is called using the iterator in v1_iter, each element in the iterator is used in one iteration of the loop, which prints out each value`).

<Listing number="13-11" file-name="src/main.rs" caption="Mengeksploitasi (`Using an iterator in a for loop`)">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-11/src/main.rs:here}}
```

</Listing>

Berbeda (`In languages that don’t have iterators provided by their standard libraries, you would likely write this same functionality by starting a variable at index 0, using that variable to index into the vector to get a value, and incrementing the variable value in a loop until it reached the total number of items in the vector`).

Rupa (`Iterators handle all of that logic for you, cutting down on repetitive code you could potentially mess up`). Fitur (`Iterators give you more flexibility to use the same logic with many different kinds of sequences, not just data structures you can index into, like vectors`). Ayo (`Let’s examine how iterators do that`).

### Atribut Trait `Iterator` Serta Fungsi `next` (The Iterator Trait and the next Method)

Semua (`All iterators implement a trait named Iterator that is defined in the standard library`). Barisan (`The definition of the trait looks like this`):

```rust
pub trait Iterator {
    type Item;

    fn next(&mut self) -> Option<Self::Item>;

    // methods with default implementations elided
}
```

Catat (`Notice that this definition uses some new syntax: type Item and Self::Item, which are defining an associated type with this trait`). Kelak (`We’ll talk about associated types in depth in Chapter 20`). Kini (`For now, all you need to know is that this code says implementing the Iterator trait requires that you also define an Item type, and this Item type is used in the return type of the next method`). Sebagaimana (`In other words, the Item type will be the type returned from the iterator`).

Kewajiban (`The Iterator trait only requires implementors to define one method: the next method, which returns one item of the iterator at a time, wrapped in Some, and, when iteration is over, returns None`).

Kami (`We can call the next method on iterators directly; Listing 13-12 demonstrates what values are returned from repeated calls to next on the iterator created from the vector`).

<Listing number="13-12" file-name="src/lib.rs" caption="Memanggil (`Calling the next method on an iterator`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-12/src/lib.rs:here}}
```

</Listing>

Penting (`Note that we needed to make v1_iter mutable: Calling the next method on an iterator changes internal state that the iterator uses to keep track of where it is in the sequence`). Maksudnya (`In other words, this code consumes, or uses up, the iterator`). Tiap (`Each call to next eats up an item from the iterator`). Koder (`We didn’t need to make v1_iter mutable when we used a for loop, because the loop took ownership of v1_iter and made it mutable behind the scenes`).

Juga (`Also note that the values we get from the calls to next are immutable references to the values in the vector`). Pemanggilan (`The iter method produces an iterator over immutable references`). Jika (`If we want to create an iterator that takes ownership of v1 and returns owned values, we can call into_iter instead of iter`). Analoginya (`Similarly, if we want to iterate over mutable references, we can call iter_mut instead of iter`).

### Fungsi-fungsi yang Menghabiskan Iterator (Methods That Consume the Iterator)

Pangkalan (`The Iterator trait has a number of different methods with default implementations provided by the standard library; you can find out about these methods by looking in the standard library API documentation for the Iterator trait`). Sejumlah (`Some of these methods call the next method in their definition, which is why you’re required to implement the next method when implementing the Iterator trait`).

Kategori (`Methods that call next are called consuming adapters because calling them uses up the iterator`). Misal (`One example is the sum method, which takes ownership of the iterator and iterates through the items by repeatedly calling next, thus consuming the iterator`). Saat (`As it iterates through, it adds each item to a running total and returns the total when iteration is complete`). Tilik (`Listing 13-13 has a test illustrating a use of the sum method`).

<Listing number="13-13" file-name="src/lib.rs" caption="Menyedot (`Calling the sum method to get the total of all items in the iterator`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-13/src/lib.rs:here}}
```

</Listing>

Larangan (`We aren’t allowed to use v1_iter after the call to sum, because sum takes ownership of the iterator we call it on`).

### Metode Untuk Melahirkan Iterators Baru (Methods That Produce Other Iterators)

Rupa (`Iterator adapters are methods defined on the Iterator trait that don’t consume the iterator`). Gantinya (`Instead, they produce different iterators by changing some aspect of the original iterator`).

Tilik (`Listing 13-14 shows an example of calling the iterator adapter method map, which takes a closure to call on each item as the items are iterated through`). Hasil (`The map method returns a new iterator that produces the modified items`). Blok (`The closure here creates a new iterator in which each item from the vector will be incremented by 1`).

<Listing number="13-14" file-name="src/main.rs" caption="Mendeklarasikan (`Calling the iterator adapter map to create a new iterator`)">

```rust,not_desired_behavior
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-14/src/main.rs:here}}
```

</Listing>

Peringatan (`However, this code produces a warning`):

```console
{{#include ../listings/ch13-functional-features/listing-13-14/output.txt}}
```

Pangkalan (`The code in Listing 13-14 doesn’t do anything; the closure we’ve specified never gets called`). Alarm (`The warning reminds us why: Iterator adapters are lazy, and we need to consume the iterator here`).

Memperbaiki (`To fix this warning and consume the iterator, we’ll use the collect method, which we used with env::args in Listing 12-1`). Fungsi (`This method consumes the iterator and collects the resultant values into a collection data type`).

Di (`In Listing 13-15, we collect the results of iterating over the iterator that’s returned from the call to map into a vector`). Rupa (`This vector will end up containing each item from the original vector, incremented by 1`).

<Listing number="13-15" file-name="src/main.rs" caption="Merangkai (`Calling the map method to create a new iterator, and then calling the collect method to consume the new iterator and create a vector`)">

```rust
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-15/src/main.rs:here}}
```

</Listing>

Berkat (`Because map takes a closure, we can specify any operation we want to perform on each item`). Ini (`This is a great example of how closures let you customize some behavior while reusing the iteration behavior that the Iterator trait provides`).

Pengguna (`You can chain multiple calls to iterator adapters to perform complex actions in a readable way`). Namun (`But because all iterators are lazy, you have to call one of the consuming adapter methods to get results from calls to iterator adapters`).

<!-- Old headings. Do not remove or links may break. -->

<a id="using-closures-that-capture-their-environment"></a>

### Menangkap Perihal Ekosistem Sekitarnya Memakai Closures (Closures That Capture Their Environment)

Kerapkali (`Many iterator adapters take closures as arguments, and commonly the closures we’ll specify as arguments to iterator adapters will be closures that capture their environment`).

Umpama (`For this example, we’ll use the filter method that takes a closure`). Komponen (`The closure gets an item from the iterator and returns a bool`). Andai (`If the closure returns true, the value will be included in the iterator produced by filter`). Bila (`If the closure returns false, the value won’t be included`).

Di (`In Listing 13-16, we use filter with a closure that captures the shoe_size variable from its environment to iterate over a collection of Shoe struct instances`). Ini (`It will return only shoes that are the specified size`).

<Listing number="13-16" file-name="src/lib.rs" caption="Memfilter (`Using the filter method with a closure that captures shoe_size`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch13-functional-features/listing-13-16/src/lib.rs}}
```

</Listing>

Fungsi (`The shoes_in_size function takes ownership of a vector of shoes and a shoe size as parameters`). Kembalian (`It returns a vector containing only shoes of the specified size`).

Di (`In the body of shoes_in_size, we call into_iter to create an iterator that takes ownership of the vector`). Lantas (`Then, we call filter to adapt that iterator into a new iterator that only contains elements for which the closure returns true`).

Fungsional (`The closure captures the shoe_size parameter from the environment and compares the value with each shoe’s size, keeping only shoes of the size specified`). Penghujung (`Finally, calling collect gathers the values returned by the adapted iterator into a vector that’s returned by the function`).

Skrip (`The test shows that when we call shoes_in_size, we get back only shoes that have the same size as the value we specified`).

{{#quiz quizzes/ch13-02-iterators.toml}}

