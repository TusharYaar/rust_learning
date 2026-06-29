# Lesson 14 - Enums

[[Rust Learning Index|Index]] | Previous: [[Lesson 13 - Associated Functions|Associated Functions]] | Next: [[Lesson 15 - Match|Match]]

Related: [[Lesson 11 - Structs|structs]], [[Lesson 15 - Match|match]], [[Lesson 16 - Option|Option]]

An `enum` defines a type that can be one of several possible variants.

```rust
enum Direction {
    Up,
    Down,
    Left,
    Right,
}
```

A `Direction` value can be only one of these at a time.

```rust
let move_direction = Direction::Up;
```

## Why Use Enums?

Enums are useful when a value has a limited set of valid states.

```rust
enum UserStatus {
    Active,
    Inactive,
    Banned,
}
```

This is better than random strings like `"active"` because Rust can check the possible values.

## Enums Can Hold Data

```rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
}
```

This means:

- `Quit`: no extra data
- `Move`: named fields `x` and `y`
- `Write`: stores a `String`

Create values like this:

```rust
let msg1 = Message::Quit;
let msg2 = Message::Move { x: 10, y: 20 };
let msg3 = Message::Write(String::from("hello"));
```

## Struct Versus Enum

- A struct groups fields together.
- An enum chooses between possible variants.

## Quiz

1. What is an enum used for?
2. In `Direction::Left`, what is `Left`?
3. Why might `UserStatus::Active` be better than the string `"active"`?
