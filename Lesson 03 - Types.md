# Lesson 03 - Types

[[Rust Learning Index|Index]] | Previous: [[Lesson 02 - Variables|Variables]] | Next: [[Lesson 04 - Functions|Functions]]

Related: [[Lesson 02 - Variables|variables]], [[Lesson 04 - Functions|function signatures]], [[Lesson 05 - Borrowing With Functions|borrowed text]]

Rust is strongly typed. Every value has a type.

Common types:

```rust
let age: i32 = 25;
let price: f64 = 99.99;
let is_active: bool = true;
let letter: char = 'A';
let name: &str = "Tushar";
```

## Common Types

- `i32`: whole number, such as `25` or `-10`
- `f64`: decimal number, such as `99.99`
- `bool`: `true` or `false`
- `char`: one character, written with single quotes
- `&str`: borrowed text, usually a string literal

Rust can often infer the type:

```rust
let age = 25;
```

You can also write the type explicitly:

```rust
let age: i32 = 25;
```

## `char` Versus `&str`

```rust
let letter = 'A';
let text = "A";
```

`'A'` is a `char`.

`"A"` is a `&str`.

## Quiz

1. What type would you use for a value like `true`?
2. What is the difference between `'R'` and `"R"`?
3. Write a Rust variable named `temperature` with the value `36.5` and an explicit type.
