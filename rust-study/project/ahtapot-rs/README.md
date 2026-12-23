# Ahtapot

A Rust exercise in batch image resizing and PNG output. Use a scratch directory and copies of your images. Workers can reuse output names.

## Installation

```sh
cargo build --release
```

## Usage

```bash
cargo run --bin aht -- --path ./images --name photo --width 800 --height 600 --output ./output
```

| Flag | Short | Description |
|------|-------|-------------|
| `--path` | `-p` | Source directory containing images |
| `--name` | `-n` | Base name for output files |
| `--width` | `-w` | Target width in pixels |
| `--height` | `-e` | Target height in pixels |
| `--output` | `-o` | Output directory for processed images |

## License

MIT
