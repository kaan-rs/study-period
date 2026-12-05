<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Welcome to study-period" width="100%">
</picture>

<p>
  <img src="assets/badge-rust.svg" alt="Rust" height="30">
  <img src="assets/badge-rust-book.svg" alt="The Rust Book" height="30">
  <img src="assets/badge-crafting-interpreters.svg" alt="Crafting Interpreters" height="30">
  <img src="assets/badge-work-in-progress.svg" alt="Work in progress" height="30">
</p>

This is my notebook for learning Rust and how programming languages work. When a book shows an example, I type it in, run it, break it, and keep what I learn here.

Nothing here is finished. You will find rough edges, half-done features, and many comments in Turkish. That is fine: this repository shows my progress, not a set of finished apps.

## What's inside

Everything lives in `rust-study/`, which is one Cargo workspace.

### `learn/`: The Rust Book, chapter by chapter

20 small crates that follow *The Rust Programming Language*, from `basic-concepts` and `ownership` to `async-await` and `macros`. Many files have:

- a short glossary at the top and plain-language notes above each topic,
- a `deep_dive.rs` module with real-life examples, common compiler errors, exercises, and tests (11 chapters),
- a `Learn more` list of sources at the end.

`learn/advanced-concepts/` has 9 more crates for topics that go past the book: variance, drop check, `Send`/`Sync`, `Sized` and DSTs, higher-ranked trait bounds and GATs, `Deref` and method lookup, coherence, futures, and a tiny async runtime.

### `project/`: bigger exercises

| Directory | What it is |
| --- | --- |
| `programming-rust` | A command-line greatest common divisor calculator. |
| `actix-gcd` | The same calculator as a small web app with Actix Web. |
| `mandelbrot` | A Mandelbrot image renderer that draws in parallel. |
| `quickreplace` | A command-line tool that replaces text with regular expressions. |
| `lox-rs` | A Lox interpreter, built while reading *Crafting Interpreters*. |
| `ahtapot-rs` | My own CLI tool for renaming, resizing, and converting images in bulk. |
| `bird-lang` | A placeholder for my own programming language. It has not started yet. |

## Try it

You need Rust and Cargo. Run everything from `rust-study/`:

```bash
cd rust-study
cargo run -p programming-rust -- 14 28 42
cargo run -p ownership
cargo test -p ownership
```

Every crate's package name is the same as its directory name, except `ahtapot-rs`, whose package is `ahtapot`.

## Changes

[CHANGELOG.md](CHANGELOG.md) lists what changed, newest first.

## Say hi

If you are learning too and want to talk, write to me:

<a href="mailto:kaan@temrenlab.com"><img src="assets/badge-mail.svg" alt="kaan@temrenlab.com" height="30"></a>
