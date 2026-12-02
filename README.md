# vscpl1drv-vectorxl
VSCP level I driver for Vextror XL CAN

Copyright (C) 2000-2020 Ake Hedman, Grodans Paradis AB - MIT license.

[![License](https://img.shields.io/github/license/grodansparadis/vscpl1drv-vectorxl)](LICENSE)
[![Windows build](https://github.com/grodansparadis/vscpl1drv-vectorxl/actions/workflows/windows-build.yml/badge.svg)](https://github.com/grodansparadis/vscpl1drv-vectorxl/actions/workflows/windows-build.yml)
![Platform](https://img.shields.io/badge/platform-Windows-blue)
![Build system](https://img.shields.io/badge/build-CMake-blue)

## Dependencies

- CMake 3.14 or newer and Git. CMake downloads the pinned VSCP source at configure
  time; no submodule initialization is needed.
- The Vector XL Driver Library SDK for the target architecture, including
  `vcand.h` and its CAN driver library (`vcandm32` for 32-bit or `vcandm64` for
  64-bit builds).
- A Windows C/C++ toolchain supported by the installed Vector SDK.

## Build

From a Visual Studio Developer Command Prompt, configure with the path to the
Vector XL Driver Library SDK:

```powershell
cmake -S . -B build -A x64 -DVECTOR_XL_SDK_ROOT="C:/path/to/Vector/XL/Driver/Library"
cmake --build build --config Release
```

For a 32-bit build, replace `-A x64` with `-A Win32`. If the SDK layout is not
detected automatically, pass `-DVECTOR_XL_INCLUDE_DIR=...` and
`-DVECTOR_XL_LIBRARY=...` when configuring.

The driver DLL is produced in the selected build configuration directory.

The GitHub Actions workflow builds the x64 driver on pushes, pull requests, and
manual runs. It uploads the DLL and import library as the
`vscpl1drv-vectorxl-windows-x64` artifact.
