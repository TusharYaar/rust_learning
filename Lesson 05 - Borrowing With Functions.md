# Lesson 05 - Borrowing With Functions

[[Rust Learning Index|Index]] | Previous: [[Lesson 04 - Functions|Functions]] | Next: [[Lesson 06 - Mutable References|Mutable References]]

Related: [[Lesson 04 - Functions|functions]], [[Lesson 06 - Mutable References|mutable references]], [[Lesson 10 - Ownership With Vectors|ownership with vectors]]

The `&` symbol creates a reference.

A reference lets code use a value without taking ownership of it.

```rust
fn greet(name: &str) {
    println!("Hello, {}!", name);
}
```

`&str` means borrowed text.

## Borrowing A `String`

```rust
fn greet(name: &str) {
    println!("Hello, {}!", name);
}

fn main() {
    let person = String::from("Tushar");

    greet(&person);

    println!("{}", person);
}
```

`greet(&person);` gives the function a reference to `person`.

The function can read the value, but ownership stays in `main`.

## Ownership Transfer

```rust
fn take_name(name: String) {
    println!("{}", name);
}

fn main() {
    let person = String::from("Tushar");

    take_name(person);

    println!("{}", person); // error
}
```

This fails because ownership of the `String` moved into `take_name`.

## Key Ideas

- `&value` borrows a value.
- Borrowing lets a function use a value without owning it.
- Passing `String` by value moves ownership.
- Passing `&String` or `&str` borrows instead.

## Quiz

1. In `greet(&person);`, what does `&person` mean?
2. After passing `&person` to a function, can we still use `person`?
3. Why does this fail?

```rust
fn take_name(name: String) {
    println!("{}", name);
}

fn main() {
    let person = String::from("Tushar");
    take_name(person);
    println!("{}", person);
}
```
