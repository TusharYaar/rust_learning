# Lesson 18 - Question Mark Operator

[[Rust Learning Index|Index]] | Previous: [[Lesson 17 - Result|Result]] | Next: [[Lesson 19 - Unwrap and Expect|Unwrap And Expect]]

Related: [[Lesson 04 - Functions|function return types]], [[Lesson 17 - Result|Result]], [[Lesson 19 - Unwrap and Expect|unwrap and expect]]

The `?` operator is a shortcut for working with `Result`.

Without `?`:

```rust
fn parse_number(text: &str) -> Result<i32, std::num::ParseIntError> {
    let number = text.parse::<i32>();

    match number {
        Ok(value) => Ok(value),
        Err(error) => Err(error),
    }
}
```

With `?`:

```rust
fn parse_number(text: &str) -> Result<i32, std::num::ParseIntError> {
    let number = text.parse::<i32>()?;
    Ok(number)
}
```

## What `?` Means

```rust
let number = text.parse::<i32>()?;
```

If parsing returns `Ok(value)`, `?` unwraps the value and execution continues.

If parsing returns `Err(error)`, the function immediately returns that error.

## Example

```rust
fn double_number(text: &str) -> Result<i32, std::num::ParseIntError> {
    let number = text.parse::<i32>()?;
    Ok(number * 2)
}
```

`double_number("21")` returns `Ok(42)`.

`double_number("abc")` returns `Err(...)`.

## Important Rule

You can normally use `?` only inside a function that returns `Result`, `Option`, or another compatible type.

## Quiz

1. What does the `?` operator do when the value is `Ok(value)`?
2. What does it do when the value is `Err(error)`?
3. Why can't you normally use `?` inside a function that returns plain `i32`?
