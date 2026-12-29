<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/arievilodev/hubscope"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/arievilodev/hubscope/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/arievilodev/hubscope/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="arievilodev/hubscope star, fork and clone history" src="https://opensourceads.com/api/widget/arievilodev/hubscope/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/arievilodev/hubscope"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/arievilodev/hubscope/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/arievilodev/hubscope/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="arievilodev/hubscope sponsor" src="https://opensourceads.com/api/widget/arievilodev/hubscope/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/arievilodev/hubscope/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/arievilodev/hubscope/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/arievilodev/hubscope/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<h1 align="center">hubscope</h1>

<p align="center">A live USB device tree for your terminal: a Rust TUI that needs no root and no libusb.</p>

<p align="center">
<a href="https://github.com/arievilodev/hubscope"><img src="https://img.shields.io/github/stars/arievilodev/hubscope?style=social" alt="GitHub stars"></a> <img src="https://img.shields.io/github/last-commit/arievilodev/hubscope" alt="Last commit"> <img src="https://img.shields.io/github/issues/arievilodev/hubscope" alt="Open issues"> <img src="https://img.shields.io/github/languages/top/arievilodev/hubscope" alt="Top language">
</p>

hubscope lets you inspect the USB device tree on Linux, macOS, and Windows from a single terminal UI. It enumerates devices through [nusb](https://crates.io/crates/nusb), a pure Rust library, so it needs no root privileges and no libusb. It is a mirror of [gnomeria/usbtree](https://github.com/gnomeria/usbtree); see [Provenance and credits](#provenance-and-credits).

![hubscope demo](docs/screenshots/demo.gif)

## Table of contents

- [What it does](#what-it-does)
- [Features](#features)
- [Platform support](#platform-support)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Key bindings](#key-bindings)
- [Configuration](#configuration)
- [Activity metrics (Linux)](#activity-metrics-linux)
- [How it works](#how-it-works)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## What it does

hubscope draws the USB topology as a tree: hubs, the devices attached to them, their classes, their negotiated speeds, and the port path that leads to each one. The tree rescans every second, so plugging or unplugging a device shows up without restarting the program. Each device gets a human-readable name from a fallback chain of sources, and a detail panel shows the lower-level identifiers.

The binary is a single static executable with no runtime dependencies. The upstream project reports a download size of about 1.5 MB and about 5 to 7 MB on disk.

## Features

- **Live USB tree** with a color-coded class gutter, per-class icons, tree rails, and speed badges (`▂` low/full speed, `▄` high speed at 480M, `█` SuperSpeed+ at 5G/10G). Hubs collapse and expand with `Enter`, `Space`, `h`, and `l`, and a collapsed hub shows `▸` with a `+N` child count.
- **Friendly names** resolved in this order: `overrides.ids`, then descriptor strings, then a downloaded usb.ids database (`--updatelist`), then an embedded snapshot, then vendor and class heuristics.
- **Composite devices** (class 0xef) are classified by their interface class, so a composite audio interface appears as Audio rather than Misc.
- **Hot-plug watch**: newly plugged devices flash green, and unplugged devices linger as red ghosts for 30 seconds. Every event is written to a timestamped log.
- **Detail panel** showing the sysfs path, vendor and product IDs (vid:pid), vendor, class, speed, `bMaxPower`, serial number, and connected children.
- **USB storage view**: select a drive, or run `usbtree --dump`, to see its disks, volumes, and mount points. Linux shows block device paths, including stacked LUKS and LVM devices. macOS shows BSD disk paths and mounted volumes. Windows shows physical drives, volume GUID paths, drive letters, and mounted folders.
- **Safe eject on Linux** (unprivileged): `e` on a mass-storage device unmounts it and cuts port power through udisks2, after a confirmation dialog.
- **PCI view** (`p`): a flat, address-sorted PCI list with a detail pane showing prog-if, subsystem, link speed and width, NUMA node, IOMMU group, and power state.
- **Live filter** (`/`), **yank** (`y` copies vid:pid, `Y` copies full details), and a `--dump` mode that prints the tree once without the TUI.
- **Live activity sparklines and bandwidth** on Linux. See [Activity metrics (Linux)](#activity-metrics-linux).

## Platform support

| Feature                                              |     Linux     | macOS | Windows |
| ---------------------------------------------------- | :-----------: | :---: | :-----: |
| Device tree: hubs, classes, speeds, tree rails       |      ✅       |  ✅   |   ✅    |
| Friendly names (`overrides.ids` + usb.ids)           |      ✅       |  ✅   |   ✅    |
| Hot-plug watch and timestamped event log             |      ✅       |  ✅   |   ✅    |
| Detail panel: sysfs path, vid:pid, serial, children  |      ✅       |  ✅   |   ✅    |
| Device power: advertised `bMaxPower`                 |      ✅       |  ✅   |    —    |
| Live activity sparklines: URBs/s (unprivileged)      |      ✅       |   —   |    —    |
| Real bandwidth: bytes/s via usbmon (root)            |      ✅       |   —   |    —    |

Live per-device activity is available only on Linux.

## Quick start / Installation

hubscope is built from source with Cargo. You need a recent Rust toolchain installed with [rustup](https://rustup.rs/).

```sh
cargo install --git https://github.com/arievilodev/hubscope
```

Or clone the repository and build it locally:

```sh
git clone https://github.com/arievilodev/hubscope.git
cd hubscope
cargo build --release
./target/release/usbtree
```

> [!NOTE]
> The examples in this README use the command name `usbtree`, which is the name used by the upstream project. Check the `[package]` section of `Cargo.toml` for the binary name this repository produces, and substitute it where needed.

The `scripts/` directory contains an installer for Linux and macOS (`install.sh`) and one for Windows (`install.ps1`). They are inherited from the upstream project, and this mirror does not confirm that their download locations apply to this repository. Build from source unless you have checked them.

## Usage

```sh
usbtree                   # open the TUI
usbtree --dump            # print the tree once and exit
usbtree --updatelist      # download the latest usb.ids into the config directory
usbtree --version         # print the version
usbtree --help            # list all flags (also -h)
usbtree --demo            # show a fake tree with scripted hot-plug and traffic (no hardware needed)
usbtree --light           # use the light theme for light-background terminals
usbtree --theme terminal  # use the terminal's own colors
```

Set `USBTREE_THEME` to choose a default theme at startup:

```sh
export USBTREE_THEME=tokyo-night
```

The variable accepts the same names and aliases as `--theme`; run `usbtree --help` for the list. Theme flags override the environment variable, and when several theme flags are given the last one wins, including `--light`, which selects Latte.

The upstream `--upgrade` flag re-runs the installer for your platform, so it honours the installer's environment variables. This repository's installer has not been verified, so treat `--upgrade` as unconfirmed for this mirror.

## Key bindings

| Key                   | Action               |
| --------------------- | -------------------- |
| `j` / `k`, arrows     | Move selection       |
| `Enter` / `Space`     | Collapse or expand hub |
| `h` / `←`, `l` / `→`  | Fold / unfold        |
| `g` / `Home`, `G` / `End` | Top / bottom     |
| `/`                   | Filter the tree      |
| `Tab`                 | Switch focus between tree and events |
| `y` / `Y`             | Yank id / details    |
| `e`                   | Safe-eject storage   |
| `p`                   | Toggle USB / PCI view |
| `r`                   | Force rescan         |
| `t`                   | Toggle theme         |
| `q` / `Esc`           | Quit                 |

## Configuration

Configuration lives in `~/.config/usbtree/` on Linux and macOS, and in `%APPDATA%\usbtree\` on Windows.

- **`overrides.ids`** holds personal device names, one `vvvv:pppp Friendly Name` entry per line. Lines starting with `#` are comments. Entries here take priority over descriptor strings and usb.ids.

  ```
  07fd:000b MOTU M2 Audio Interface
  ```

- **`usb.ids`** is written by `usbtree --updatelist`, which downloads the database from the [systemd/hwdata](https://github.com/systemd/hwdata) mirror. It takes priority over the snapshot compiled into the binary.

## Activity metrics (Linux)

The header shows which activity source is in use:

- **`◌ urb activity`** is the unprivileged default. It computes URB-count deltas from sysfs `urbnum` and shows them as URBs per second.
- **`◉ usbmon bytes/s`** shows real per-device bandwidth. It is used when `/sys/kernel/debug/usb/usbmon` is readable, which requires root and the usbmon kernel module.

Running with `sudo` alone is not enough. If the usbmon module is not loaded, hubscope silently falls back to URB activity:

```sh
sudo modprobe usbmon
sudo "$(command -v usbtree)"
```

The absolute path matters because `sudo`'s `secure_path` excludes `~/.local/bin`. To load usbmon at boot:

```sh
echo usbmon | sudo tee /etc/modules-load.d/usbmon.conf
```

The kernel must be built with `CONFIG_USB_MON`, which is standard on mainstream kernels.

On macOS and Windows there is no unprivileged per-device traffic counter, and `sudo` does not change that. Live activity is therefore not implemented there, and the header reads `◌ activity n/a on this platform`.

## How it works

hubscope rescans the bus every second. Hot-plug detection is a diff between consecutive snapshots. Paths use sysfs-style naming, such as `1-1.4` for bus 1, port 1, port 4, on every platform. Each path is built from the device's port chain, and root hubs are synthesized from the bus list.

## Project structure

```
hubscope/
├── src/
│   ├── main.rs          # entry point and CLI dispatch
│   ├── cli.rs           # command-line flags
│   ├── app.rs           # application state
│   ├── ui.rs            # ratatui rendering
│   ├── events.rs        # hot-plug event log
│   ├── usb.rs           # device enumeration (nusb)
│   ├── usb/storage*.rs  # per-platform storage discovery
│   ├── metrics.rs       # Linux activity metrics
│   └── pci.rs           # PCI view
├── tests/cli_tests.rs   # command-line tests
├── docs/                # project page and screenshots
├── scripts/             # installers and helper scripts
├── tapes/               # demo recording scripts
├── .github/workflows/   # CI, release, and Pages workflows
├── Cargo.toml
└── Taskfile.yml
```

## Development

Build and test with Cargo:

```sh
cargo build
cargo test
cargo build --release
```

The repository also includes a `Taskfile.yml` and a pre-commit hook in `.githooks/`. Check those files for the project's task definitions before relying on them.

Releases are automated with [release-please](https://github.com/googleapis/release-please), which is configured in `release-please-config.json`. Conventional commits on the main bran
