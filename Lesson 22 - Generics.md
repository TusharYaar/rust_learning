# Lesson 22 - Generics

[[Rust Learning Index|Index]] | Previous: [[Lesson 21 - Trait Bounds|Trait Bounds]]

Related: [[Lesson 09 - Vectors|Vec<T>]], [[Lesson 11 - Structs|generic structs]], [[Lesson 21 - Trait Bounds|trait bounds]]

Generics let you write code that works with many types.

Without generics, you may need repeated functions:

```rust
fn first_i32(numbers: Vec<i32>) -> i32 {
    numbers[0]
}

fn first_string(words: Vec<String>) -> String {
    words[0].clone()
}
```

These functions do the same kind of thing for different types.

## Generic Function

```rust
fn first<T>(items: Vec<T>) -> T {
    items.into_iter().next().unwrap()
}
```

`T` is a placeholder type.

When you call:

```rust
let number = first(vec![1, 2, 3]);
```

Rust figures out `T = i32`.

When you call:

```rust
let word = first(vec![String::from("hello"), String::from("world")]);
```

Rust figures out `T = String`.

## Generic Struct

```rust
struct Boxed<T> {
    value: T,
}

fn main() {
    let number_box = Boxed { value: 10 };
    let text_box = Boxed { value: String::from("hello") };
}
```

`Boxed<i32>` and `Boxed<String>` are both possible.

## Key Ideas

- Generics use placeholder types like `T`.
- They let one piece of code work with many types.
- Rust still checks everything at compile time.
- Generics are flexible, but not loose.

## Quiz

1. What does `T` mean in `fn first<T>(items: Vec<T>) -> T`?
2. If we call `first(vec![1, 2, 3])`, what type is `T`?
3. What is the benefit of using generics?
