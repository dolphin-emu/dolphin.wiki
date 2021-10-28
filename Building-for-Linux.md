## Prerequisites
* Git
* Curl
* CMake, version 3.10 or newer for Dolphin 5.0-10149 and newer.
* C++ compiler, with C++17 support (e.g. GCC 7+, Clang 5+) for Dolphin 5.0-10149 and newer.

## Additional Dependencies Examples

### For Ubuntu 20.04+ with Dolphin versions ~5.0-13001 or newer
`sudo apt install git cmake ffmpeg libavcodec-dev libavformat-dev libavutil-dev libswscale-dev libevdev-dev libudev-dev libxrandr-dev libxi-dev libpangocairo-1.0-0 qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools qtbase5-private-dev`

### Other Debian based (Debian, Kali, etc.):
`sudo apt install git cmake ffmpeg libavcodec-dev libevdev-dev libusb-1.0-0-dev libavformat-dev libswscale-dev libsfml-dev libminiupnpc-dev libmbedtls-dev curl libhidapi-dev libpangocairo-1.0-0 libgtk2.0-dev libbluetooth-dev qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools qtbase5-private-dev libudev-dev portaudio19-dev`

### Troubleshooting

Your build may fail in some cases on Ubuntu 18.04 and/or some of its forks.
In that case try the following:
`sudo apt remove liblzma-dev libzstd-dev`
You can reinstall them after Dolphin builds successfully if you like.

## Checkout Dolphin
1. Create a directory to store Dolphin in
2. `cd` into that directory
3. `git clone https://github.com/dolphin-emu/dolphin .`
4. Wait for the checkout to finish
5. `git submodule update --init Externals/mGBA` (as of July 2021, Dolphin integrates mGBA, this step is needed to pull it into the build)
6. `git pull --recurse-submodules` (if you've cloned Dolphin previously in this folder, this line will make sure everything is updated)

## Building
### Global Build
```bash
mkdir build && cd build

cmake ..

make -j$(nproc)

sudo make install #optional, to install Dolphin
```

### Local Build
```bash
mkdir build && cd build

cmake .. -DLINUX_LOCAL_DEV=true

make -j$(nproc)

ln -s ../../Data/Sys Binaries/
```

### Portable Build
```bash
mkdir build && cd build

cmake .. -DLINUX_LOCAL_DEV=true

make -j$(nproc)

cp -r ../Data/Sys/ Binaries/

touch Binaries/portable.txt
```

### Distributable .deb Package
following instructions at [the PR this feature was implemented](https://github.com/dolphin-emu/dolphin/pull/10170):
```bash
mkdir build && cd build

cmake -DCPACK_PACKAGE_CONTACT="Your Name Here" .. #you're responsible for what you distribute

make -j$(nproc)

cpack -G DEB
```

## Externally Managed Packages
On some distributions of Linux, package maintainers provide unmodified builds of Dolphin. These are listed below:

- [Ubuntu](https://launchpad.net/~dolphin-emu/+archive/ubuntu/ppa) **as of the time of this writing, 16.04 and 18.04 only**
- [Debian](https://packages.debian.org/buster/games/dolphin-emu) **uses a highly outdated 5-year-old build**
- [Arch Linux](https://aur.archlinux.org/packages/dolphin-emu-git/)
- [Fedora](https://apps.fedoraproject.org/packages/dolphin-emu) **Follows the latest beta version but isn't quite always caught up with the most recent**
- [OpenSUSE](https://software.opensuse.org/package/dolphin-emu)
- [Gentoo](https://packages.gentoo.org/packages/games-emulation/dolphin)
- [Flatpak](https://flathub.org/apps/details/org.DolphinEmu.dolphin-emu) **updated with latest "beta" versions**