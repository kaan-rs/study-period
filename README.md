<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Study Period · A Rust learning notebook" width="100%">
</picture>

<p>
  <img src="assets/badge-1.svg" alt="Rust" height="30">
  <img src="assets/badge-2.svg" alt="Cargo" height="30">
  <img src="assets/badge-3.svg" alt="Notebook" height="30">
</p>

Study Period is my Rust notebook. I work through book examples, change them and keep the tests that help me understand the result. Many source comments are in Turkish.

## Features

- Practice ownership, traits and asynchronous programming in small crates.
- Explore a Lox interpreter, an image processing CLI and a parallel renderer.
- Run examples independently in one Cargo workspace.

## Installation

Install stable Rust and Cargo. Run the examples from the workspace directory.

```sh
git clone https://github.com/kaan-rs/study-period.git
cd study-period
cd rust-study
```

## Usage

```sh
cargo run --locked -p programming-rust -- 14 28 42
cargo test --locked -p ownership
```

The first command calculates the greatest common divisor, **14**. The second runs the ownership exercises.

## Documentation

[Workspace guide](docs/guide.md) · [Lox](rust-study/project/lox-rs/README.md) · [Ahtapot](rust-study/project/ahtapot-rs/README.md) · [Changes](CHANGELOG.md) · [Contact](mailto:kaan@temrenlab.com)

[Repository standard](https://github.com/kaan-rs/kaan-rs/blob/main/docs/repository-standard.md)
