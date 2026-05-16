# rust_kmfd_hello

A minimal "Hello World" Windows kernel-mode driver (WDM) written in Rust. It prints a debug message when loaded and unloaded — useful as a starting point for Rust kernel driver development.

## Prerequisites

- **Windows 10/11 (ARM64 or x64)**
- **Rust** (stable) with the appropriate target installed (e.g. `aarch64-pc-windows-msvc`)
- **WDK** (Windows Driver Kit) — installed via the WDK installer or eWDK
- **LLVM 19.x** (ARM64: use the `woa64` installer; x64: use the standard installer) — required by `bindgen` for FFI generation. LLVM 22+ has known issues with WDK struct layouts.
- **cargo-make** — `cargo install --locked cargo-make --no-default-features --features tls-native`

## Build

```powershell
cargo make default --release
```

This compiles the driver, generates a `.sys` binary, creates an INF/catalog, and test-signs everything. The signed driver package is output to:

```
target\release\rust_kmfd_hello_package\
├── rust_kmfd_hello.sys
├── rust_kmfd_hello.inf
├── rust_kmfd_hello.cat
├── rust_kmfd_hello.pdb
└── WDRLocalTestCert.cer
```

## Install and run locally

All commands below must be run in an **Administrator PowerShell**.

### 1. Enable test signing (one-time, requires reboot)

```powershell
cargo make enable-testsigning
# Reboot the machine
```

Secure Boot must be disabled in UEFI/BIOS (or in your VM settings) for this to work.

### 2. Trust the test certificate (one-time)

```powershell
cargo make trust-cert
```

### 3. Enable kernel debug output (one-time, requires reboot)

By default Windows suppresses `DbgPrint` messages. Enable them with:

```powershell
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Debug Print Filter" /v DEFAULT /t REG_DWORD /d 0xf /f
```

Reboot after setting this.

### 4. Install the driver service

```powershell
cargo make install
```

### 5. Start the driver

```powershell
cargo make start
```

### 6. View output

Use [DebugView](https://learn.microsoft.com/en-us/sysinternals/downloads/debugview) from Sysinternals:

1. Run DebugView **as Administrator**
2. Enable **Capture > Capture Kernel** (Ctrl+K)
3. You should see `rust_kmfd_hello: DriverEntry called`

### 7. Stop and uninstall

```powershell
cargo make stop        # stop only
cargo make uninstall   # stop and remove the service
```

## Available cargo-make tasks

| Command                        | Description                                  |
|--------------------------------|----------------------------------------------|
| `cargo make`                   | Build, sign, and package the driver          |
| `cargo make enable-testsigning`| Enable test signing mode (reboot required)   |
| `cargo make trust-cert`        | Add test cert to Trusted Root                |
| `cargo make install`           | Register the driver as a kernel service      |
| `cargo make start`             | Start the driver                             |
| `cargo make stop`              | Stop the driver                              |
| `cargo make uninstall`         | Stop and remove the driver service           |

## Project structure

```
├── .cargo/config.toml     # Static CRT linkage flags
├── build.rs               # WDK build configuration
├── Cargo.toml             # Dependencies (wdk, wdk-sys, wdk-build, etc.)
├── Makefile.toml          # cargo-make tasks for build/sign/install
├── rust_kmfd_hello.inx    # Driver INF template
└── src/lib.rs             # Driver entry point (DriverEntry + DriverUnload)
```

## License

This project is provided as-is for educational purposes.
