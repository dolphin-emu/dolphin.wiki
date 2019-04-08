## Prerequisites

- Git
- CMake

## Dependencies
on Debian:

`apt install git cmake ffmpeg libavcodec-dev libevdev-dev libusb-1.0-0-dev libavformat-dev libswscale-dev libsfml-dev libminiupnpc-dev libmbedtls-dev curl libhidapi-dev libwxbase3.0-dev libwxgtk3.0-dev libpangocairo-1.0-0 libgtk2.0-dev libbluetooth-dev qt5-default qtbase5-private-dev libudev-dev`


## Checkout Dolphin

1. Create a directory to store dolphin in
2. `cd` into that directory
3. `git clone https://github.com/dolphin-emu/dolphin .`
4. Wait for the checkout to finish

## Building

1. `mkdir build && cd build`
2. `cmake ..`
3. `make`

It's strongly recommended to perform a global installation via `sudo make install`.

## Externally Managed Packages

On some distributions of Linux, package maintainers provide unmodified builds of Dolphin. These are listed below:

- [Ubuntu](https://launchpad.net/~dolphin-emu/+archive/ubuntu/ppa)
- [Debian](https://packages.debian.org/stretch/games/dolphin-emu)
- [Arch Linux](https://aur.archlinux.org/packages/dolphin-emu-git/)
- [Fedora](https://apps.fedoraproject.org/packages/dolphin-emu)
- [OpenSUSE](https://software.opensuse.org/package/dolphin-emu)
- [Gentoo](https://packages.gentoo.org/packages/games-emulation/dolphin)
- [Flatpak](https://flathub.org/apps/details/org.DolphinEmu.dolphin-emu)