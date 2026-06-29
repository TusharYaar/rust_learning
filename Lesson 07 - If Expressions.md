# Lesson 07 - If Expressions

[[Rust Learning Index|Index]] | Previous: [[Lesson 06 - Mutable References|Mutable References]] | Next: [[Lesson 08 - Loops|Loops]]

Related: [[Lesson 03 - Types|bool]], [[Lesson 08 - Loops|loops]], [[Lesson 15 - Match|match]]

Rust uses `if` for decisions.

```rust
fn main() {
    let age = 20;

    if age >= 18 {
        println!("Adult");
    } else {
        println!("Minor");
    }
}
```

The condition must be a `bool`.

This works:

```rust
let is_logged_in = true;

if is_logged_in {
    println!("Welcome");
}
```

This does not work:

```rust
let number = 5;

if number {
    println!("Hello");
}
```

Rust does not treat numbers as booleans.

Use an explicit condition:

```rust
if number != 0 {
    println!("Hello");
}
```

## `if` Can Return A Value

```rust
fn main() {
    let age = 20;

    let status = if age >= 18 {
        "Adult"
    } else {
        "Minor"
    };

    println!("{}", status);
}
```

Both branches must return the same type.

This fails:

```rust
let value = if true {
    10
} else {
    "ten"
};
```

One branch returns an integer, and the other returns text.

## Quiz

1. What type must an `if` condition be in Rust?
2. Why does this fail?

```rust
let number = 5;

if number {
    println!("Hi");
}
```

3. Is this valid? Why or why not?

```rust
let value = if true {
    10
} else {
    20
};
```
