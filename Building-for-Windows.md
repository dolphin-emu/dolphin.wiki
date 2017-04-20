## Prerequisites

- Windows 7 or higher, 64-bit version
- [Windows 10 SDK, version 10.0.10586.212](https://developer.microsoft.com/en-us/windows/downloads/sdk-archive) (even if you don't have Windows 10) (Don't use a version newer than 10.0.10586.212, as Dolphin won't currently compile on them)
- [Visual Studio 2015](https://www.visualstudio.com/downloads/)
  - You can use any version of VS (Community Edition is free)
  - Recommended packages for installation:
    ![Visual Studio Options](https://raw.githubusercontent.com/wiki/dolphin-emu/dolphin/vs-options.png)

## Get and Build Dolphin

### Cloning

1. Open the Team Explorer and choose "Clone" under "Local Git Repositories".
2. Enter repository URL as it appears on the [GitHub project page](https://github.com/dolphin-emu/dolphin).
3. Click Clone to start downloading.
4. Protips:
  - Enable NTFS compression on the root of your source directory.
  - Store the sources on the fastest disk as possible (e.g. fast SSD).

### Qt Dependencies

* If you want to build the DolphinQt project, you should get the required dependencies from a submodule provided for Dolphin.
  + In Team Explorer, go to Changes > Actions > Open Command Prompt and execute `git submodule update --init --recursive`.
* If you do not care about DolphinQt, you can just right click on the project and click "Unload Project".

### Building

1. Open Source/dolphin-emu.sln.
  - You can also find a link to this file in Team Explorer:
    ![VS Open Solution](https://raw.githubusercontent.com/wiki/dolphin-emu/dolphin/vs-open-solution.png).
2. Select the target you'd like to build:
  ![Target Example](https://raw.githubusercontent.com/wiki/dolphin-emu/dolphin/vs-target.png)
3. Press F7 or choose Build > Build Solution from the menu bar.

## Keeping Up to Date

1. Go to the Team Explorer window and choose Pull.
  ![VS Pull Example](https://raw.githubusercontent.com/wiki/dolphin-emu/dolphin/vs-git-pull.png)