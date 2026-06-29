# Lesson 16 - Option

[[Rust Learning Index|Index]] | Previous: [[Lesson 15 - Match|Match]] | Next: [[Lesson 17 - Result|Result]]

Related: [[Lesson 09 - Vectors|vector get]], [[Lesson 14 - Enums|enums]], [[Lesson 15 - Match|match]]

Rust does not use `null` in the usual way.

Instead, Rust uses an enum called `Option`.

```rust
enum Option<T> {
    Some(T),
    None,
}
```

Meaning:

- `Some(value)`: there is a value
- `None`: there is no value

## Example

```rust
let name: Option<String> = Some(String::from("Tushar"));
let missing_name: Option<String> = None;
```

`Option<String>` means maybe there is a `String`, maybe there is nothing.

## Handling Option With Match

```rust
fn print_name(name: Option<String>) {
    match name {
        Some(value) => println!("{}", value),
        None => println!("No name found"),
    }
}
```

Rust makes absence explicit so you cannot accidentally treat missing data like real data.

## Vector Example

```rust
let numbers = vec![10, 20, 30];

let value = numbers.get(1);
```

`get(1)` returns an `Option<&i32>`.

The index might exist, or it might not.

```rust
match value {
    Some(number) => println!("{}", number),
    None => println!("No number at that index"),
}
```

## Quiz

1. What does `Option<T>` represent?
2. What is the difference between `Some(value)` and `None`?
3. Why does `numbers.get(99)` return an `Option` instead of just a number?
