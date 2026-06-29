# Lesson 06 - Mutable References

[[Rust Learning Index|Index]] | Previous: [[Lesson 05 - Borrowing With Functions|Borrowing With Functions]] | Next: [[Lesson 07 - If Expressions|If Expressions]]

Related: [[Lesson 02 - Variables|mut variables]], [[Lesson 05 - Borrowing With Functions|borrowing]], [[Lesson 12 - Impl and Methods|methods with &mut self]]

A mutable reference lets a function modify a value without taking ownership.

Use `&mut`.

```rust
fn add_last_name(name: &mut String) {
    name.push_str(" Sharma");
}

fn main() {
    let mut person = String::from("Tushar");

    add_last_name(&mut person);

    println!("{}", person);
}
```

Output:

```text
Tushar Sharma
```

## Important Pieces

```rust
let mut person = String::from("Tushar");
```

The original variable must be mutable.

```rust
add_last_name(&mut person);
```

This passes a mutable reference.

```rust
fn add_last_name(name: &mut String)
```

The function accepts a mutable reference.

## Borrowing Rule

At one time, you can have either:

- many immutable references
- one mutable reference

This is allowed:

```rust
let name = String::from("Tushar");

let r1 = &name;
let r2 = &name;

println!("{}, {}", r1, r2);
```

This is not allowed:

```rust
let mut name = String::from("Tushar");

let r1 = &mut name;
let r2 = &mut name;

println!("{}, {}", r1, r2);
```

Two mutable references at the same time could both try to change the same value.

## `mut text: &str` Versus `text: &mut String`

```rust
fn change_local(mut text: &str) {
    text = "Changed only inside function";
    println!("{}", text);
}
```

`mut text: &str` lets you reassign the local parameter.

```rust
fn change_original(text: &mut String) {
    text.push_str(" changed outside too");
}
```

`text: &mut String` lets you modify the original `String`.

## Quiz

1. What does `&mut String` mean?
2. Why does the original variable need `mut` before you can pass `&mut variable`?
3. Why does this fail?

```rust
let mut value = String::from("Hi");

let a = &mut value;
let b = &mut value;

println!("{}, {}", a, b);
```
