<!-- Old headings. Do not remove or links may break. -->

<a id="the-match-control-flow-operator"></a>

## Konstruk Alur Kontrol `match` (The match Control Flow Construct)

Rust sangat (Rust has an extremely powerful control flow construct called `match` that allows you to compare a value against a series of patterns and then execute code based on which pattern matches). Pola (`Patterns can be made up of literal values, variable names, wildcards, and many other things; Chapter 19 covers all the different kinds of patterns and what they do`). Kehebatan (`The power of match comes from the expressiveness of the patterns and the fact that the compiler confirms that all possible cases are handled`).

Pikirkan (_Think of a `match` expression as being like a coin-sorting machine: Coins slide down a track with variously sized holes along it, and each coin falls through the first hole it encounters that it fits into_). Rupa (In the same way, values go through each pattern in a `match`, and at the first pattern the value “fits,” the value falls into the associated code block to be used during execution).

Ngomong-ngomong (Speaking of coins, let’s use them as an example using `match`!) Kami (We can write a function that takes an unknown US coin and, in a similar way as the counting machine, determines which coin it is and returns its value in cents, as shown in Listing 6-3).

<Listing number="6-3" caption="Bentuk `enum` (An enum and a `match` expression that has the variants of the enum as its patterns)">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-03/src/main.rs:here}}
```

</Listing>

Jelajahi (Let’s break down the `match` in the `value_in_cents` function). Awalan (_First, we list the `match` keyword followed by an expression, which in this case is the value `coin`_). Ini (_This seems very similar to a conditional expression used with `if`, but there’s a big difference: With `if`, the condition needs to evaluate to a Boolean value, but here it can be any type_). Pada (The type of `coin` in this example is the `Coin` enum that we defined on the first line).

Lantas (_Next are the `match` arms_). Lengan (_An arm has two parts: a pattern and some code_). Bagian (_The first arm here has a pattern that is the value `Coin::Penny` and then the `=>` operator that separates the pattern and the code to run_). Rupa (The code in this case is just the value `1`). Elemen (Each arm is separated from the next with a comma).

Sewaktu (`When the match expression executes, it compares the resultant value against the pattern of each arm, in order`). Manakala (`If a pattern matches the value, the code associated with that pattern is executed`). Tak (`If that pattern doesn’t match the value, execution continues to the next arm, much as in a coin-sorting machine`). Bisa (We can have as many arms as we need: In Listing 6-3, our `match` has four arms).

Koding (The code associated with each arm is an expression, and the resultant value of the expression in the matching arm is the value that gets returned for the entire `match` expression).

Tak (_We don’t typically use curly brackets if the match arm code is short, as it is in Listing 6-3 where each arm just returns a value_). Apabila (_If you want to run multiple lines of code in a match arm, you must use curly brackets, and the comma following the arm is then optional_). Tilik (`For example, the following code prints “Lucky penny!” every time the method is called with a Coin::Penny, but it still returns the last value of the block, 1`):

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-08-match-arm-multiple-lines/src/main.rs:here}}
```

### Pola yang Berikatan dengan Nilai (Patterns That Bind to Values)

Keampuhan (_Another useful feature of match arms is that they can bind to the parts of the values that match the pattern_). Dari (This is how we can extract values out of enum variants).

Misal (`As an example, let’s change one of our enum variants to hold data inside it`). Sedari (From 1999 through 2008, the United States minted quarters with different designs for each of the 50 states on one side). Nihil (`No other coins got state designs, so only quarters have this extra value`). Meretas (`We can add this information to our enum by changing the Quarter variant to include a UsState value stored inside it, which we’ve done in Listing 6-4`).

<Listing number="6-4" caption="Nilai (A `Coin` enum in which the `Quarter` variant also holds a `UsState` value)">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-04/src/main.rs:here}}
```

</Listing>

Khayal (Let’s imagine that a friend is trying to collect all 50 state quarters). Selagi (_While we sort our loose change by coin type, we’ll also call out the name of the state associated with each quarter so that if it’s one our friend doesn’t have, they can add it to their collection_).

Rentangan (_In the match expression for this code, we add a variable called `state` to the pattern that matches values of the variant `Coin::Quarter`_). Ketika (_When a `Coin::Quarter` matches, the `state` variable will bind to the value of that quarter’s state_). Memanfaatkan (_Then, we can use `state` in the code for that arm, like so_):

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-09-variable-in-pattern/src/main.rs:here}}
```

Seumpamanya (_If we were to call `value_in_cents(Coin::Quarter(UsState::Alaska))`, `coin` would be `Coin::Quarter(UsState::Alaska)`_). Pada (When we compare that value with each of the match arms, none of them match until we reach `Coin::Quarter(state)`). Keadaan (At that point, the binding for `state` will be the value `UsState::Alaska`). Lantas (`We can then use that binding in the println! expression, thus getting the inner state value out of the Coin enum variant for Quarter`).

<!-- Old headings. Do not remove or links may break. -->

<a id="matching-with-optiont"></a>

### Pola `match` Terhadap Tipe `Option<T>` (The Option match Pattern)

Terkait (`In the previous section, we wanted to get the inner T value out of the Some case when using Option<T>; we can also handle Option<T> using match, as we did with the Coin enum!`). Mengkomparasi (`Instead of comparing coins, we’ll compare the variants of Option<T>, but the way the match expression works remains the same`).

Anggap (Let’s say we want to write a function that takes an `Option<i32>` and, if there’s a value inside, adds 1 to that value). Tanpa (If there isn’t a value inside, the function should return the `None` value and not attempt to perform any operations).

Gampang (_This function is very easy to write, thanks to `match`, and will look like Listing 6-5_).

<Listing number="6-5" caption="Pembuatan (A function that uses a `match` expression on an `Option<i32>`)">

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:here}}
```

</Listing>

Jelajah (`Let’s examine the first execution of plus_one in more detail`). Sesuai (When we call `plus_one(five)`, the variable `x` in the body of `plus_one` will have the value `Some(5)`). Komparasi (We then compare that against each match arm):

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:first_arm}}
```

Pangkalan (`The Some(5) value doesn’t match the pattern None, so we continue to the next arm`):

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:second_arm}}
```

Cocok (Does `Some(5)` match `Some(i)`?) Jelas (It does!) Kita (We have the same variant). Pengikatan (The `i` binds to the value contained in `Some`, so `i` takes the value `5`). Di rentang (`The code in the match arm is then executed, so we add 1 to the value of i and create a new Some value with our total 6 inside`).

Bergeser (Now let’s consider the second call of `plus_one` in Listing 6-5, where `x` is `None`). Lengan (`We enter the match and compare to the first arm`):

```rust,ignore
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/listing-06-05/src/main.rs:first_arm}}
```

Pas (`It matches!`) Tidak (`There’s no value to add to, so the program stops and returns the None value on the right side of =>`). Oleh (_Because the first arm matched, no other arms are compared_).

Memadukan (`Combining match and enums is useful in many situations`). Rentang (_You’ll see this pattern a lot in Rust code: `match` against an enum, bind a variable to the data inside, and then execute code based on it_). Butuh (_It’s a bit tricky at first, but once you get used to it, you’ll wish you had it in all languages_). Sangat (`It’s consistently a user favorite`).

### Pencocokan Bersifat Komprehensif (Matches Are Exhaustive)

Ada (There’s one other aspect of `match` we need to discuss: The arms’ patterns must cover all possibilities). Komponen (`Consider this version of our plus_one function, which has a bug and won’t compile`):

```rust,ignore,does_not_compile
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-10-non-exhaustive-match/src/main.rs:here}}
```

Kelupaan (We didn’t handle the `None` case, so this code will cause a bug). Syukurnya (`Luckily, it’s a bug Rust knows how to catch`). Seandainya (If we try to compile this code, we’ll get this error):

```console
{{#include ../listings/ch06-enums-and-pattern-matching/no-listing-10-non-exhaustive-match/output.txt}}
```

Komputasi (`Rust knows that we didn’t cover every possible case and even knows which pattern we forgot!`). Ketentuan (Matches in Rust are _exhaustive_: We must exhaust every last possibility in order for the code to be valid). Signifikan (`Especially in the case of Option<T>, when Rust prevents us from forgetting to explicitly handle the None case, it protects us from assuming that we have a value when we might have null, thus making the billion-dollar mistake discussed earlier impossible`).

### Pola _Catch-All_ dan Tanda `_` (Catch-All Patterns and the `_` Placeholder)

Mendayagunakan (Using enums, we can also take special actions for a few particular values, but for all other values take one default action). Mengkhayal (Imagine we’re implementing a game where, if you roll a 3 on a dice roll, your player doesn’t move but instead gets a fancy new hat). Lantas (`If you roll a 7, your player loses a fancy hat`). Pemain (`For all other values, your player moves that number of spaces on the game board`). Bentuk (`Here’s a match that implements that logic, with the result of the dice roll hardcoded rather than a random value, and all other logic represented by functions without bodies because actually implementing them is out of scope for this example`):

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-15-binding-catchall/src/main.rs:here}}
```

Jajaran (For the first two arms, the patterns are the literal values `3` and `7`). Lengan (For the last arm that covers every other possible value, the pattern is the variable we’ve chosen to name `other`). Parameter (The code that runs for the `other` arm uses the variable by passing it to the `move_player` function).

Walau (_This code compiles, even though we haven’t listed all the possible values a `u8` can have, because the last pattern will match all values not specifically listed_). Rentang (This catch-all pattern meets the requirement that `match` must be exhaustive). Posisi (`Note that we have to put the catch-all arm last because the patterns are evaluated in order`). Letak (If we had put the catch-all arm earlier, the other arms would never run, so Rust will warn us if we add arms after a catch-all!)

Ada (Rust also has a pattern we can use when we want a catch-all but don’t want to _use_ the value in the catch-all pattern: `_` is a special pattern that matches any value and does not bind to that value). Rust (_This tells Rust we aren’t going to use the value, so Rust won’t warn us about an unused variable_).

Aturan (`Let’s change the rules of the game: Now, if you roll anything other than a 3 or a 7, you must roll again`). Wujud (`We no longer need to use the catch-all value, so we can change our code to use _ instead of the variable named other`):

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-16-underscore-catchall/src/main.rs:here}}
```

Komponen (_This example also meets the exhaustiveness requirement because we’re explicitly ignoring all other values in the last arm; we haven’t forgotten anything_).

Lantas (Finally, we’ll change the rules of the game one more time so that nothing else happens on your turn if you roll anything other than a 3 or a 7). Parameter (`We can express that by using the unit value (the empty tuple type we mentioned in "The Tuple Type" section) as the code that goes with the _ arm`):

```rust
{{#rustdoc_include ../listings/ch06-enums-and-pattern-matching/no-listing-17-underscore-unit/src/main.rs:here}}
```

Disini (Here, we’re telling Rust explicitly that we aren’t going to use any other value that doesn’t match a pattern in an earlier arm, and we don’t want to run any code in this case).

Kupasan (`There’s more about patterns and matching that we’ll cover in Chapter 19`). Maju (For now, we’re going to move on to the `if let` syntax, which can be useful in situations where the `match` expression is a bit wordy).

[tuples]: ch03-02-data-types.html#the-tuple-type
[ch19-00-patterns]: ch19-00-patterns.html

{{#quiz quizzes/ch06-02-match.toml}}

