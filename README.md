# XtraPlus-Desktop Pacman Repository

An unofficial, auto-updating Arch Linux (`pacman`) repository for **[XtraPlus-Desktop](https://github.com/razeNFR/XtraPlus-Desktop)** (Windows build wrapped with Wine).

A GitHub Actions workflow checks for new upstream releases every 6 hours, extracts the Windows installer, packages it as `xtraplus-desktop-bin`, and publishes the updated `pacman` database to [GitHub Releases](https://github.com/bbirchman/xtraplus-repo-updater/releases/latest).

## Prerequisites

* An Arch-based Linux distribution (Arch, CachyOS, EndeavourOS, etc.)
* `wine` (recommended: `wine-staging`)

## Installation

### 1. Add the repository to `/etc/pacman.conf`

Add the following to the bottom of `/etc/pacman.conf`:

```ini
[xtraplus]
SigLevel = Optional TrustAll
Server = [https://github.com/bbirchman/xtraplus-repo-updater/releases/latest/download](https://github.com/bbirchman/xtraplus-repo-updater/releases/latest/download)
