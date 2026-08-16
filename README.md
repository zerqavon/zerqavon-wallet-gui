# Zerqavon GUI Wallet

Official graphical wallet source code for the Zerqavon network.

The GUI is built with Qt/QML and uses the official Zerqavon CLI repository as its core backend. The two repositories must be cloned next to each other as `zerqavon-wallet-gui/` and `source/`; the inherited `monero/` directory is not used for official Zerqavon builds.

## Official links

- Website: https://zerqavon.org
- Block explorer: https://explorer.zerqavon.org
- GUI wallet: https://github.com/zerqavon/zerqavon-wallet-gui
- CLI and daemon: https://github.com/zerqavon/zerqavon-wallet-cli
- CPU miner: https://github.com/zerqavon/miner

## Downloads

The verified Windows x64 GUI package is available here:

https://github.com/zerqavon/zerqavon-wallet-gui/releases/latest

Verify release packages with the accompanying `SHA256SUMS.txt` file.

## Clone the correct repository

```bash
mkdir zerqavon-build
cd zerqavon-build
git clone https://github.com/zerqavon/zerqavon-wallet-gui.git
git clone https://github.com/zerqavon/zerqavon-wallet-cli.git source
cd zerqavon-wallet-gui
```

Use the Zerqavon `main` branch:

```bash
git checkout main
git pull --ff-only origin main
git -C ../source checkout main
git -C ../source pull --ff-only origin main
```

Do not clone `monero-project/monero-gui` or check out a Monero release tag. Those commands build upstream Monero GUI, not Zerqavon.

## Linux build

Install a C++ toolchain, CMake, Ninja, Qt 5 development packages and the dependencies required by Zerqavon Core. On Ubuntu or Debian, the common packages include:

```bash
sudo apt update
sudo apt install -y \
  build-essential cmake ninja-build pkg-config git ccache \
  qtbase5-dev qtdeclarative5-dev qttools5-dev qttools5-dev-tools \
  libqt5svg5-dev qml-module-qtquick-controls2 \
  libboost-all-dev libssl-dev libzmq3-dev libsodium-dev \
  libunbound-dev liblzma-dev libreadline-dev libexpat1-dev \
  libusb-1.0-0-dev libhidapi-dev libprotobuf-dev protobuf-compiler
```

Build from the repository root:

```bash
make -j"$(nproc)"
```

For the release target:

```bash
make release -j"$(nproc)"
```

Generated files are placed below the `build/` directory.

## Windows build

The Windows build uses an MSYS2/MinGW-w64 Qt 5 toolchain. After installing the required compiler, CMake, Ninja, Qt and Zerqavon Core dependencies in the 64-bit MinGW environment:

```bash
mkdir zerqavon-build
cd zerqavon-build
git clone https://github.com/zerqavon/zerqavon-wallet-gui.git
git clone https://github.com/zerqavon/zerqavon-wallet-cli.git source
cd zerqavon-wallet-gui
make release-win64 -j"$(nproc)"
```

The official Windows package must include the required Qt plugins and runtime DLLs alongside `zerqavon-wallet-gui.exe`.

## Using the wallet

The GUI can manage a local `zerqavond` process or connect to a compatible remote Zerqavon node. A newly created wallet must synchronize before its balance and transaction history are final.

Default blockchain data locations:

- Linux: `~/.zerqavon/`
- Windows: `C:\ProgramData\zerqavon\`

Wallet files are stored in the location selected by the user.

## Security

- Keep mnemonic seeds, passwords and `.keys` files private.
- Never reuse Zerqavon keys on Monero or another fork.
- Back up the mnemonic seed offline before receiving funds.
- Verify release checksums before running downloaded binaries.
- Never commit wallet files or keys to Git.

## License and upstream attribution

See [LICENSE](LICENSE). Zerqavon GUI and Zerqavon Core are derived from upstream Monero software. Original copyright notices and contributor attribution remain in the source trees.
