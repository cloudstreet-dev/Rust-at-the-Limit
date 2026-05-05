# Rust at the Limit

**The four corners of Rust where ordinary intuition stops working.**

**[Read online at cloudstreet-dev.github.io/Rust-at-the-Limit](https://cloudstreet-dev.github.io/Rust-at-the-Limit/)**

## About This Book

Async, lifetimes, `Pin`, higher-rank trait bounds, variance — the parts of Rust where the type system stops feeling helpful and starts feeling like an antagonist.

This book is for engineers who have already cleared the borrow checker and hit the next wall. The error messages are paragraphs long. The type system has opinions about variance that they don't share. Async functions silently impose constraints they didn't sign up for. `Pin` exists.

The book takes the reader into that territory deliberately, with a guide rather than a tutorial. Tone is direct, technical, occasionally sympathetic, never condescending.

## Table of Contents

### Part I: The Type System's Edges
- [Past the Borrow Checker](src/introduction.md)
- [Lifetimes Are Not What You Think](src/ch01-lifetimes.md)
- [Variance](src/ch02-variance.md)
- [Higher-Rank Trait Bounds](src/ch03-hrtb.md)

### Part II: Async, From the Inside
- [Async Internals](src/ch04-async-internals.md)
- [Async and Lifetimes Collide](src/ch05-async-lifetimes.md)
- [Pin and Why It Has To Exist](src/ch06-pin.md)
- [The Async Trait Problem](src/ch07-async-trait.md)

### Part III: Survival
- [Error Messages, Decoded](src/ch08-error-messages.md)
- [Patterns That Work](src/ch09-patterns.md)

### Part IV: Disagreement
- [When the Type System Is Right and You're Wrong](src/ch10-compiler-right.md)
- [When the Type System Is Wrong and You're Right](src/ch11-escape-hatches.md)

## Building Locally

```sh
cargo install mdbook
mdbook serve --open
```

## License

CC0 1.0 Universal — public domain dedication. Take it, fork it, ship it, claim it as your own. See [LICENSE](LICENSE).
