# Lesson 19 - Unwrap And Expect

[[Rust Learning Index|Index]] | Previous: [[Lesson 18 - Question Mark Operator|Question Mark Operator]] | Next: [[Lesson 20 - Traits|Traits]]

Related: [[Lesson 16 - Option|Option]], [[Lesson 17 - Result|Result]], [[Lesson 18 - Question Mark Operator|? operator]]

`unwrap()` gets the success value from a `Result` or `Option`.

```rust
fn main() {
    let number = "42".parse::<i32>().unwrap();

    println!("{}", number);
}
```

If parsing succeeds, `unwrap()` gives you the value.

If parsing fails, the program panics and crashes.

```rust
let number = "abc".parse::<i32>().unwrap();
```

This panics.

## `expect`

`expect()` also unwraps, but lets you provide a custom panic message.

```rust
fn main() {
    let number = "abc"
        .parse::<i32>()
        .expect("Expected a valid number");

    println!("{}", number);
}
```

## Simple Rule

- `match`: safest and explicit
- `?`: clean way to return errors upward
- `unwrap()`: quick, but crashes on error
- `expect("message")`: crashes with your custom message

In real applications, avoid too much `unwrap()` unless failure is impossible or you are writing quick test code.

## Quiz

1. What does `unwrap()` do if the value is `Ok(value)`?
2. What does `unwrap()` do if the value is `Err(error)`?
3. Why is `expect("message")` sometimes better than `unwrap()`?
