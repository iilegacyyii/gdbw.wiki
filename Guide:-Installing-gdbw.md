# Guide: Installing gdbw

> [!IMPORTANT]
> Before building or installing gdbw, ensure you have installed the Windows Debugging Tools on your system. You may run into strange unexpected behaviours otherwise. (The dll's shipped with windows OOTB are outdated)
>
> The installer is at **Step 2** of this guide: https://learn.microsoft.com/en-us/windows-hardware/drivers/download-the-wdk



This guide is in two parts:
- [Install from Release](#installing-gdbw-from-release-build)
- [Build from source](#building-gdbw-from-source)

## Installing gdbw from Release Build

1. Download the latest release from https://github.com/iilegacyyii/gdbw/releases
2. Extract all files into a directory of your choice (e.g. `C:\Tools\gdbw`)
3. Run `install.ps1`, this copies required Windows SDK dlls to the installation directory.
3. (optional) Add gdbw as an alias in your powershell profile (e.g. `Set-Alias -Name gdbw -Value C:\Tools\gdbw\gdbw.exe`)

Try it out with `gdbw.exe -c cmd.exe`, you should see something like this:
<img width="1051" height="873" alt="image" src="https://github.com/user-attachments/assets/4fac7e75-4b3c-4b85-88b4-83008245e597" />

## Building gdbw from Source

Before building, [please ensure you have the WDK installed](#guide-installing-gdbw)

1. Clone the repository (main branch is stable, dev is nightly)
```bash
git clone https://github.com/iilegacyyii/gdbw.git --branch main
```
2. Open the solution (`gdbw.sln`) in Visual Studio
3. Select your build mode (Debug/Release)
4. Press build (CTRL+B)

> [!NOTE]
> There is a post-build event which will copy the built executable into the repository root, ensure you test *that* one, NOT the executable in `x64/<BuildType>/`

That's all! You should be good to go with your own debug/release build :\)

Now follow the steps in [Installing from Release Build](#installing-gdbw-from-release-build)