## Prerequisites

- Windows Vista or higher, 64-bit version.
- You must install the [Windows 10 SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk) (even if you don't have win10)
- [Visual Studio 2015](https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx)
  - You can use any version of VS (Community Edition is free).
  - Recommended packages for installation:  
    ![Visual Studio Options](https://raw.githubusercontent.com/wiki/dolphin-emu/dolphin/vs-options.png)

## Get & Build Dolphin

### Cloning

1. Open the Team Explorer and choose "Clone" under "Local Git Repositories".
2. Enter repository URL as it appears on the [Github project page](https://github.com/dolphin-emu/dolphin)
3. Click Clone to start downloading.
4. Protips:
  - Enable NTFS compression on the root of your source directory.
  - Store the sources on the fastest disk as possible (e.g. fast SSD).

#### Cloning (Qt Dependencies)

If you want to build the DolphinQt project, and do not already have Qt SDK installed, you should get the required dependencies from a submodule provided for dolphin.  
In Team Explorer, go to Changes > Actions > Open Command Prompt and execute `git submodule update --init --recursive`.  
If you do not care about DolphinQt, you can just right click on the project and click "Unload Project".

### Building

1. Open Source/dolphin-emu.sln.
  - You can also find a link to this file in Team Explorer:  
    ![VS Open Solution](https://raw.githubusercontent.com/wiki/dolphin-emu/dolphin/vs-open-solution.png).
2. Select the target you'd like to build:  
  ![Target Example](https://raw.githubusercontent.com/wiki/dolphin-emu/dolphin/vs-target.png)
3. Press F7 or choose Build > Build Solution from the menu bar. 


## Keeping up to date

1. Go to the Team Explorer window and choose Pull.  
  ![VS Pull Example](https://raw.githubusercontent.com/wiki/dolphin-emu/dolphin/vs-git-pull.png)