# Lesson 20 - Traits

[[Rust Learning Index|Index]] | Previous: [[Lesson 19 - Unwrap and Expect|Unwrap And Expect]] | Next: [[Lesson 21 - Trait Bounds|Trait Bounds]]

Related: [[Lesson 11 - Structs|structs]], [[Lesson 12 - Impl and Methods|impl blocks]], [[Lesson 21 - Trait Bounds|trait bounds]]

A trait defines shared behavior.

Think of a trait as a contract:

Any type that implements this trait must provide these methods.

```rust
trait Speak {
    fn speak(&self);
}
```

Any type implementing `Speak` must have a `speak` method.

## Example

```rust
trait Speak {
    fn speak(&self);
}

struct Person {
    name: String,
}

struct Robot {
    id: i32,
}

impl Speak for Person {
    fn speak(&self) {
        println!("Hello, my name is {}", self.name);
    }
}

impl Speak for Robot {
    fn speak(&self) {
        println!("Beep. My id is {}", self.id);
    }
}
```

Both `Person` and `Robot` implement the same behavior, even though they store different data.

## Debug Trait

Printing with `{:?}` uses the `Debug` trait.

This can fail:

```rust
struct User {
    name: String,
}

fn main() {
    let user = User {
        name: String::from("Tushar"),
    };

    println!("{:?}", user);
}
```

Fix:

```rust
#[derive(Debug)]
struct User {
    name: String,
}
```

`#[derive(Debug)]` asks Rust to automatically implement the `Debug` trait.

## Quiz

1. What is a trait used for?
2. If a type implements a trait, what must it provide?
3. Why does `println!("{:?}", user)` require `Debug`?
