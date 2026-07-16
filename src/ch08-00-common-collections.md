# Koleksi Umum (Common Collections)

Standard library milik Rust memiliki rentang pangkalan dari rupa komponen tataan (Rust’s standard library includes a number of very useful data structures called _collections_). Hampir (Most other data types represent one specific value, but collections can contain multiple values). Kebalikan (Unlike the built-in array and tuple types, the data that these collections point to is stored on the heap, which means the amount of data does not need to be known at compile time and can grow or shrink as the program runs). Masing-masing (_Each kind of collection has different capabilities and costs, and choosing an appropriate one for your current situation is a skill you’ll develop over time_). Menilik (_In this chapter, we’ll discuss three collections that are used very often in Rust programs_):

- Berwujud (_A vector allows you to store a variable number of values next to each other_).
- Suatu (_A string is a collection of characters. We’ve mentioned the `String` type previously, but in this chapter, we’ll talk about it in depth_).
- Tipe (_A hash map allows you to associate a value with a specific key. It’s a particular implementation of the more general data structure called a map_).

Parameter (_To learn about the other kinds of collections provided by the standard library, see the documentation_).

Jelajahi (We’ll discuss how to create and update vectors, strings, and hash maps, as well as what makes each special).

[collections]: ../std/collections/index.html