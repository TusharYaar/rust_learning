# Lesson 11 - Structs

[[Rust Learning Index|Index]] | Previous: [[Lesson 10 - Ownership With Vectors|Ownership With Vectors]] | Next: [[Lesson 12 - Impl and Methods|Impl And Methods]]

Related: [[Lesson 12 - Impl and Methods|methods]], [[Lesson 13 - Associated Functions|constructors]], [[Lesson 20 - Traits|traits]]

A `struct` lets you create your own data type by grouping related values.

```rust
struct User {
    name: String,
    age: i32,
    active: bool,
}
```

This defines a type called `User` with three fields.

## Creating A Struct Value

```rust
fn main() {
    let user = User {
        name: String::from("Tushar"),
        age: 25,
        active: true,
    };

    println!("{}", user.name);
}
```

Access fields with dot syntax:

```rust
user.name
user.age
user.active
```

## Changing Fields

The struct variable must be mutable.

```rust
fn main() {
    let mut user = User {
        name: String::from("Tushar"),
        age: 25,
        active: true,
    };

    user.age = 26;

    println!("{}", user.age);
}
```

## Borrowing Structs

```rust
fn print_user(user: &User) {
    println!("{} is {}", user.name, user.age);
}
```

`&User` lets the function read the user without taking ownership.

## Quiz

1. What is a `struct` used for?
2. In `user.age`, what does the dot do?
3. Why does this function take `&User` instead of `User`?

```rust
fn print_user(user: &User) {
    println!("{}", user.name);
}
```
