# Lesson 12 - Impl And Methods

[[Rust Learning Index|Index]] | Previous: [[Lesson 11 - Structs|Structs]] | Next: [[Lesson 13 - Associated Functions|Associated Functions]]

Related: [[Lesson 06 - Mutable References|mutable references]], [[Lesson 11 - Structs|structs]], [[Lesson 13 - Associated Functions|associated functions]]

A `struct` stores data.

An `impl` block attaches behavior to that data.

```rust
struct User {
    name: String,
    age: i32,
}

impl User {
    fn greet(&self) {
        println!("Hello, my name is {}", self.name);
    }
}
```

Now `User` has a method named `greet`.

```rust
fn main() {
    let user = User {
        name: String::from("Tushar"),
        age: 25,
    };

    user.greet();
}
```

## `&self`

```rust
fn greet(&self)
```

`self` means the current `User`.

`&self` means the method borrows the current `User` immutably. It can read fields, but not change them.

`user.greet();` is similar to:

```rust
User::greet(&user);
```

## `&mut self`

Use `&mut self` when a method needs to modify the struct.

```rust
impl User {
    fn birthday(&mut self) {
        self.age += 1;
    }
}
```

The value must be mutable:

```rust
let mut user = User {
    name: String::from("Tushar"),
    age: 25,
};

user.birthday();
```

## Quiz

1. What is an `impl` block used for?
2. What does `&self` mean in a method?
3. Why does `birthday` use `&mut self`?
