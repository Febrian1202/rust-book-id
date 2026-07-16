## Menyimpan Daftar Nilai Memakai Vectors (Storing Lists of Values with Vectors)

Tipe koleksi (_The first collection type we’ll look at is `Vec<T>`, also known as a vector_). Peruntukkan (Vectors allow you to store more than one value in a single data structure that puts all the values next to each other in memory). Pangkalan (Vectors can only store values of the same type). Terbukti (They are useful when you have a list of items, such as the lines of text in a file or the prices of items in a shopping cart).

### Mencipta Vector Baru (Creating a New Vector)

Guna (To create a new, empty vector, we call the `Vec::new` function, as shown in Listing 8-1).

<Listing number="8-1" caption="Tataan (Creating a new, empty vector to hold values of type `i32`)">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-01/src/main.rs:here}}
```

</Listing>

Perhatian (_Note that we added a type annotation here_). Musababnya (_Because we aren’t inserting any values into this vector, Rust doesn’t know what kind of elements we intend to store_). Hal (_This is an important point_). Rentangan (Vectors are implemented using generics; we’ll cover how to use generics with your own types in Chapter 10). Tipe (_For now, know that the `Vec<T>` type provided by the standard library can hold any type_). Di pangkalan (When we create a vector to hold a specific type, we can specify the type within angle brackets). Berbekal (_In Listing 8-1, we’ve told Rust that the `Vec<T>` in `v` will hold elements of the `i32` type_).

Umumnya (More often, you’ll create a `Vec<T>` with initial values, and Rust will infer the type of value you want to store, so you rarely need to do this type annotation). Rust (_Rust conveniently provides the `vec!` macro, which will create a new vector that holds the values you give it_). Di (_Listing 8-2 creates a new `Vec<i32>` that holds the values `1`, `2`, and `3`_). Pangkalan (_The integer type is `i32` because that’s the default integer type, as we discussed in the "Data Types" section of Chapter 3_).

<Listing number="8-2" caption="Menyimpan (Creating a new vector containing values)">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-02/src/main.rs:here}}
```

</Listing>

Dikarenakan (`Because we’ve given initial i32 values, Rust can infer that the type of v is Vec<i32>, and the type annotation isn’t necessary`). Lantas (Next, we’ll look at how to modify a vector).

### Merombak Vector (Updating a Vector)

Guna (_To create a vector and then add elements to it, we can use the `push` method, as shown in Listing 8-3_).

<Listing number="8-3" caption="Mendayagunakan (Using the `push` method to add values to a vector)">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-03/src/main.rs:here}}
```

</Listing>

Senantiasa (As with any variable, if we want to be able to change its value, we need to make it mutable using the `mut` keyword, as discussed in Chapter 3). Elemen (`The numbers we place inside are all of type i32, and Rust infers this from the data, so we don’t need the Vec<i32> annotation`).

### Mengurai Nilai Vector (Reading Elements of Vectors)

Ada (`There are two ways to reference a value stored in a vector: via indexing or by using the get method`). Di (In the following examples, we’ve annotated the types of the values that are returned from these functions for extra clarity).

Simak (Listing 8-4 shows both methods of accessing a value in a vector, with indexing syntax and the `get` method).

<Listing number="8-4" caption="Rentang (Using indexing syntax and using the `get` method to access an item in a vector)">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-04/src/main.rs:here}}
```

</Listing>

Sadar (`Note a few details here`). Kita (`We use the index value of 2 to get the third element because vectors are indexed by number, starting at zero`). Komponen (`Using & and [] gives us a reference to the element at the index value`). Pada (`When we use the get method with the index passed as an argument, we get an Option<&T> that we can use with match`).

Menimbang (Rust provides these two ways to reference an element so that you can choose how the program behaves when you try to use an index value outside the range of existing elements). Misalnya (As an example, let’s see what happens when we have a vector of five elements and then we try to access an element at index 100 with each technique, as shown in Listing 8-5).

<Listing number="8-5" caption="Pemanggilan (Attempting to access the element at index 100 in a vector containing five elements)">

```rust,should_panic,panics
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-05/src/main.rs:here}}
```

</Listing>

Kapan (_When we run this code, the first `[]` method will cause the program to panic because it references a nonexistent element_). Rentang (_This method is best used when you want your program to crash if there’s an attempt to access an element past the end of the vector_).

Tatkala (_When the `get` method is passed an index that is outside the vector, it returns `None` without panicking_). Programer (You would use this method if accessing an element beyond the range of the vector may happen occasionally under normal circumstances). Rupa (Your code will then have logic to handle having either `Some(&element)` or `None`, as discussed in Chapter 6). Pengibaratan (For example, the index could be coming from a person entering a number). Andai (If they accidentally enter a number that’s too large and the program gets a `None` value, you could tell the user how many items are in the current vector and give them another chance to enter a valid value). Perkara (That would be more user-friendly than crashing the program due to a typo!)

Saat (`When the program has a valid reference, the borrow checker enforces the ownership and borrowing rules (covered in Chapter 4) to ensure that this reference and any other references to the contents of the vector remain valid`). Mengenang (Recall the rule that states you can’t have mutable and immutable references in the same scope). Syarat (That rule applies in Listing 8-6, where we hold an immutable reference to the first element in a vector and try to add an element to the end). Aplikasi (`This program won’t work if we also try to refer to that element later in the function`).

<Listing number="8-6" caption="Percobaan (Attempting to add an element to a vector while holding a reference to an item)">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-06/src/main.rs:here}}
```

</Listing>

Komputasi (_Compiling this code will result in this error_):

```console
{{#include ../listings/ch08-common-collections/listing-08-06/output.txt}}
```

Skrip (The code in Listing 8-6 might look like it should work: Why should a reference to the first element care about changes at the end of the vector?) Pemicu (_This error is due to the way vectors work: Because vectors put the values next to each other in memory, adding a new element onto the end of the vector might require allocating new memory and copying the old elements to the new space, if there isn’t enough room to put all the elements next to each other where the vector is currently stored_). Kasus (`In that case, the reference to the first element would be pointing to deallocated memory`). Pangkalan (_The borrowing rules prevent programs from ending up in that situation_).

> Note: Tilik _(For more on the implementation details of the `Vec<T>` type, see "The Rustonomicon")_.

### Menggelar Perulangan Vector (Iterating Over the Values in a Vector)

Guna (`To access each element in a vector in turn, we would iterate through all of the elements rather than use indices to access one at a time`). Wujud (Listing 8-7 shows how to use a `for` loop to get immutable references to each element in a vector of `i32` values and print them).

<Listing number="8-7" caption="Pen-tataan (_Printing each element in a vector by iterating over the elements using a `for` loop_)">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-07/src/main.rs:here}}
```

</Listing>

Koder (We can also iterate over mutable references to each element in a mutable vector in order to make changes to all the elements). Pangkalan (The `for` loop in Listing 8-8 will add `50` to each element).

<Listing number="8-8" caption="Tipe (Iterating over mutable references to elements in a vector)">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-08/src/main.rs:here}}
```

</Listing>

Modifikasi (_To change the value that the mutable reference refers to, we have to use the `*` dereference operator to get to the value in `i` before we can use the `+=` operator_). Peng-koder (_We’ll talk more about the dereference operator in the "Following the Reference to the Value" section of Chapter 15_).

Operasi (`Iterating over a vector, whether immutably or mutably, is safe because of the borrow checker’s rules`). Bila (`If we attempted to insert or remove items in the for loop bodies in Listing 8-7 and Listing 8-8, we would get a compiler error similar to the one we got with the code in Listing 8-6`). Hal (_The reference to the vector that the `for` loop holds prevents simultaneous modification of the whole vector_).

### Mendayagunakan Enum demi Pangkalan Data Majemuk (Using an Enum to Store Multiple Types)

Sistem (Vectors can only store values that are of the same type). Seringkali (`This can be inconvenient; there are definitely use cases for needing to store a list of items of different types`). Syukur (`Fortunately, the variants of an enum are defined under the same enum type, so when we need one type to represent elements of different types, we can define and use an enum!`)

Perumpamaan (`For example, say we want to get values from a row in a spreadsheet in which some of the columns in the row contain integers, some floating-point numbers, and some strings`). Tipe (`We can define an enum whose variants will hold the different value types, and all the enum variants will be considered the same type: that of the enum`). Karenanya (`Then, we can create a vector to hold that enum and so, ultimately, hold different types`). Simak (`We’ve demonstrated this in Listing 8-9`).

<Listing number="8-9" caption="Mendeklarasikan (_Defining an enum to store values of different types in one vector_)">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-09/src/main.rs:here}}
```

</Listing>

Sistem (`Rust needs to know what types will be in the vector at compile time so that it knows exactly how much memory on the heap will be needed to store each element`). Pangkalan (_We must also be explicit about what types are allowed in this vector_). Andai (`If Rust allowed a vector to hold any type, there would be a chance that one or more of the types would cause errors with the operations performed on the elements of the vector`). Operasi (Using an enum plus a `match` expression means that Rust will ensure at compile time that every possible case is handled, as discussed in Chapter 6).

Bila (`If you don’t know the exhaustive set of types a program will get at runtime to store in a vector, the enum technique won’t work`). Rupa (`Instead, you can use a trait object, which we’ll cover in Chapter 18`).

Sesudah (_Now that we’ve discussed some of the most common ways to use vectors, be sure to review the API documentation for all of the many useful methods defined on `Vec<T>` by the standard library_). Umpamanya (`For example, in addition to push, a pop method removes and returns the last element`).

### Penghapusan Vector Memberangus Isinya (Dropping a Vector Drops Its Elements)

Persis (`Like any other struct, a vector is freed when it goes out of scope, as annotated in Listing 8-10`).

<Listing number="8-10" caption="Pemaparan (_Showing where the vector and its elements are dropped_)">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-10/src/main.rs:here}}
```

</Listing>

Tatkala (`When the vector gets dropped, all of its contents are also dropped, meaning the integers it holds will be cleaned up`). Pengawas (The borrow checker ensures that any references to contents of a vector are only used while the vector itself is valid).

Silahkan (Let’s move on to the next collection type: `String`!)

[data-types]: ch03-02-data-types.html#data-types
[nomicon]: ../nomicon/vec/vec.html
[vec-api]: ../std/vec/struct.Vec.html
[deref]: ch15-02-deref.html#following-the-pointer-to-the-value-with-the-dereference-operator

{{#quiz quizzes/ch08-01-vec-sec1.toml}}

{{#quiz quizzes/ch08-01-vec-sec2.toml}}

