<img src="assets/icon.svg" width="64" height="64" alt="">

# blotch

[![Written in Blood](https://img.shields.io/badge/written_in-Blood-8B0000)](https://github.com/anomalyco/blood)

Created in [T3 Code](https://t3.codes).

A desktop notch written in [Blood](https://github.com/anomalyco/blood), for the top of a Windows or Linux screen.

[![blotch showing agent limits, controlling Spotify and matching three wallpapers](docs/demo.webp)](docs/demo.mp4)

## Install on Windows

blotch runs on 64-bit Windows 10 and 11, on a processor with AVX2 (from about 2013 or later). In PowerShell:

```powershell
irm https://raw.githubusercontent.com/syedukkashah/blotch/master/install.ps1 | iex
```

This downloads the latest release into `%LOCALAPPDATA%\blotch`, starts it, and makes it start with Windows. It does not need an administrator. The first time it runs, blotch asks for a shortcut that shows and hides it.

- **Update:** blotch does this by itself, see [Updates](#updates).
- **Uninstall:** this keeps the settings in `%APPDATA%\blotch`.

  ```powershell
  powershell -ExecutionPolicy Bypass -File "$env:LOCALAPPDATA\blotch\install.ps1" -Uninstall
  ```

### Build it yourself

The build tools take several gigabytes. A blotch you build does not update itself: quit it, then run `git pull` and `build.ps1` again.

1. Install Git, LLVM and Microsoft's C++ build tools. In PowerShell:

   ```powershell
   winget install Git.Git
   winget install LLVM.LLVM
   winget install Microsoft.VisualStudio.2022.BuildTools --override "--quiet --wait --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
   ```

2. Install Blood 0.0.22, the language blotch is written in:

   ```powershell
   Invoke-WebRequest https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.ps1 -OutFile install-blood.ps1
   powershell -ExecutionPolicy Bypass -File install-blood.ps1 -Version 0.0.22
   ```

3. Open a new PowerShell window, so that it finds the new programs. Then download blotch, build it and start it:

   ```powershell
   git clone https://github.com/syedukkashah/blotch
   cd blotch
   powershell -ExecutionPolicy Bypass -File build.ps1
   .\blotch.exe
   ```

Keep the folder where it is: `blotch.exe` needs the `assets` folder beside it.

## Install on Linux

blotch needs an x86-64 processor with AVX2 (from about 2013 or later), a Vulkan driver, and a system about as new as Ubuntu 24.04, Fedora 40 or Debian 13.

```sh
curl -fsSL https://raw.githubusercontent.com/syedukkashah/blotch/master/install.sh | sh
```

This downloads the latest release into `~/.local/share/blotch`, starts it, and makes it start with the desktop. It does not need root.

- **Shortcut:** let the desktop run `~/.local/bin/blotch --toggle`. On GNOME the installer offers to set that up.
- **Sway and Hyprland:** they do not start programs by themselves, so the installer prints the line to add to their settings.
- **Update:** blotch does this by itself, see [Updates](#updates).
- **Uninstall:** this keeps the settings in `~/.config/blotch`.

  ```sh
  curl -fsSL https://raw.githubusercontent.com/syedukkashah/blotch/master/install.sh | sh -s -- --uninstall
  ```

To build it yourself instead, clone it. The installer then builds blotch first. It installs any packages that are missing with `apt`, `dnf` or `pacman`, and puts the graphics library into `/usr/local`, so it asks for your password:

```sh
git clone https://github.com/syedukkashah/blotch && cd blotch && ./install.sh
```

On KDE, Sway, Hyprland and other desktops with layer-shell, blotch is a panel between the wallpaper and the apps. On GNOME and on X11 it asks the window manager for the same place. There is no notification-area icon on Linux.
