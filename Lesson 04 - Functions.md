# Lesson 04 - Functions

[[Rust Learning Index|Index]] | Previous: [[Lesson 03 - Types|Types]] | Next: [[Lesson 05 - Borrowing With Functions|Borrowing With Functions]]

Related: [[Lesson 03 - Types|types]], [[Lesson 05 - Borrowing With Functions|borrowing]], [[Lesson 18 - Question Mark Operator|returning errors]]

A function is a reusable block of code.

```rust
fn greet() {
    println!("Hello, Tushar!");
}

fn main() {
    greet();
}
```

`fn greet()` defines a function named `greet`.

`greet();` calls the function.

## Parameters

Functions can take inputs called parameters.

```rust
fn greet(name: &str) {
    println!("Hello, {}!", name);
}

fn main() {
    greet("Tushar");
}
```

`name: &str` means the function expects borrowed text.

## Return Values

Functions can return values.

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn main() {
    let result = add(5, 3);
    println!("{}", result);
}
```

`-> i32` means the function returns an `i32`.

The final expression has no semicolon because it becomes the return value.

This also works:

```rust
fn add(a: i32, b: i32) -> i32 {
    return a + b;
}
```

## Key Ideas

- `fn` defines a function.
- Parameters need types.
- `-> Type` declares the return type.
- A final expression without `;` can be returned.

## Quiz

1. What does `fn greet(name: &str)` mean?
2. What does `-> i32` mean?
3. Why does `a + b` not have a semicolon at the end?
