# Pola dan Pencocokan (Patterns and Matching)

Pola (Patterns) merupakan serangkaian sintaks unik milik Rust untuk mengecek dan mencocokkan struktur dari beragam varian tipe yang (types, both complex and simple). Pendayagunaannya di dalam parameter rentangan ini bersama dengan ekspresi pencocok di bentuk atau (Using patterns in conjunction with `match` expressions and other constructs gives you more control over a program’s control flow). Wujud tataan dari (_A pattern consists of some combination of the following_):

- Literal (`Literals`)
- Pangkalan destrukturisasi array, rupa di enum, wujud structs, tipe ke tuple (`Destructured arrays, enums, structs, or tuples`)
- Parameter komponen (`Variables`)
- Wildcards (`Wildcards`)
- Wujud letak cadangan (`Placeholders`)

Pemisalannya dari (Some example patterns include `x`, `(a, 3)`, and `Some(Color::Red)`). Di (In the contexts in which patterns are valid, these components describe the shape of data). Parameter (Our program then matches values against the patterns to determine whether it has the correct shape of data to continue running a particular piece of code).

Demi (_To use a pattern, we compare it to some value_). Jika (_If the pattern matches the value, we use the value parts in our code_). Ingat (`Recall the match expressions in Chapter 6 that used patterns, such as the coin-sorting machine example`). Jikalau (If the value fits the shape of the pattern, we can use the named pieces). Seandainya (`If it doesn’t, the code associated with the pattern won’t run`).

Bab (This chapter is a reference on all things related to patterns). Nanti (We’ll cover the valid places to use patterns, the difference between refutable and irrefutable patterns, and the different kinds of pattern syntax that you might see). Usai (`By the end of the chapter, you’ll know how to use patterns to express many concepts in a clear way`).