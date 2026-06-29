# Lesson 10 - Ownership With Vectors

[[Rust Learning Index|Index]] | Previous: [[Lesson 09 - Vectors|Vectors]] | Next: [[Lesson 11 - Structs|Structs]]

Related: [[Lesson 05 - Borrowing With Functions|borrowing]], [[Lesson 09 - Vectors|vectors]], [[Lesson 22 - Generics|generics]]

A vector owns its elements.

```rust
fn main() {
    let names = vec![
        String::from("Tushar"),
        String::from("Rust"),
    ];

    println!("{:?}", names);
}
```

Here, the vector owns two `String` values.

## Passing A Vector By Value

```rust
fn print_names(names: Vec<String>) {
    println!("{:?}", names);
}

fn main() {
    let names = vec![
        String::from("Tushar"),
        String::from("Rust"),
    ];

    print_names(names);

    println!("{:?}", names); // error
}
```

This fails because ownership of the vector moved into `print_names`.

## Borrowing A Vector

```rust
fn print_names(names: &Vec<String>) {
    println!("{:?}", names);
}

fn main() {
    let names = vec![
        String::from("Tushar"),
        String::from("Rust"),
    ];

    print_names(&names);

    println!("{:?}", names);
}
```

`&Vec<String>` means a reference to a vector of `String`s.

## Prefer Slices For Read-Only Parameters

Rust programmers often prefer:

```rust
fn print_names(names: &[String]) {
    println!("{:?}", names);
}
```

`&[String]` is a borrowed slice of strings.

It is more flexible than `&Vec<String>`.

## Key Ideas

- `Vec<String>`: owned growable list of `String`
- `&Vec<String>`: borrowed vector
- `&[String]`: borrowed slice, usually preferred for read-only parameters

## Quiz

1. What happens when you pass `Vec<String>` into a function that takes `Vec<String>`?
2. How do you let a function read a vector without taking ownership?
3. Which is usually more flexible for read-only parameters: `&Vec<String>` or `&[String]`?
