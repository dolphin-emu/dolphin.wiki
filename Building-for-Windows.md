## Prerequisites
- Windows 7 SP1 or higher, 64-bit version
- [Visual Studio 2019](https://www.visualstudio.com/downloads/)
  - You can use any edition of VS (Community Edition is free)
  - Easiest to just choose "Desktop development with C++" workload
  - However, minimum required to get source and build are:
    - Git for Windows (Note: [The standalone git installer](https://git-scm.com/download/win) is more recent and is compatible with VS)
    - C++ core features
    - Latest MSVC C++ build tools (x64/x86 and/or ARM64)
    - Latest Windows SDK
  - Recommended for development / debugging (included in workload)
    - Just-In-Time debugger
    - C++ profiling tools (pulls in graphics debugging features)
    - Test Adapter for Google Test

## Get and Build Dolphin
### Clone
* Windows requires pulling in some submodules, so use `git clone --recursive` to clone dolphin from the main repo or your fork.

### Building
1. Open Source/dolphin-emu.sln.
2. Select the target you'd like to build:  
  ![Target Example](https://raw.githubusercontent.com/wiki/dolphin-emu/dolphin/vs-target.png)
3. Press F7 or choose Build > Build Solution from the menu bar.