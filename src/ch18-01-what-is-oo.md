## Karakteristik Bahasa OOP (Characteristics of Object-Oriented Languages)

Ternyata (_There is no consensus in the programming community about what features a language must have to be considered object oriented_). Bahasa Rust dikonsepsikan menyerap inspirasi pangkalan dan model fungsional di balik banyak (_programming paradigms, including OOP_). Umpamanya (_we explored the features that came from functional programming in Chapter 13_). Dianggap (_Arguably, OOP languages share certain common characteristics—namely, objects, encapsulation, and inheritance_). Ayo (`Let’s look at what each of those characteristics means and whether Rust supports it`).

### Konsep Objek Mewadahi Tipe Data Serta Perilakunya (Objects Contain Data and Behavior)

Pangkalan referensi dari (_The book Design Patterns: Elements of Reusable Object-Oriented Software by Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides (Addison-Wesley, 1994), colloquially referred to as The Gang of Four book, is a catalog of object-oriented design patterns_). Pengklasifikasiannya (`It defines OOP in this way`):

> Bentuk (Object-oriented programs are made up of objects). Ciri (_An **object** packages both data and the procedures that operate on that data_). Operasi (_The procedures are typically called **methods** or **operations**_).

Berbekal parameter tersebut, Rust pun diakui sah bergaya (object oriented). Tipe (`Structs and enums have data, and impl blocks provide methods on structs and enums`). Sekalipun entitas tipe struct dan enum ber-method tidak dinamai dengan panggilan *objek* (_Even though structs and enums with methods aren’t called objects, they provide the same functionality, according to the Gang of Four’s definition of objects_).

### Enkapsulasi Menutup Akses Ke Skrip Detail Implementasi (Encapsulation That Hides Implementation Details)

Rupa (Another aspect commonly associated with OOP is the idea of _encapsulation_, which means that the implementation details of an object aren’t accessible to code using that object). Karena itu, (_Therefore, the only way to interact with an object is through its public API; code using the object shouldn’t be able to reach into the object’s internals and change data or behavior directly_). Sifat (_This enables the programmer to change and refactor an object’s internals without needing to change the code that uses the object_).

Koder (We discussed how to control encapsulation in Chapter 7). Mendasarkan (`We can use the pub keyword to decide which modules, types, functions, and methods in our code should be public, and by default everything else is private`). Umpama (_For example, we can define a struct AveragedCollection that has a field containing a vector of i32 values_). Tipe (The struct can also have a field that contains the average of the values in the vector, meaning the average doesn’t have to be computed on demand whenever anyone needs it). Atau (`In other words, AveragedCollection will cache the calculated average for us`). Tilik (Listing 18-1 has the definition of the `AveragedCollection` struct).

<Listing number="18-1" file-name="src/lib.rs" caption="Mendeklarasikan (`An AveragedCollection struct that maintains a list of integers and the average of the items in the collection`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-01/src/lib.rs}}
```

</Listing>

Tipe (`The struct is marked pub so that other code can use it, but the fields within the struct remain private`). Pada (`This is important in this case because we want to ensure that whenever a value is added or removed from the list, the average is also updated`). Koder (`We do this by implementing add, remove, and average methods on the struct, as shown in Listing 18-2`).

<Listing number="18-2" file-name="src/lib.rs" caption="Pen-tipean (`Implementations of the public methods add, remove, and average on AveragedCollection`)">

```rust,noplayground
{{#rustdoc_include ../listings/ch18-oop/listing-18-02/src/lib.rs:here}}
```

</Listing>

Komponen (`The public methods add, remove, and average are the only ways to access or modify data in an instance of AveragedCollection`). Manakala (`When an item is added to list using the add method or removed using the remove method, the implementations of each call the private update_average method that handles updating the average field as well`).

Kami (`We leave the list and average fields private so that there is no way for external code to add or remove items to or from the list field directly; otherwise, the average field might become out of sync when the list changes`). Rupa (`The average method returns the value in the average field, allowing external code to read the average but not modify it`).

Karena (Because we’ve encapsulated the implementation details of the struct `AveragedCollection`, we can easily change aspects, such as the data structure, in the future). Misal (`For instance, we could use a HashSet<i32> instead of a Vec<i32> for the list field`). Asalkan (As long as the signatures of the `add`, `remove`, and `average` public methods stayed the same, code using `AveragedCollection` wouldn’t need to change). Andai (`If we made list public instead, this wouldn’t necessarily be the case: HashSet<i32> and Vec<i32> have different methods for adding and removing items, so the external code would likely have to change if it were modifying list directly`).

Bila (`If encapsulation is a required aspect for a language to be considered object oriented, then Rust meets that requirement`). Tipe (`The option to use pub or not for different parts of code enables encapsulation of implementation details`).

### Penerapan _Inheritance_ Mengambil Posisi Sebagai Sistem Berbagai Skrip dan Sebagai Tipe (Inheritance as a Type System and as Code Sharing)

Tipe (`Inheritance is a mechanism whereby an object can inherit elements from another object’s definition, thus gaining the parent object’s data and behavior without you having to define them again`).

Jikalau (`If a language must have inheritance to be object oriented, then Rust is not such a language`). Absennya (`There is no way to define a struct that inherits the parent struct’s fields and method implementations without using a macro`).

Meski (`However, if you’re used to having inheritance in your programming toolbox, you can use other solutions in Rust, depending on your reason for reaching for inheritance in the first place`).

Koder (`You would choose inheritance for two main reasons`). Mulanya (`One is for reuse of code: You can implement particular behavior for one type, and inheritance enables you to reuse that implementation for a different type`). Anda (`You can do this in a limited way in Rust code using default trait method implementations, which you saw in Listing 10-14 when we added a default implementation of the summarize method on the Summary trait`). Tiap (`Any type implementing the Summary trait would have the summarize method available on it without any further code`). Ini (`This is similar to a parent class having an implementation of a method and an inheriting child class also having the implementation of the method`). Kita (`We can also override the default implementation of the summarize method when we implement the Summary trait, which is similar to a child class overriding the implementation of a method inherited from a parent class`).

Kedua (`The other reason to use inheritance relates to the type system: to enable a child type to be used in the same places as the parent type`). Sebutan (`This is also called polymorphism, which means that you can substitute multiple objects for each other at runtime if they share certain characteristics`).

> ### Polimorfisme (Polymorphism)
>
> Banyak (`To many people, polymorphism is synonymous with inheritance`). Tapi (`But it’s actually a more general concept that refers to code that can work with data of multiple types`). Pada (`For inheritance, those types are generally subclasses`).
>
> Gantinya (`Rust instead uses generics to abstract over different possible types and trait bounds to impose constraints on what those types must provide`). Di (`This is sometimes called bounded parametric polymorphism`).

Alat (`Rust has chosen a different set of trade-offs by not offering inheritance`). Pada (`Inheritance is often at risk of sharing more code than necessary`). Rupa (`Subclasses shouldn’t always share all characteristics of their parent class but will do so with inheritance`). Ini (`This can make a program’s design less flexible`). Ia (`It also introduces the possibility of calling methods on subclasses that don’t make sense or that cause errors because the methods don’t apply to the subclass`). Tambahan (`In addition, some languages will only allow single inheritance (meaning a subclass can only inherit from one class), further restricting the flexibility of a program’s design`).

Oleh (`For these reasons, Rust takes the different approach of using trait objects instead of inheritance to achieve polymorphism at runtime`). Ayo (`Let’s look at how trait objects work`).

{{#quiz quizzes/ch17-01-what-is-oo.toml}}

