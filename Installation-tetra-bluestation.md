# tetra-bluestation Installation

tetra-bluestation is a high-performance **TETRA SDR stack written in Rust**.

---

## Install system dependencies

```bash
sudo apt install clang llvm-dev libclang-dev -y
```

## Install Rust
```bash
cd ~
curl https://sh.rustup.rs -sSf | sh -s -- -y
source "$HOME/.cargo/env"
```
## Clone the repository
```bash
git clone https://github.com/MidnightBlueLabs/tetra-bluestation
cd tetra-bluestation
```

## Build (release)
```bash
cargo build --release
```
## Create and edit configuration
```bash
cp example_config/config.toml .
nano config.toml
```

## Run with real-time priority
```bash
sudo chrt 99 ./target/release/tetra-bluestation ./config.toml
```

