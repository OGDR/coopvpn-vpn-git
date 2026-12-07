# CoopVPN PKGBUILD

PKGBUILD for building and installing the CoopVPN desktop VPN client.

## Repositories

This package uses two repositories that work together:

- **Application source:** [OGDR/coopvpn-vpn](https://github.com/OGDR/coopvpn-vpn)
- **PKGBUILD:** [OGDR/coopvpn-vpn-git](https://github.com/OGDR/coopvpn-vpn-git)

**Both repositories are required.** If you haven't already cloned the application source repository, clone it first.

## Installation

### 1. Install build dependencies

    sudo pacman -S --needed base-devel git

### 2. Clone the application source

    git clone https://github.com/OGDR/coopvpn-vpn.git

### 3. Clone the PKGBUILD repository

    git clone https://github.com/OGDR/coopvpn-vpn-git.git
    cd coopvpn-vpn-git

### 4. Build and install

    makepkg -si

The PKGBUILD uses the CoopVPN source repository to build the application and create the installable package.

## Supported Distributions

- Artix Linux (built and tested)
- Arch Linux

## Uninstall

    sudo pacman -R coopvpn-vpn-git

## License

AGPL-3.0


## Screenshots

### CoopVPN on Artix Linux

![CoopVPN desktop](BitmaskCoopVpn.png)

### Disconnected

![CoopVPN disconnected](BitmaskCoopVpn2.png)

### Connected

![CoopVPN connected](BitmaskCoopVpn3.png)
