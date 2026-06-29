# Lesson 15 - Match

[[Rust Learning Index|Index]] | Previous: [[Lesson 14 - Enums|Enums]] | Next: [[Lesson 16 - Option|Option]]

Related: [[Lesson 07 - If Expressions|if expressions]], [[Lesson 14 - Enums|enums]], [[Lesson 17 - Result|Result]]

`match` runs logic based on which value or enum variant you have.

```rust
enum Direction {
    Up,
    Down,
    Left,
    Right,
}

fn describe(direction: Direction) {
    match direction {
        Direction::Up => println!("Going up"),
        Direction::Down => println!("Going down"),
        Direction::Left => println!("Going left"),
        Direction::Right => println!("Going right"),
    }
}
```

`match` checks the value and runs the matching branch.

## Exhaustive Matching

Rust requires `match` to cover all possible cases.

If an enum has four variants, the `match` must handle all four, unless you use `_`.

```rust
match direction {
    Direction::Up => println!("Going up"),
    _ => println!("Going somewhere else"),
}
```

`_` is a catch-all pattern.

## Key Ideas

- `match` is often used with enums.
- Each branch handles one pattern.
- Rust forces you to handle every possible case.
- `_` means anything else.

## Quiz

1. What is `match` used for?
2. What does `_` mean in a `match`?
3. Why does Rust require `match` to cover all enum variants?
