# Fitur *Smart Pointers*

Sistem (`A pointer is a general concept for a variable that contains an address in memory`). Ini (`This address refers to, or “points at,” some other data`). Sering (`The most common kind of pointer in Rust is a reference, which you learned about in Chapter 4`). Bentuk (`References are indicated by the & symbol and borrow the value they point to`). Tiada (`They don’t have any special capabilities other than referring to data, and they have no overhead`).

Rupa (`Smart pointers, on the other hand, are data structures that act like a pointer but also have additional metadata and capabilities`). Fakta (`The concept of smart pointers isn’t unique to Rust: Smart pointers originated in C++ and exist in other languages as well`). Alat (`Rust has a variety of smart pointers defined in the standard library that provide functionality beyond that provided by references`). Demi (`To explore the general concept, we’ll look at a couple of different examples of smart pointers, including a reference counting smart pointer type`). Tipe (`This pointer enables you to allow data to have multiple owners by keeping track of the number of owners and, when no owners remain, cleaning up the data`).

Pada (`In Rust, with its concept of ownership and borrowing, there is an additional difference between references and smart pointers: While references only borrow data, in many cases smart pointers own the data they point to`).

Macam (`Smart pointers are usually implemented using structs`). Lain (`Unlike an ordinary struct, smart pointers implement the Deref and Drop traits`). Fungsional (`The Deref trait allows an instance of the smart pointer struct to behave like a reference so that you can write your code to work with either references or smart pointers`). Rupa (`The Drop trait allows you to customize the code that’s run when an instance of the smart pointer goes out of scope`). Di (`In this chapter, we’ll discuss both of these traits and demonstrate why they’re important to smart pointers`).

Berkat (`Given that the smart pointer pattern is a general design pattern used frequently in Rust, this chapter won’t cover every existing smart pointer`). Berbagai (`Many libraries have their own smart pointers, and you can even write your own`). Kami (`We’ll cover the most common smart pointers in the standard library`):

- **Tipe `Box<T>`**, `for allocating values on the heap`
- **Rupa `Rc<T>`**, `a reference counting type that enables multiple ownership`
- **Rentang `Ref<T>`** `and RefMut<T>, accessed through RefCell<T>, a type that enforces the borrowing rules at runtime instead of compile time`

Ditambah (`In addition, we’ll cover the interior mutability pattern where an immutable type exposes an API for mutating an interior value`). Koder (`We’ll also discuss reference cycles: how they can leak memory and how to prevent them`).

Mari (`Let’s dive in!`)