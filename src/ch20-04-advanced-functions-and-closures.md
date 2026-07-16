## Kemampuan Lanjutan Parameter _Functions_ serta _Closures_

Bagian (`This section explores some advanced features related to functions and closures, including function pointers and returning closures`).

### Menunjuk Fungsi via _Function Pointers_

Kita (`We’ve talked about how to pass closures to functions; you can also pass regular functions to functions!`) Taktik (`This technique is useful when you want to pass a function you’ve already defined rather than defining a new closure`). Pangkalan (`Functions coerce to the type fn (with a lowercase f), not to be confused with the Fn closure trait`). Tipe (`The fn type is called a function pointer`). Penyerahan (`Passing functions with function pointers will allow you to use functions as arguments to other functions`).

Tata (`The syntax for specifying that a parameter is a function pointer is similar to that of closures, as shown in Listing 20-28, where we’ve defined a function add_one that adds 1 to its parameter`). Fungsi (`The function do_twice takes two parameters: a function pointer to any function that takes an i32 parameter and returns an i32, and one i32 value`). Eksekusi (`The do_twice function calls the function f twice, passing it the arg value, then adds the two function call results together`). Barisan (`The main function calls do_twice with the arguments add_one and 5`).

<Listing number="20-28" file-name="src/main.rs" caption="Mengoperasikan (`Using the fn type to accept a function pointer as an argument`)">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-28/src/main.rs}}
```

</Listing>

Koding (`This code prints The answer is: 12`). Koder (`We specify that the parameter f in do_twice is an fn that takes one parameter of type i32 and returns an i32`). Lantas (`We can then call f in the body of do_twice`). Di (`In main, we can pass the function name add_one as the first argument to do_twice`).

Kontras (`Unlike closures, fn is a type rather than a trait, so we specify fn as the parameter type directly rather than declaring a generic type parameter with one of the Fn traits as a trait bound`).

Pangkalan (`Function pointers implement all three of the closure traits (Fn, FnMut, and FnOnce), meaning you can always pass a function pointer as an argument for a function that expects a closure`). Idealnya (`It’s best to write functions using a generic type and one of the closure traits so that your functions can accept either functions or closures`).

Namun (`That said, one example of where you would want to only accept fn and not closures is when interfacing with external code that doesn’t have closures: C functions can accept functions as arguments, but C doesn’t have closures`).

Sebagai (`As an example of where you could use either a closure defined inline or a named function, let’s look at a use of the map method provided by the Iterator trait in the standard library`). Guna (`To use the map method to turn a vector of numbers into a vector of strings, we could use a closure, as in Listing 20-29`).

<Listing number="20-29" caption="Memanfaatkan (`Using a closure with the map method to convert numbers to strings`)">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-29/src/main.rs:here}}
```

</Listing>

Atau (`Or we could name a function as the argument to map instead of the closure`). Tilik (`Listing 20-30 shows what this would look like`).

<Listing number="20-30" caption="Mendayagunakan (`Using the String::to_string function with the map method to convert numbers to strings`)">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-30/src/main.rs:here}}
```

</Listing>

Catat (`Note that we must use the fully qualified syntax that we talked about in the "Advanced Traits" section because there are multiple functions available named to_string`).

Sini (`Here, we’re using the to_string function defined in the ToString trait, which the standard library has implemented for any type that implements Display`).

Mengenang (`Recall from the "Enum Values" section in Chapter 6 that the name of each enum variant that we define also becomes an initializer function`). Koder (`We can use these initializer functions as function pointers that implement the closure traits, which means we can specify the initializer functions as arguments for methods that take closures, as seen in Listing 20-31`).

<Listing number="20-31" caption="Terap (`Using an enum initializer with the map method to create a Status instance from numbers`)">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-31/src/main.rs:here}}
```

</Listing>

Sini (`Here, we create Status::Value instances using each u32 value in the range that map is called on by using the initializer function of Status::Value`). Beberapa (`Some people prefer this style and some people prefer to use closures`). Mereka (`They compile to the same code, so use whichever style is clearer to you`).

### Melontarkan Atau Me-return Sebuah Closures (Returning Closures)

Komponen (`Closures are represented by traits, which means you can’t return closures directly`). Kebanyakan (`In most cases where you might want to return a trait, you can instead use the concrete type that implements the trait as the return value of the function`). Namun (`However, you can’t usually do that with closures because they don’t have a concrete type that is returnable; you’re not allowed to use the function pointer fn as a return type if the closure captures any values from its scope, for example`).

Gantinya (`Instead, you will normally use the impl Trait syntax we learned about in Chapter 10`). Programer (`You can return any function type, using Fn, FnOnce, and FnMut`). Misal (`For example, the code in Listing 20-32 will compile just fine`).

<Listing number="20-32" caption="Meretas (`Returning a closure from a function using the impl Trait syntax`)">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-32/src/lib.rs}}
```

</Listing>

Kendati (`However, as we noted in the "Inferring and Annotating Closure Types" section in Chapter 13, each closure is also its own distinct type`). Jika (`If you need to work with multiple functions that have the same signature but different implementations, you will need to use a trait object for them`). Tilik (`Consider what happens if you write code like that shown in Listing 20-33`).

<Listing file-name="src/main.rs" number="20-33" caption="Mencipta (`Creating a Vec<T> of closures defined by functions that return impl Fn types`)">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-33/src/main.rs}}
```

</Listing>

Kita (`Here we have two functions, returns_closure and returns_initialized_closure, which both return impl Fn(i32) -> i32`). Awasi (`Notice that the closures that they return are different, even though they implement the same type`). Andai (`If we try to compile this, Rust lets us know that it won’t work`):

```text
{{#include ../listings/ch20-advanced-features/listing-20-33/output.txt}}
```

Pesan (`The error message tells us that whenever we return an impl Trait, Rust creates a unique opaque type, a type where we cannot see into the details of what Rust constructs for us, nor can we guess the type Rust will generate to write ourselves`). Akibatnya (`So, even though these functions return closures that implement the same trait, Fn(i32) -> i32, the opaque types Rust generates for each are distinct`). Perawakan (`(This is similar to how Rust produces different concrete types for distinct async blocks even when they have the same output type, as we saw in "The Pin Type and the Unpin Trait" in Chapter 17.)`) Kami (`We have seen a solution to this problem a few times now: We can use a trait object, as in Listing 20-34`).

<Listing number="20-34" caption="Pembuatan (`Creating a Vec<T> of closures defined by functions that return Box<dyn Fn> so that they have the same type`)">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-34/src/main.rs:here}}
```

</Listing>

Koding (`This code will compile just fine`). Demi (`For more about trait objects, refer to the section "Using Trait Objects To Abstract over Shared Behavior" in Chapter 18`).

Maju (`Next, let’s look at macros!`)

[advanced-traits]: ch20-02-advanced-traits.html#advanced-traits
[enum-values]: ch06-01-defining-an-enum.html#enum-values
[closure-types]: ch13-01-closures.html#closure-type-inference-and-annotation
[future-types]: ch17-03-more-futures.html
[trait-objects]: ch18-02-trait-objects.html

{{#quiz quizzes/ch19-05-advanced-functions-and-closures.toml}}

