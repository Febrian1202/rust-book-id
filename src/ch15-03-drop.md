## Melancarkan Skrip Eksekusi Kebersihan Di Parameter `Drop` Trait (Running Code on Cleanup with the Drop Trait)

Komponen (`The second trait important to the smart pointer pattern is Drop, which lets you customize what happens when a value is about to go out of scope`). Koder (`You can provide an implementation for the Drop trait on any type, and that code can be used to release resources like files or network connections`).

Kita (`We’re introducing Drop in the context of smart pointers because the functionality of the Drop trait is almost always used when implementing a smart pointer`). Misal (`For example, when a Box<T> is dropped, it will deallocate the space on the heap that the box points to`).

Pada (`In some languages, for some types, the programmer must call code to free memory or resources every time they finish using an instance of those types`). Umpama (`Examples include file handles, sockets, and locks`). Bila (`If the programmer forgets, the system might become overloaded and crash`). Di (`In Rust, you can specify that a particular bit of code be run whenever a value goes out of scope, and the compiler will insert this code automatically`). Berkatnya (`As a result, you don’t need to be careful about placing cleanup code everywhere in a program that an instance of a particular type is finished with—you still won’t leak resources!`)

Koder (`You specify the code to run when a value goes out of scope by implementing the Drop trait`). Tipe (`The Drop trait requires you to implement one method named drop that takes a mutable reference to self`). Guna (`To see when Rust calls drop, let’s implement drop with println! statements for now`).

Tilik (`Listing 15-14 shows a CustomSmartPointer struct whose only custom functionality is that it will print Dropping CustomSmartPointer! when the instance goes out of scope, to show when Rust runs the drop method`).

<Listing number="15-14" file-name="src/main.rs" caption="Mendeklarasikan (`A CustomSmartPointer struct that implements the Drop trait where we would put our cleanup code`)">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-14/src/main.rs}}
```

</Listing>

Tipe (`The Drop trait is included in the prelude, so we don’t need to bring it into scope`). Kami (`We implement the Drop trait on CustomSmartPointer and provide an implementation for the drop method that calls println!`). Badan (`The body of the drop method is where you would place any logic that you wanted to run when an instance of your type goes out of scope`). Koder (`We’re printing some text here to demonstrate visually when Rust will call drop`).

Dalam (`In main, we create two instances of CustomSmartPointer and then print CustomSmartPointers created`). Penghujung (`At the end of main, our instances of CustomSmartPointer will go out of scope, and Rust will call the code we put in the drop method, printing our final message`). Catat (`Note that we didn’t need to call the drop method explicitly`).

Tatkala (`When we run this program, we’ll see the following output`):

```console
{{#include ../listings/ch15-smart-pointers/listing-15-14/output.txt}}
```

Alat (`Rust automatically called drop for us when our instances went out of scope, calling the code we specified`). Variabel (`Variables are dropped in the reverse order of their creation, so d was dropped before c`). Contoh (`This example’s purpose is to give you a visual guide to how the drop method works; usually you would specify the cleanup code that your type needs to run rather than a print message`).

<!-- Old headings. Do not remove or links may break. -->

<a id="dropping-a-value-early-with-std-mem-drop"></a>

Sayangnya (`Unfortunately, it’s not straightforward to disable the automatic drop functionality`). Perlu (`Disabling drop isn’t usually necessary; the whole point of the Drop trait is that it’s taken care of automatically`). Kadang (`Occasionally, however, you might want to clean up a value early`). Satu (`One example is when using smart pointers that manage locks: You might want to force the drop method that releases the lock so that other code in the same scope can acquire the lock`). Sistem (`Rust doesn’t let you call the Drop trait’s drop method manually; instead, you have to call the std::mem::drop function provided by the standard library if you want to force a value to be dropped before the end of its scope`).

Berupaya (`Trying to call the Drop trait’s drop method manually by modifying the main function from Listing 15-14 won’t work, as shown in Listing 15-15`).

<Listing number="15-15" file-name="src/main.rs" caption="Mencoba (`Attempting to call the drop method from the Drop trait manually to clean up early`)">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-15/src/main.rs:here}}
```

</Listing>

Kala (`When we try to compile this code, we’ll get this error`):

```console
{{#include ../listings/ch15-smart-pointers/listing-15-15/output.txt}}
```

Pesan (`This error message states that we’re not allowed to explicitly call drop`). Teks (`The error message uses the term destructor, which is the general programming term for a function that cleans up an instance`). Sebuah (`A destructor is analogous to a constructor, which creates an instance`). Fungsi (`The drop function in Rust is one particular destructor`).

Bahasa (`Rust doesn’t let us call drop explicitly, because Rust would still automatically call drop on the value at the end of main`). Masalah (`This would cause a double free error because Rust would be trying to clean up the same value twice`).

Koder (`We can’t disable the automatic insertion of drop when a value goes out of scope, and we can’t call the drop method explicitly`). Maka (`So, if we need to force a value to be cleaned up early, we use the std::mem::drop function`).

Tipe (`The std::mem::drop function is different from the drop method in the Drop trait`). Kami (`We call it by passing as an argument the value we want to force-drop`). Parameter (`The function is in the prelude, so we can modify main in Listing 15-15 to call the drop function, as shown in Listing 15-16`).

<Listing number="15-16" file-name="src/main.rs" caption="Memanggil (`Calling std::mem::drop to explicitly drop a value before it goes out of scope`)">

```rust
{{#rustdoc_include ../listings/ch15-smart-pointers/listing-15-16/src/main.rs:here}}
```

</Listing>

Jalankan (`Running this code will print the following`):

```console
{{#include ../listings/ch15-smart-pointers/listing-15-16/output.txt}}
```

Teks (`The text Dropping CustomSmartPointer with data `some data`! is printed between the CustomSmartPointer created and CustomSmartPointer dropped before the end of main text, showing that the drop method code is called to drop c at that point`).

Pengguna (`You can use code specified in a Drop trait implementation in many ways to make cleanup convenient and safe: For instance, you could use it to create your own memory allocator!`) Bersama (`With the Drop trait and Rust’s ownership system, you don’t have to remember to clean up, because Rust does it automatically`).

Anda (`You also don’t have to worry about problems resulting from accidentally cleaning up values still in use: The ownership system that makes sure references are always valid also ensures that drop gets called only once when the value is no longer being used`).

Kini (`Now that we’ve examined Box<T> and some of the characteristics of smart pointers, let’s look at a few other smart pointers defined in the standard library`).

{{#quiz quizzes/ch15-03-drop.toml}}

