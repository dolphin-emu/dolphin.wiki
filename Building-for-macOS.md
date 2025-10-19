> [!TIP]
> These docs are rather outdated; it is best to read the Linux version of the docs and adapt them to macOS as you read them in real time.

## Minimum macOS

macOS Catalina (10.15) or higher is required to build Dolphin. 

## Install Xcode

Xcode is required to build Dolphin. It can be installed from the Mac App Store or from [Apple's Developer portal](https://developer.apple.com/downloads).

After Xcode has been downloaded and installed, the active developer directory must be set with the following command:

```bash
sudo xcode-select -s /path/to/Xcode.app/Contents/Developer
```

**Note:** Make sure you have the correct version of Xcode installed with the macOS SDK for your OS version. For example, macOS 10.15 runs up to Xcode 12, and Xcode 12 only has the macOS 11 SDK. You can download other versions of Xcode and extract the macOS SDK to add to your existing Xcode installation if needed.

## Install Qt

Install Qt5 from the qt.io website

The offline installer can be found here. https://www.qt.io/offline-installers

When it comes to selecting components to install, select the Qt prebuilt components for MacOS.

<!-- 
> [!NOTE]
> Starting version 5.15, you must build Qt from source.[^1]
-->

[^1]: https://web.archive.org/save/https://download.qt.io/archive/qt/5.15/5.15.0/OFFLINE_README.txt

Export your Qt5_DIR to the folder in your Qt installation with Qt5Config.cmake in it ( this is usually `/<your_Qt_installation_folder>/<Qt_version>/clang_64/lib/cmake/Qt5` ) by entering in Terminal: `export Qt5_DIR=<path_to_Qt5Config>`

Append the Qt5_DIR to your PATH with `export PATH=$PATH:$Qt5_DIR`

If you plan to rebuild Dolphin in the future you'll probably want to update Qt5_DIR and PATH in your .bash_profile as well.
* Using double quotes: `echo "export Qt5_DIR=$Qt5_DIR" >> ~/.bash_profile`
* Using single quotes: `echo 'export PATH=$PATH:$Qt5_DIR' >> ~/.bash_profile`

## Checkout and Compile Dolphin

To checkout Dolphin's source:

```bash
git clone https://github.com/dolphin-emu/dolphin ~/dolphin-emu
cd ~/dolphin-emu
```

Pull the git submodules

```bash
git submodule update --init --recursive
```

Download and install [CMake](https://cmake.org/download/) if you don't have it.

To build with CMake (optionally verbose): 

```bash
mkdir -p build
cd build
cmake ..
make
```

#### CMake Notes

The `-j` option can be passed to `make` in order to compile multiple objects at once.
A good rule of thumb is number of CPU cores plus one. For example, on a quad core CPU `make -j5` would be a good choice. To use all threads available, run `make -j$(nproc)`.

You can execute `cmake -L` to view the options that Dolphin's CMake environment supports, as well as their current and possible settings.

If you have any problems compiling, use the verbose option (`make VERBOSE=1`) to give more detail. If you report a problem, at a minimum include the last screen-full of lines.

To have CMake specify a macOS SDK, add the following flags when calling CMake. Replace 10.XX with the macOS version number. The default location for Xcode to store the macOS SDK is: `/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/`

```
-DCMAKE_OSX_SYSROOT=<path_to_SDK>/MacOSX10.XX.sdk/ -DCMAKE_OSX_DEPLOYMENT_TARGET=10.XX
```

## Optional: Ninja

[Ninja](https://ninja-build.org/) is a replacement for Make which is a bit faster for a Dolphin-sized project and is worth considering if you intend to rebuild frequently.

After installing it, pass `-G Ninja` to CMake and use 'ninja' instead of 'make' (note that ninja is `-j` by default).

By default, Clang won't show color diagnostics when not invoked from a TTY, and Ninja buffers compiler output through a pipe to avoid interleaving issues.
To fix this, pass to CMake:

```
-DCMAKE_CXX_FLAGS="-Xclang -fcolor-diagnostics"
```

## Running Dolphin

After Dolphin is compiled, the .app bundle will be located at  `dolphin-emu/build/Binaries/Dolphin.app`. This can be copied to Applications if desired.

Or to run directly from the build folder:

```bash
open ./dolphin-emu/build/Binaries/Dolphin.app
```

## Keeping Up to Date

All you need to do to update to the latest Dolphin revision is the following:

```bash
cd ./dolphin-emu
git pull origin
cd build
cmake .. && make
```

### FAQ
## When building Dolphin, I get errors
If you are receiving this error:
```
CMake Error at Source/Core/DolphinQt/CMakeLists.txt:9 (find_package):
  By not providing "FindQt5.cmake" in CMAKE_MODULE_PATH this project has
  asked CMake to find a package configuration file provided by "Qt5", but
  CMake did not find one.

  Could not find a package configuration file provided by "Qt5" (requested
  version 5.9) with any of the following names:

    Qt5Config.cmake
    qt5-config.cmake

  Add the installation prefix of "Qt5" to CMAKE_PREFIX_PATH or set "Qt5_DIR"
  to a directory containing one of the above files.  If "Qt5" provides a
  separate development package or SDK, be sure it has been installed.
```

### Solution
If you have [Homebrew](https://brew.sh/) installed and you installed qt5 from there, you have to set up your $PATH correctly before running cmake.

To do this, executed:

```
export PATH="$(brew --prefix)/opt/qt@5/bin:$PATH"
```

You can verify whether or not this is the correct path by executing `brew info qt@5` and reading the output.