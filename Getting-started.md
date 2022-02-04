# Download

## Download from releases

Get the latest release by using the commands below.

```bash
# for mac
curl -L "https://github.com/genomehubs/goat-cli/releases/download/0.1.3/goat_mac_0.1.3" > goat && chmod +x goat
# and linux (ubuntu)
curl -L "https://github.com/genomehubs/goat-cli/releases/download/0.1.3/goat_ubuntu_0.1.3" > goat && chmod +x goat
```

## Build from source

First download Rust if you haven't already.

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Then clone this repo, and build.

```bash
git clone https://github.com/genomehubs/goat-cli
cd goat-cli && cargo build --release
# executable is in ./target/release/goat
./target/release/goat search --help
```