## Fitur-fitur Lanjutan `Traits` (Advanced Traits)

Kita (`We first covered traits in the "Defining Shared Behavior with Traits" section in Chapter 10, but we didn’t discuss the more advanced details`). Kini (`Now that you know more about Rust, we can get into the nitty-gritty`).

<!-- Old headings. Do not remove or links may break. -->

<a id="specifying-placeholder-types-in-trait-definitions-with-associated-types"></a>
<a id="associated-types"></a>

### Mendefinisikan Traits Ditemani Atribut *Associated Types*

Tipe (`Associated types connect a type placeholder with a trait such that the trait method definitions can use these placeholder types in their signatures`). Pengembang (`The implementor of a trait will specify the concrete type to be used instead of the placeholder type for the particular implementation`). Alhasil (`That way, we can define a trait that uses some types without needing to know exactly what those types are until the trait is implemented`).

Kami (`We’ve described most of the advanced features in this chapter as being rarely needed`). Komponen (`Associated types are somewhere in the middle: They’re used more rarely than features explained in the rest of the book but more commonly than many of the other features discussed in this chapter`).

Misal (`One example of a trait with an associated type is the Iterator trait that the standard library provides`). Rupa (`The associated type is named Item and stands in for the type of the values the type implementing the Iterator trait is iterating over`). Deklarasi (`The definition of the Iterator trait is as shown in Listing 20-13`).

<Listing number="20-13" caption="Bentuk (`The definition of the Iterator trait that has an associated type Item`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-13/src/lib.rs}}
```

</Listing>

Pangkalan (`The type Item is a placeholder, and the next method’s definition shows that it will return values of type Option<Self::Item>`). Koder (`Implementors of the Iterator trait will specify the concrete type for Item, and the next method will return an Option containing a value of that concrete type`).

Tipe (`Associated types might seem like a similar concept to generics, in that the latter allow us to define a function without specifying what types it can handle`). Guna (`To examine the difference between the two concepts, we’ll look at an implementation of the Iterator trait on a type named Counter that specifies the Item type is u32`):

<Listing file-name="src/lib.rs">

```rust,ignore
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-22-iterator-on-counter/src/lib.rs:ch19}}
```

</Listing>

Sintaks (`This syntax seems comparable to that of generics`). Lantas (`So, why not just define the Iterator trait with generics, as shown in Listing 20-14?`)

<Listing number="20-14" caption="Sebidang (`A hypothetical definition of the Iterator trait using generics`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-14/src/lib.rs}}
```

</Listing>

Pembeda (`The difference is that when using generics, as in Listing 20-14, we must annotate the types in each implementation; because we can also implement Iterator<String> for Counter or any other type, we could have multiple implementations of Iterator for Counter`). Secara (`In other words, when a trait has a generic parameter, it can be implemented for a type multiple times, changing the concrete types of the generic type parameters each time`). Tatkala (`When we use the next method on Counter, we would have to provide type annotations to indicate which implementation of Iterator we want to use`).

Bersama (`With associated types, we don’t need to annotate types, because we can’t implement a trait on a type multiple times`). Di (`In Listing 20-13 with the definition that uses associated types, we can choose what the type of Item will be only once because there can be only one impl Iterator for Counter`). Koder (`We don’t have to specify that we want an iterator of u32 values everywhere we call next on Counter`).

Tipe (`Associated types also become part of the trait’s contract: Implementors of the trait must provide a type to stand in for the associated type placeholder`). Komponen (`Associated types often have a name that describes how the type will be used, and documenting the associated type in the API documentation is a good practice`).

<!-- Old headings. Do not remove or links may break. -->

<a id="default-generic-type-parameters-and-operator-overloading"></a>

### Mendayagunakan Fitur Parameter Generik Tipe Dasar Serta *Operator Overloading*

Kala (`When we use generic type parameters, we can specify a default concrete type for the generic type`). Ini (`This eliminates the need for implementors of the trait to specify a concrete type if the default type works`). Programer (`You specify a default type when declaring a generic type with the <PlaceholderType=ConcreteType> syntax`).

Satu (`A great example of a situation where this technique is useful is with operator overloading, in which you customize the behavior of an operator (such as +) in particular situations`).

Alat (`Rust doesn’t allow you to create your own operators or overload arbitrary operators`). Kendati (`But you can overload the operations and corresponding traits listed in std::ops by implementing the traits associated with the operator`). Umpamanya (`For example, in Listing 20-15, we overload the + operator to add two Point instances together`). Kita (`We do this by implementing the Add trait on a Point struct`).

<Listing number="20-15" file-name="src/main.rs" caption="Mendayagunakan (`Implementing the Add trait to overload the + operator for Point instances`)">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-15/src/main.rs}}
```

</Listing>

Fungsi (`The add method adds the x values of two Point instances and the y values of two Point instances to create a new Point`). Komponen (`The Add trait has an associated type named Output that determines the type returned from the add method`).

Bawaannya (`The default generic type in this code is within the Add trait`). Ini (`Here is its definition`):

```rust
trait Add<Rhs=Self> {
    type Output;

    fn add(self, rhs: Rhs) -> Self::Output;
}
```

Skrip (`This code should look generally familiar: a trait with one method and an associated type`). Pangkalan (`The new part is Rhs=Self: This syntax is called default type parameters`). Tipe (`The Rhs generic type parameter (short for “right-hand side”) defines the type of the rhs parameter in the add method`). Andaikata (`If we don’t specify a concrete type for Rhs when we implement the Add trait, the type of Rhs will default to Self, which will be the type we’re implementing Add on`).

Waktu (`When we implemented Add for Point, we used the default for Rhs because we wanted to add two Point instances`). Ayo (`Let’s look at an example of implementing the Add trait where we want to customize the Rhs type rather than using the default`).

Kami (`We have two structs, Millimeters and Meters, holding values in different units`). Pangkalan (`This thin wrapping of an existing type in another struct is known as the newtype pattern, which we describe in more detail in the "Implementing External Traits with the Newtype Pattern" section`). Niat (`We want to add values in millimeters to values in meters and have the implementation of Add do the conversion correctly`). Koder (`We can implement Add for Millimeters with Meters as the Rhs, as shown in Listing 20-16`).

<Listing number="20-16" file-name="src/lib.rs" caption="Mempraktekkan (`Implementing the Add trait on Millimeters to add Millimeters and Meters`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-16/src/lib.rs}}
```

</Listing>

Guna (`To add Millimeters and Meters, we specify impl Add<Meters> to set the value of the Rhs type parameter instead of using the default of Self`).

Anda (`You’ll use default type parameters in two main ways`):

1. Demi (`To extend a type without breaking existing code`)
2. Untuk (`To allow customization in specific cases most users won’t need`)

Pangkalan (`The standard library’s Add trait is an example of the second purpose: Usually, you’ll add two like types, but the Add trait provides the ability to customize beyond that`). Penggunaan (`Using a default type parameter in the Add trait definition means you don’t have to specify the extra parameter most of the time`). Secara (`In other words, a bit of implementation boilerplate isn’t needed, making it easier to use the trait`).

Tujuan (`The first purpose is similar to the second but in reverse: If you want to add a type parameter to an existing trait, you can give it a default to allow extension of the functionality of the trait without breaking the existing implementation code`).

<!-- Old headings. Do not remove or links may break. -->

<a id="fully-qualified-syntax-for-disambiguation-calling-methods-with-the-same-name"></a>
<a id="disambiguating-between-methods-with-the-same-name"></a>

### Menyatukan Rupa Pemanggilan Fungsi Berlabel Mirip Pakai `Fully Qualified Syntax` (Disambiguating Between Identically Named Methods)

Tiada (`Nothing in Rust prevents a trait from having a method with the same name as another trait’s method, nor does Rust prevent you from implementing both traits on one type`). Juga (`It’s also possible to implement a method directly on the type with the same name as methods from traits`).

Sewaktu (`When calling methods with the same name, you’ll need to tell Rust which one you want to use`). Tilik (`Consider the code in Listing 20-17 where we’ve defined two traits, Pilot and Wizard, that both have a method called fly`). Lantas (`We then implement both traits on a type Human that already has a method named fly implemented on it`). Tiap (`Each fly method does something different`).

<Listing number="20-17" file-name="src/main.rs" caption="Bentuk (`Two traits are defined to have a fly method and are implemented on the Human type, and a fly method is implemented on Human directly.`)">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-17/src/main.rs:here}}
```

</Listing>

Saat (`When we call fly on an instance of Human, the compiler defaults to calling the method that is directly implemented on the type, as shown in Listing 20-18`).

<Listing number="20-18" file-name="src/main.rs" caption="Mengeksekusi (`Calling fly on an instance of Human`)">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-18/src/main.rs:here}}
```

</Listing>

Skrip (`Running this code will print *waving arms furiously*, showing that Rust called the fly method implemented on Human directly`).

Guna (`To call the fly methods from either the Pilot trait or the Wizard trait, we need to use more explicit syntax to specify which fly method we mean`). Tilik (`Listing 20-19 demonstrates this syntax`).

<Listing number="20-19" file-name="src/main.rs" caption="Menspesifikasikan (`Specifying which trait’s fly method we want to call`)">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-19/src/main.rs:here}}
```

</Listing>

Atribut (`Specifying the trait name before the method name clarifies to Rust which implementation of fly we want to call`). Kami (`We could also write Human::fly(&person), which is equivalent to the person.fly() that we used in Listing 20-19, but this is a bit longer to write if we don’t need to disambiguate`).

Hasil (`Running this code prints the following`):

```console
{{#include ../listings/ch20-advanced-features/listing-20-19/output.txt}}
```

Lantaran (`Because the fly method takes a self parameter, if we had two types that both implement one trait, Rust could figure out which implementation of a trait to use based on the type of self`).

Namun (`However, associated functions that are not methods don’t have a self parameter`). Manakala (`When there are multiple types or traits that define non-method functions with the same function name, Rust doesn’t always know which type you mean unless you use fully qualified syntax`). Misalnya (`For example, in Listing 20-20, we create a trait for an animal shelter that wants to name all baby dogs Spot`). Kami (`We make an Animal trait with an associated non-method function baby_name`). Komponen (`The Animal trait is implemented for the struct Dog, on which we also provide an associated non-method function baby_name directly`).

<Listing number="20-20" file-name="src/main.rs" caption="Sebidang (`A trait with an associated function and a type with an associated function of the same name that also implements the trait`)">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-20/src/main.rs}}
```

</Listing>

Koder (`We implement the code for naming all puppies Spot in the baby_name associated function that is defined on Dog`). Tipe (`The Dog type also implements the trait Animal, which describes characteristics that all animals have`). Anak (`Baby dogs are called puppies, and that is expressed in the implementation of the Animal trait on Dog in the baby_name function associated with the Animal trait`).

Pada (`In main, we call the Dog::baby_name function, which calls the associated function defined on Dog directly`). Skrip (`This code prints the following`):

```console
{{#include ../listings/ch20-advanced-features/listing-20-20/output.txt}}
```

Keluaran (`This output isn’t what we wanted`). Kami (`We want to call the baby_name function that is part of the Animal trait that we implemented on Dog so that the code prints A baby dog is called a puppy`). Taktik (`The technique of specifying the trait name that we used in Listing 20-19 doesn’t help here; if we change main to the code in Listing 20-21, we’ll get a compilation error`).

<Listing number="20-21" file-name="src/main.rs" caption="Mencoba (`Attempting to call the baby_name function from the Animal trait, but Rust doesn’t know which implementation to use`)">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-21/src/main.rs:here}}
```

</Listing>

Karena (`Because Animal::baby_name doesn’t have a self parameter, and there could be other types that implement the Animal trait, Rust can’t figure out which implementation of Animal::baby_name we want`). Koder (`We’ll get this compiler error`):

```console
{{#include ../listings/ch20-advanced-features/listing-20-21/output.txt}}
```

Demi (`To disambiguate and tell Rust that we want to use the implementation of Animal for Dog as opposed to the implementation of Animal for some other type, we need to use fully qualified syntax`). Tilik (`Listing 20-22 demonstrates how to use fully qualified syntax`).

<Listing number="20-22" file-name="src/main.rs" caption="Mendayagunakan (`Using fully qualified syntax to specify that we want to call the baby_name function from the Animal trait as implemented on Dog`)">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-22/src/main.rs:here}}
```

</Listing>

Kita (`We’re providing Rust with a type annotation within the angle brackets, which indicates we want to call the baby_name method from the Animal trait as implemented on Dog by saying that we want to treat the Dog type as an Animal for this function call`). Kode (`This code will now print what we want`):

```console
{{#include ../listings/ch20-advanced-features/listing-20-22/output.txt}}
```

Secara (`In general, fully qualified syntax is defined as follows`):

```rust,ignore
<Type as Trait>::function(receiver_if_method, next_arg, ...);
```

Bagi (`For associated functions that aren’t methods, there would not be a receiver: There would only be the list of other arguments`). Anda (`You could use fully qualified syntax everywhere that you call functions or methods`). Meski (`However, you’re allowed to omit any part of this syntax that Rust can figure out from other information in the program`). Koder (`You only need to use this more verbose syntax in cases where there are multiple implementations that use the same name and Rust needs help to identify which implementation you want to call`).

<!-- Old headings. Do not remove or links may break. -->

<a id="using-supertraits-to-require-one-traits-functionality-within-another-trait"></a>

### Menata Paramater Antar Ketergantungan Memanfaatkan Kemampuan *Supertraits* (Using Supertraits)

Kerapkali (`Sometimes you might write a trait definition that depends on another trait: For a type to implement the first trait, you want to require that type to also implement the second trait`). Pengguna (`You would do this so that your trait definition can make use of the associated items of the second trait`). Tipe (`The trait your trait definition is relying on is called a supertrait of your trait`).

Misalnya (`For example, let’s say we want to make an OutlinePrint trait with an outline_print method that will print a given value formatted so that it’s framed in asterisks`). Maksudnya (`That is, given a Point struct that implements the standard library trait Display to result in (x, y), when we call outline_print on a Point instance that has 1 for x and 3 for y, it should print the following`):

```text
**********
*        *
* (1, 3) *
*        *
**********
```

Di (`In the implementation of the outline_print method, we want to use the Display trait’s functionality`). Oleh (`Therefore, we need to specify that the OutlinePrint trait will work only for types that also implement Display and provide the functionality that OutlinePrint needs`). Koder (`We can do that in the trait definition by specifying OutlinePrint: Display`). Teknik (`This technique is similar to adding a trait bound to the trait`). Tilik (`Listing 20-23 shows an implementation of the OutlinePrint trait`).

<Listing number="20-23" file-name="src/main.rs" caption="Mendeklarasikan (`Implementing the OutlinePrint trait that requires the functionality from Display`)">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-23/src/main.rs:here}}
```

</Listing>

Lantaran (`Because we’ve specified that OutlinePrint requires the Display trait, we can use the to_string function that is automatically implemented for any type that implements Display`). Andai (`If we tried to use to_string without adding a colon and specifying the Display trait after the trait name, we’d get an error saying that no method named to_string was found for the type &Self in the current scope`).

Coba (`Let’s see what happens when we try to implement OutlinePrint on a type that doesn’t implement Display, such as the Point struct`):

<Listing file-name="src/main.rs">

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-02-impl-outlineprint-for-point/src/main.rs:here}}
```

</Listing>

Kami (`We get an error saying that Display is required but not implemented`):

```console
{{#include ../listings/ch20-advanced-features/no-listing-02-impl-outlineprint-for-point/output.txt}}
```

Solusi (`To fix this, we implement Display on Point and satisfy the constraint that OutlinePrint requires, like so`):

<Listing file-name="src/main.rs">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/no-listing-03-impl-display-for-point/src/main.rs:here}}
```

</Listing>

Lantas (`Then, implementing the OutlinePrint trait on Point will compile successfully, and we can call outline_print on a Point instance to display it within an outline of asterisks`).

<!-- Old headings. Do not remove or links may break. -->

<a id="using-the-newtype-pattern-to-implement-external-traits-on-external-types"></a>
<a id="using-the-newtype-pattern-to-implement-external-traits"></a>

### Menata Implementasi Atribut *External Traits* Lewat Pola / Pattern Bernama *Newtype*

Pada (`In the "Implementing a Trait on a Type" section in Chapter 10, we mentioned the orphan rule that states we’re only allowed to implement a trait on a type if either the trait or the type, or both, are local to our crate`). Ini (`It’s possible to get around this restriction using the newtype pattern, which involves creating a new type in a tuple struct`). Penjelasan (`(We covered tuple structs in the "Creating Different Types with Tuple Structs" section in Chapter 5.)`) Komponen (`The tuple struct will have one field and be a thin wrapper around the type for which we want to implement a trait`). Lantas (`Then, the wrapper type is local to our crate, and we can implement the trait on the wrapper`). Istilah (`Newtype is a term that originates from the Haskell programming language`). Tiada (`There is no runtime performance penalty for using this pattern, and the wrapper type is elided at compile time`).

Misalnya (`As an example, let’s say we want to implement Display on Vec<T>, which the orphan rule prevents us from doing directly because the Display trait and the Vec<T> type are defined outside our crate`). Kita (`We can make a Wrapper struct that holds an instance of Vec<T>; then, we can implement Display on Wrapper and use the Vec<T> value, as shown in Listing 20-24`).

<Listing number="20-24" file-name="src/main.rs" caption="Meretas (`Creating a Wrapper type around Vec<String> to implement Display`)">

```rust
{{#rustdoc_include ../listings/ch20-advanced-features/listing-20-24/src/main.rs}}
```

</Listing>

Bagian (`The implementation of Display uses self.0 to access the inner Vec<T> because Wrapper is a tuple struct and Vec<T> is the item at index 0 in the tuple`). Lantas (`Then, we can use the functionality of the Display trait on Wrapper`).

Kelemahan (`The downside of using this technique is that Wrapper is a new type, so it doesn’t have the methods of the value it’s holding`). Kami (`We would have to implement all the methods of Vec<T> directly on Wrapper such that the methods delegate to self.0, which would allow us to treat Wrapper exactly like a Vec<T>`). Andai (`If we wanted the new type to have every method the inner type has, implementing the Deref trait on the Wrapper to return the inner type would be a solution (we discussed implementing the Deref trait in the "Treating Smart Pointers Like Regular References" section in Chapter 15)`). Jika (`If we didn’t want the Wrapper type to have all the methods of the inner type—for example, to restrict the Wrapper type’s behavior—we would have to implement just the methods we do want manually`).

Sistem (`This newtype pattern is also useful even when traits are not involved`). Mari (`Let’s switch focus and look at some advanced ways to interact with Rust’s type system`).

[newtype]: ch20-02-advanced-traits.html#implementing-external-traits-with-the-newtype-pattern
[implementing-a-trait-on-a-type]: ch10-02-traits.html#implementing-a-trait-on-a-type
[traits]: ch10-02-traits.html
[smart-pointer-deref]: ch15-02-deref.html#treating-smart-pointers-like-regular-references
[tuple-structs]: ch05-01-defining-structs.html#creating-different-types-with-tuple-structs

{{#quiz quizzes/ch19-03-advanced-traits.toml}}

