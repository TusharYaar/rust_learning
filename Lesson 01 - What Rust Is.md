# Lesson 01 - What Rust Is

[[Rust Learning Index|Index]] | Next: [[Lesson 02 - Variables|Variables]]

Related: [[Lesson 02 - Variables|variables]], [[Lesson 03 - Types|types]], [[Lesson 04 - Functions|functions]]

Rust is a programming language for building fast, reliable software.

It is often used for:

- command-line tools
- web servers
- operating-system-level code
- embedded systems
- performance-heavy applications

Rust gives low-level speed like C or C++, while using a strict compiler to prevent many bugs before the program runs.

## First Program

```rust
fn main() {
    println!("Hello, world!");
}
```

`main` is the starting point of the program.

`println!` prints text to the console. The `!` means it is a macro.

## Key Ideas

- Rust programs start at `main`.
- Curly braces contain the body of a function.
- `println!` writes output to the terminal.
- Rust feels strict because it checks types, memory rules, ownership, and borrowing.

## Quiz

1. What is the purpose of `main` in a Rust program?
2. What does `println!("Hello, world!");` do?
3. Why might Rust feel strict compared to some other languages?
