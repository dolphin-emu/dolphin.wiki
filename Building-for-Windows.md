## Prerequisites

- [Visual Studio 2026](https://visualstudio.microsoft.com/vs/)
  - You can use any edition of VS (Community Edition is free)
  - Easiest to just choose "Desktop development with C++" workload
  - However, minimum required to get source and build are:
    - Git for Windows (Note: [The standalone git installer](https://git-scm.com/downloads) is more recent and is compatible with VS)
    - C++ core features
    - Latest MSVC C++ build tools (x64/x86 and/or ARM64)
    - Latest Windows SDK
    - C++ CMake tools for Windows
  - Recommended for development / debugging (included in workload)
    - Just-In-Time debugger
    - C++ profiling tools (pulls in graphics debugging features)
    - Test Adapter for Google Test

## Building

Once you have the prerequisites installed, you can open Visual Studio or open a Developer Command Prompt for Visual Studio to have the necessary environment set up for working with the source code.

You may then proceed with the clone instructions in the [Cloning](https://github.com/dolphin-emu/dolphin/wiki/Cloning) guide and build instructions in the [Building with CMake](https://github.com/dolphin-emu/dolphin/wiki/Building-with-CMake) guide.
