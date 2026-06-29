# Lesson 13 - Associated Functions

[[Rust Learning Index|Index]] | Previous: [[Lesson 12 - Impl and Methods|Impl And Methods]] | Next: [[Lesson 14 - Enums|Enums]]

Related: [[Lesson 11 - Structs|structs]], [[Lesson 12 - Impl and Methods|methods]], [[Lesson 20 - Traits|traits]]

Inside an `impl`, there are two common kinds of functions:

- methods: take `self`, `&self`, or `&mut self`
- associated functions: do not take `self`

## Method

```rust
impl User {
    fn greet(&self) {
        println!("Hello, {}", self.name);
    }
}
```

Because this takes `&self`, call it on a value:

```rust
user.greet();
```

## Associated Function

```rust
impl User {
    fn new(name: String, age: i32) -> User {
        User {
            name,
            age,
        }
    }
}
```

Because this does not take `self`, call it with `::`:

```rust
let user = User::new(String::from("Tushar"), 25);
```

`User::new(...)` means call the `new` function associated with the `User` type.

This is commonly used as a constructor.

## Field Init Shorthand

```rust
User {
    name,
    age,
}
```

means:

```rust
User {
    name: name,
    age: age,
}
```

When the variable name and field name are the same, Rust lets you write it once.

## Quiz

1. What is the difference between a method and an associated function?
2. Why do we call `User::new(...)` with `::` instead of `.`?
3. What does this shortcut mean?

```rust
User {
    name,
    age,
}
```
