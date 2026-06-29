# Lesson 08 - Loops

[[Rust Learning Index|Index]] | Previous: [[Lesson 07 - If Expressions|If Expressions]] | Next: [[Lesson 09 - Vectors|Vectors]]

Related: [[Lesson 07 - If Expressions|conditions]], [[Lesson 09 - Vectors|vectors]], [[Lesson 16 - Option|safe access]]

Rust has several loop styles.

## `loop`

`loop` repeats forever unless stopped with `break`.

```rust
fn main() {
    let mut count = 0;

    loop {
        println!("{}", count);
        count += 1;

        if count == 3 {
            break;
        }
    }
}
```

Output:

```text
0
1
2
```

## `while`

`while` repeats as long as a condition is true.

```rust
fn main() {
    let mut count = 0;

    while count < 3 {
        println!("{}", count);
        count += 1;
    }
}
```

## `for`

`for` loops over a range or collection.

```rust
fn main() {
    for number in 1..4 {
        println!("{}", number);
    }
}
```

Output:

```text
1
2
3
```

`1..4` starts at `1` and stops before `4`.

Use `1..=4` to include `4`.

## Key Ideas

- `loop`: repeat until `break`
- `while`: repeat while condition is true
- `for`: repeat over items
- `1..5`: excludes `5`
- `1..=5`: includes `5`

## Quiz

1. What does `break` do inside a loop?
2. What numbers does this print?

```rust
for n in 1..5 {
    println!("{}", n);
}
```

3. What is the difference between `1..5` and `1..=5`?
