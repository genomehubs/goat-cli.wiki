# Download

## Conda

Probably easiest to grab from <a href="https://anaconda.org/bioconda/goat">conda</a>:

```bash
conda install -c bioconda goat
```

## Download from releases

Get the latest release by using the commands below.

```bash
# for mac
curl -L "https://github.com/genomehubs/goat-cli/releases/download/0.1.52/goat_mac_0.1.52" > goat && chmod +x goat
# and linux (ubuntu)
curl -L "https://github.com/genomehubs/goat-cli/releases/download/0.1.52/goat_ubuntu_0.1.52" > goat && chmod +x goat
```

## Rust

### Get from crates.io

If you have the rust toolchain installed:

```bash
cargo install goat-cli
```

### Build from source

First download Rust if you haven't already (why not?!). `goat` *should* work on the most up to date version of Rust.

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Then clone this repo, and build.

```bash
git clone https://github.com/genomehubs/goat-cli
cd goat-cli && cargo build --release
# executable is in ./target/release/goat
./target/release/goat search --help

# or to install into your path
cd goat-cli && cargo install --path .
# type goat!
goat
```