# Lesson 02 - Variables

[[Rust Learning Index|Index]] | Previous: [[Lesson 01 - What Rust Is|What Rust Is]] | Next: [[Lesson 03 - Types|Types]]

Related: [[Lesson 03 - Types|types]], [[Lesson 06 - Mutable References|mutability]], [[Lesson 07 - If Expressions|expressions]]

Variables store values.

In Rust, create a variable with `let`.

```rust
fn main() {
    let age = 25;
    println!("{}", age);
}
```

`let age = 25;` creates a variable named `age` and stores `25` in it.

`{}` is a placeholder. Rust replaces it with the value after the comma.

## Immutable By Default

Rust variables are immutable by default.

This fails:

```rust
fn main() {
    let age = 25;
    age = 26;
}
```

The fix is to use `mut`:

```rust
fn main() {
    let mut age = 25;
    age = 26;
    println!("{}", age);
}
```

`mut` means mutable, or changeable.

## Key Ideas

- `let` creates a variable.
- Variables are immutable by default.
- Use `mut` when a variable needs to change.

## Quiz

1. What does `let name = "Tushar";` do?
2. Why does this code fail?

```rust
let score = 10;
score = 20;
```

3. How would you fix it so `score` can change?
