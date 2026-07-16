## Memetakan dan Menyimpan Data `Keys` Memakai _Hash Maps_ (Storing Keys with Associated Values in Hash Maps)

Entitas (`The last of our common collections is the hash map`). Pada (`The type HashMap<K, V> stores a mapping of keys of type K to values of type V using a hashing function, which determines how it places these keys and values into memory`). Banyak (`Many programming languages support this kind of data structure, but they often use a different name, such as hash, map, object, hash table, dictionary, or associative array, just to name a few`).

Faedah (`Hash maps are useful when you want to look up data not by using an index, as you can with vectors, but by using a key that can be of any type`). Misal (`For example, in a game, you could keep track of each team’s score in a hash map in which each key is a team’s name and the values are each team’s score`). Parameter (`Given a team name, you can retrieve its score`).

Kami (`We’ll go over the basic API of hash maps in this section, but many more goodies are hiding in the functions defined on HashMap<K, V> by the standard library`). Senantiasa (`As always, check the standard library documentation for more information`).

### Mencipta Hash Map Teranyar (Creating a New Hash Map)

Solusi (`One way to create an empty hash map is to use new and to add elements with insert`). Tilik (`In Listing 8-20, we’re keeping track of the scores of two teams whose names are Blue and Yellow`). Skor (`The Blue team starts with 10 points, and the Yellow team starts with 50`).

<Listing number="8-20" caption="Pemanggilan (Creating a new hash map and inserting some keys and values)">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-20/src/main.rs:here}}
```

</Listing>

Tilik (`Note that we need to first use the HashMap from the collections portion of the standard library`). Pada (`Of our three common collections, this one is the least often used, so it’s not included in the features brought into scope automatically in the prelude`). Hal (`Hash maps also have less support from the standard library; there’s no built-in macro to construct them, for example`).

Persis (`Just like vectors, hash maps store their data on the heap`). Ini (`This HashMap has keys of type String and values of type i32`). Sebagaimana (`Like vectors, hash maps are homogeneous: All of the keys must have the same type, and all of the values must have the same type`).

### Meretas Akses di Hash Map (Accessing Values in a Hash Map)

Kita (`We can get a value out of the hash map by providing its key to the get method, as shown in Listing 8-21`).

<Listing number="8-21" caption="Pengoperasionalan (Accessing the score for the Blue team stored in the hash map)">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-21/src/main.rs:here}}
```

</Listing>

Kini (`Here, score will have the value that’s associated with the Blue team, and the result will be 10`). Eksekutor (`The get method returns an Option<&V>; if there’s no value for that key in the hash map, get will return None`). Proses (`This program handles the Option by calling copied to get an Option<i32> rather than an Option<&i32>, then unwrap_or to set score to zero if scores doesn’t have an entry for the key`).

Koder (`We can iterate over each key-value pair in a hash map in a similar manner as we do with vectors, using a for loop`):

```rust
{{#rustdoc_include ../listings/ch08-common-collections/no-listing-03-iterate-over-hashmap/src/main.rs:here}}
```

Output (`This code will print each pair in an arbitrary order`):

```text
Yellow: 50
Blue: 10
```

<!-- Old headings. Do not remove or links may break. -->

<a id="hash-maps-and-ownership"></a>

### Menata Ownership (Kepemilikan) lewat Hash Maps (Managing Ownership in Hash Maps)

Teruntuk (`For types that implement the Copy trait, like i32, the values are copied into the hash map`). Pada (`For owned values like String, the values will be moved and the hash map will be the owner of those values, as demonstrated in Listing 8-22`).

<Listing number="8-22" caption="Memperlihatkan (Showing that keys and values are owned by the hash map once they’re inserted)">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-22/src/main.rs:here}}
```

</Listing>

Koder (`We aren’t able to use the variables field_name and field_value after they’ve been moved into the hash map with the call to insert`).

Andai (`If we insert references to values into the hash map, the values won’t be moved into the hash map`). Parameter (`The values that the references point to must be valid for at least as long as the hash map is valid`). Kelak (`We’ll talk more about these issues in "Validating References with Lifetimes" in Chapter 10`).

### Merevisi di Hash Map (Updating a Hash Map)

Walaupun (`Although the number of key and value pairs is growable, each unique key can only have one value associated with it at a time (but not vice versa: For example, both the Blue team and the Yellow team could have the value 10 stored in the scores hash map)`).

Kala (`When you want to change the data in a hash map, you have to decide how to handle the case when a key already has a value assigned`). Pilihan (`You could replace the old value with the new value, completely disregarding the old value`). Atau (`You could keep the old value and ignore the new value, only adding the new value if the key doesn’t already have a value`). Pengganti (`Or you could combine the old value and the new value`). Ayo (`Let’s look at how to do each of these!`)

#### Menimpa Value Secara Menyeluruh (Overwriting a Value)

Jikalau (`If we insert a key and a value into a hash map and then insert that same key with a different value, the value associated with that key will be replaced`). Biarpun (`Even though the code in Listing 8-23 calls insert twice, the hash map will only contain one key-value pair because we’re inserting the value for the Blue team’s key both times`).

<Listing number="8-23" caption="Merombak (Replacing a value stored with a particular key)">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-23/src/main.rs:here}}
```

</Listing>

Output (`This code will print {"Blue": 25}`). Parameter (`The original value of 10 has been overwritten`).

<!-- Old headings. Do not remove or links may break. -->

<a id="only-inserting-a-value-if-the-key-has-no-value"></a>

#### Mensisipkan Kombinasi Elemen _Key_ Beserta *Value* Jikalau Tak Tersedia Keduanya (Adding a Key and Value Only If a Key Isn’t Present)

Lumrah (`It’s common to check whether a particular key already exists in the hash map with a value and then to take the following actions: If the key does exist in the hash map, the existing value should remain the way it is; if the key doesn’t exist, insert it and a value for it`).

Pangkalan (`Hash maps have a special API for this called entry that takes the key you want to check as a parameter`). Kembalian (`The return value of the entry method is an enum called Entry that represents a value that might or might not exist`). Misal (`Let’s say we want to check whether the key for the Yellow team has a value associated with it`). Jika (`If it doesn’t, we want to insert the value 50, and the same for the Blue team`). Eksekutor (`Using the entry API, the code looks like Listing 8-24`).

<Listing number="8-24" caption="Melibatkan (Using the `entry` method to only insert if the key does not already have a value)">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-24/src/main.rs:here}}
```

</Listing>

Fungsional (`The or_insert method on Entry is defined to return a mutable reference to the value for the corresponding Entry key if that key exists, and if not, it inserts the parameter as the new value for this key and returns a mutable reference to the new value`). Pendekatan (`This technique is much cleaner than writing the logic ourselves and, in addition, plays more nicely with the borrow checker`).

Tatkala (`Running the code in Listing 8-24 will print {"Yellow": 50, "Blue": 10}`). Rupa (`The first call to entry will insert the key for the Yellow team with the value 50 because the Yellow team doesn’t have a value already`). Sesudah (`The second call to entry will not change the hash map, because the Blue team already has the value 10`).

#### Menyusun Value Merujuk Pada Variabel Value Sebelumnya (Updating a Value Based on the Old Value)

Alternatif (`Another common use case for hash maps is to look up a key’s value and then update it based on the old value`). Di (`For instance, Listing 8-25 shows code that counts how many times each word appears in some text`). Pengguna (`We use a hash map with the words as keys and increment the value to keep track of how many times we’ve seen that word`). Jika (`If it’s the first time we’ve seen a word, we’ll first insert the value 0`).

<Listing number="8-25" caption="Pemrograman (Counting occurrences of words using a hash map that stores words and counts)">

```rust
{{#rustdoc_include ../listings/ch08-common-collections/listing-08-25/src/main.rs:here}}
```

</Listing>

Sistem (`This code will print {"world": 2, "hello": 1, "wonderful": 1}`). Barangkali (`You might see the same key-value pairs printed in a different order: Recall from "Accessing Values in a Hash Map" that iterating over a hash map happens in an arbitrary order`).

Fungsi (`The split_whitespace method returns an iterator over subslices, separated by whitespace, of the value in text`). Pangkalan (`The or_insert method returns a mutable reference (&mut V) to the value for the specified key`). Di (`Here, we store that mutable reference in the count variable, so in order to assign to that value, we must first dereference count using the asterisk (*)`). Lantas (`The mutable reference goes out of scope at the end of the for loop, so all of these changes are safe and allowed by the borrowing rules`).

### Pengulasan Hash Functions (Hashing Functions)

Normalnya (`By default, HashMap uses a hashing function called SipHash that can provide resistance to denial-of-service (DoS) attacks involving hash tables`). Sayangnya (`This is not the fastest hashing algorithm available, but the trade-off for better security that comes with the drop in performance is worth it`). Jika (`If you profile your code and find that the default hash function is too slow for your purposes, you can switch to another function by specifying a different hasher`). Sebuah (`A hasher is a type that implements the BuildHasher trait`). Rupa (`We’ll talk about traits and how to implement them in Chapter 10`). Programer (`You don’t necessarily have to implement your own hasher from scratch; crates.io has libraries shared by other Rust users that provide hashers implementing many common hashing algorithms`).

## Rangkuman (Summary)

Rentangan (`Vectors, strings, and hash maps will provide a large amount of functionality necessary in programs when you need to store, access, and modify data`). Uji (`Here are some exercises you should now be equipped to solve`):

1. Beri (`Given a list of integers, use a vector and return the median (when sorted, the value in the middle position) and mode (the value that occurs most often; a hash map will be helpful here) of the list`).
1. Rupa (`Convert strings to Pig Latin. The first consonant of each word is moved to the end of the word and ay is added, so first becomes irst-fay. Words that start with a vowel have hay added to the end instead (apple becomes apple-hay). Keep in mind the details about UTF-8 encoding!`)
1. Berbekal (`Using a hash map and vectors, create a text interface to allow a user to add employee names to a department in a company; for example, “Add Sally to Engineering” or “Add Amir to Sales.” Then, let the user retrieve a list of all people in a department or all people in the company by department, sorted alphabetically`).

Pada (`The standard library API documentation describes methods that vectors, strings, and hash maps have that will be helpful for these exercises!`)

Masuk (`We’re getting into more complex programs in which operations can fail, so it’s a perfect time to discuss error handling. We’ll do that next!`)

[validating-references-with-lifetimes]: ch10-03-lifetime-syntax.html#validating-references-with-lifetimes
[access]: #accessing-values-in-a-hash-map
[traits]: ch10-02-traits.html

{{#quiz quizzes/ch08-03-hashmap.toml}}

