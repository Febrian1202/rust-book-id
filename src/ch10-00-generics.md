# Tipe Generik (Generic Types), Traits, dan Lifetimes

Tiap (`Every programming language has tools for effectively handling the duplication of concepts`). Di (`In Rust, one such tool is generics: abstract stand-ins for concrete types or other properties`). Parameter (`We can express the behavior of generics or how they relate to other generics without knowing what will be in their place when compiling and running the code`).

Rupa (`Functions can take parameters of some generic type, instead of a concrete type like i32 or String, in the same way they take parameters with unknown values to run the same code on multiple concrete values`). Kenyataannya (`In fact, we already used generics in Chapter 6 with Option<T>, in Chapter 8 with Vec<T> and HashMap<K, V>, and in Chapter 9 with Result<T, E>`). Pada (`In this chapter, you’ll explore how to define your own types, functions, and methods with generics!`)

Berawal (`First, we’ll review how to extract a function to reduce code duplication`). Lantas (`We’ll then use the same technique to make a generic function from two functions that differ only in the types of their parameters`). Koder (`We’ll also explain how to use generic types in struct and enum definitions`).

Melangkah (`Then, you’ll learn how to use traits to define behavior in a generic way`). Di (`You can combine traits with generic types to constrain a generic type to accept only those types that have a particular behavior, as opposed to just any type`).

Penutup (`Finally, we’ll discuss lifetimes: a variety of generics that give the compiler information about how references relate to each other`). Fungsionalitas (`Lifetimes allow us to give the compiler enough information about borrowed values so that it can ensure that references will be valid in more situations than it could without our help`).

## Mengeliminasi Pengulangan Lewat Ekstraksi Fungsi (Removing Duplication by Extracting a Function)

Komponen (`Generics allow us to replace specific types with a placeholder that represents multiple types to remove code duplication`). Sebelum (`Before diving into generics syntax, let’s first look at how to remove duplication in a way that doesn’t involve generic types by extracting a function that replaces specific values with a placeholder that represents multiple values`). Maka (`Then, we’ll apply the same technique to extract a generic function!`) Tilik (`By looking at how to recognize duplicated code you can extract into a function, you’ll start to recognize duplicated code that can use generics`).

Berawal (`We’ll begin with the short program in Listing 10-1 that finds the largest number in a list`).

<Listing number="10-1" file-name="src/main.rs" caption="Mengekstrak (Finding the largest number in a list of numbers)">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-01/src/main.rs:here}}
```

</Listing>

Parameter (`We store a list of integers in the variable number_list and place a reference to the first number in the list in a variable named largest`). Lantas (`We then iterate through all the numbers in the list, and if the current number is greater than the number stored in largest, we replace the reference in that variable`). Andaikata (`However, if the current number is less than or equal to the largest number seen so far, the variable doesn’t change, and the code moves on to the next number in the list`). Pada (`After considering all the numbers in the list, largest should refer to the largest number, which in this case is 100`).

Beban (`We’ve now been tasked with finding the largest number in two different lists of numbers`). Guna (`To do so, we can choose to duplicate the code in Listing 10-1 and use the same logic at two different places in the program, as shown in Listing 10-2`).

<Listing number="10-2" file-name="src/main.rs" caption="Memproses (`Code to find the largest number in two lists of numbers`)">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-02/src/main.rs}}
```

</Listing>

Biarpun (`Although this code works, duplicating code is tedious and error-prone`). Koder (`We also have to remember to update the code in multiple places when we want to change it`).

Demi (`To eliminate this duplication, we’ll create an abstraction by defining a function that operates on any list of integers passed in as a parameter`). Tipe (`This solution makes our code clearer and lets us express the concept of finding the largest number in a list abstractly`).

Simak (`In Listing 10-3, we extract the code that finds the largest number into a function named largest`). Rupa (`Then, we call the function to find the largest number in the two lists from Listing 10-2`). Komponen (`We could also use the function on any other list of i32 values we might have in the future`).

<Listing number="10-3" file-name="src/main.rs" caption="Tipe (Abstracted code to find the largest number in two lists)">

```rust
{{#rustdoc_include ../listings/ch10-generic-types-traits-and-lifetimes/listing-10-03/src/main.rs:here}}
```

</Listing>

Tipe (`The largest function has a parameter called list, which represents any concrete slice of i32 values we might pass into the function`). Di (`As a result, when we call the function, the code runs on the specific values that we pass in`).

Rangkuman (`In summary, here are the steps we took to change the code from Listing 10-2 to Listing 10-3`):

1. Pemindaian (`Identify duplicate code`).
1. Pengekstrakan (`Extract the duplicate code into the body of the function, and specify the inputs and return values of that code in the function signature`).
1. Penyesuaian (`Update the two instances of duplicated code to call the function instead`).

Akan (`Next, we’ll use these same steps with generics to reduce code duplication`). Serupa (`In the same way that the function body can operate on an abstract list instead of specific values, generics allow code to operate on abstract types`).

Umpamanya (`For example, say we had two functions: one that finds the largest item in a slice of i32 values and one that finds the largest item in a slice of char values`). Komputasi (`How would we eliminate that duplication? Let’s find out!`)