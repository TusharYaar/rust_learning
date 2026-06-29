# Lesson 21 - Trait Bounds

[[Rust Learning Index|Index]] | Previous: [[Lesson 20 - Traits|Traits]] | Next: [[Lesson 22 - Generics|Generics]]

Related: [[Lesson 20 - Traits|traits]], [[Lesson 22 - Generics|generics]], [[Lesson 04 - Functions|function parameters]]

Trait bounds let functions accept flexible types while still requiring specific behavior.

```rust
trait Speak {
    fn speak(&self);
}
```

## `impl Trait`

```rust
fn make_it_speak(item: &impl Speak) {
    item.speak();
}
```

This means:

`item` is a reference to some value whose type implements `Speak`.

So this can work for `Person`, `Robot`, or any other type that implements `Speak`.

## Generic Trait Bound

The same idea can be written with a generic type:

```rust
fn make_it_speak<T: Speak>(item: &T) {
    item.speak();
}
```

`T: Speak` means:

`T` can be any type, but it must implement `Speak`.

The `T: Speak` part is called a trait bound.

## Why Trait Bounds Are Useful

Trait bounds give both:

- flexibility: many possible types can be accepted
- safety: required behavior is guaranteed

The compiler knows it is safe to call:

```rust
item.speak();
```

because `T` must implement `Speak`.

## Quiz

1. What does `item: &impl Speak` mean?
2. What does `T: Speak` mean?
3. Why are trait bounds useful?
