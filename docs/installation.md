## Recommended Setup
- 64-bit Windows 10/11 PC, or a 64-bit Linux system (For Windows and Linux users)
- A modern dual-core processor
- 4 GB of RAM
- Around 100 MB of free space

## Requirements
- Anything from the last 2 decades

## Building from source

**Windows** - run `build_standalone.bat`. Produces `gaug.exe`.

**Linux** - run `./build_linux.sh` (needs `gcc`/`clang` and `pkg-config`).
If GTK3 development files are installed (`pkg-config gtk+-3.0` succeeds),
the GUI backend is included automatically; otherwise the CLI builds
without GUI support. Produces `./gaug`.

**Android** - run `./build_android.sh` with `ANDROID_NDK_HOME` (or
`ANDROID_NDK_ROOT`) set. Produces `libgaug.so` per ABI plus a JNI entry
point `Java_com_gaug_Gaug_runString`. HTTP requests and GUI are not
supported on Android; everything else (VM, interpreter, libraries,
file I/O via app storage) works.