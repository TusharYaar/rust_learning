# Lesson 09 - Vectors

[[Rust Learning Index|Index]] | Previous: [[Lesson 08 - Loops|Loops]] | Next: [[Lesson 10 - Ownership With Vectors|Ownership With Vectors]]

Related: [[Lesson 03 - Types|types]], [[Lesson 10 - Ownership With Vectors|ownership]], [[Lesson 16 - Option|Option]]

A vector is a growable list of values.

The type is:

```rust
Vec<T>
```

`T` means the type of values inside the vector.

## Creating Vectors

```rust
let numbers: Vec<i32> = Vec::new();
```

More commonly:

```rust
let numbers = vec![1, 2, 3];
```

## Changing A Vector

To change a vector, it must be mutable.

```rust
fn main() {
    let mut numbers = vec![1, 2, 3];

    numbers.push(4);

    println!("{:?}", numbers);
}
```

Output:

```text
[1, 2, 3, 4]
```

Use `{:?}` for debug printing complex values like vectors.

## Indexing

```rust
let numbers = vec![10, 20, 30];

println!("{}", numbers[0]); // 10
println!("{}", numbers[1]); // 20
```

Rust indexes start at `0`.

This can panic:

```rust
println!("{}", numbers[99]);
```

A safer way is `.get(index)`, which returns an `Option`.

```rust
let value = numbers.get(1);
```

## Quiz

1. What is a `Vec` in Rust?
2. Why do we need `mut` here?

```rust
let mut numbers = vec![1, 2, 3];
numbers.push(4);
```

3. What is printed?

```rust
let values = vec![5, 10, 15];
println!("{}", values[1]);
```
