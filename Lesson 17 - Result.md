# Lesson 17 - Result

[[Rust Learning Index|Index]] | Previous: [[Lesson 16 - Option|Option]] | Next: [[Lesson 18 - Question Mark Operator|Question Mark Operator]]

Related: [[Lesson 15 - Match|match]], [[Lesson 16 - Option|Option]], [[Lesson 18 - Question Mark Operator|? operator]]

`Option` is for value or no value.

`Result` is for success or error.

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

Meaning:

- `Ok(value)`: operation succeeded and produced a value
- `Err(error)`: operation failed and produced an error

## Example

```rust
fn divide(a: i32, b: i32) -> Result<i32, String> {
    if b == 0 {
        Err(String::from("Cannot divide by zero"))
    } else {
        Ok(a / b)
    }
}
```

Use it with `match`:

```rust
fn main() {
    let result = divide(10, 2);

    match result {
        Ok(value) => println!("Answer: {}", value),
        Err(error) => println!("Error: {}", error),
    }
}
```

## Option Versus Result

- `Option<T>`: maybe value, maybe nothing
- `Result<T, E>`: maybe success value, maybe error value

Use `Result` when you want to explain what went wrong.

## Quiz

1. What does `Result<T, E>` represent?
2. What is the difference between `Ok(value)` and `Err(error)`?
3. Should division by zero return `Option` or `Result` if we want to explain what went wrong?
