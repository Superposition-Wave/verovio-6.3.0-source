# Verovio 6.3.0 — LGPL-3.0-only Corresponding Source & `verovio.dll` Build Guide

This repository hosts the **unmodified upstream source code of Verovio `version-6.3.0`**
(origin: <https://github.com/rism-digital/verovio/tree/version-6.3.0>), licensed under the
**GNU Lesser General Public License v3.0 only (`LGPL-3.0-only`)** — see `COPYING` and `COPYING.LESSER`.

It is maintained by **Superposition-Wave** to guarantee continuous availability of the
Corresponding Source and build instructions for the dynamically loaded `verovio.dll`
distributed with **Superposition (SP)**.

## Building a Drop-In Replacement `verovio.dll` (Windows x64, MSVC `/MT`)

Superposition loads `gdextension/bin/verovio.dll` dynamically at runtime via `LoadLibraryW` +
`GetProcAddress` (zero static linking) using the standard Verovio C API (`vrvToolkit_*`).

### Prerequisites
- Visual Studio 2022 / 2026 (MSVC x64 C++20 compiler)
- CMake >= 3.20

### Build Commands (PowerShell)
```powershell
cmake -S cmake -B build-dll -G "Visual Studio 17 2022" -A x64 `
  -DBUILD_AS_LIBRARY=ON `
  -DBUILD_SHARED_LIBS=ON `
  -DCMAKE_MSVC_RUNTIME_LIBRARY="MultiThreaded"
cmake --build build-dll --config Release --parallel
```

### Replacing `verovio.dll` in Superposition
1. Locate the compiled `verovio.dll` in `build-dll/Release/`.
2. Replace `<Superposition_Install_Dir>/gdextension/bin/verovio.dll` with your built DLL.
3. Launch `SP.exe`.