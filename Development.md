## Compilation

### General Info

The binary will be placed in the `dist` directory.

The steps below will build the release-version. You can change value of the `DCMAKE_BUILD_TYPE` parameter to build different versions, with the possible options being: `Debug`, `Release`, `RelWithDebInfo` and `MinSizeRel`.

### Windows

1. Download and install [MSYS2](https://www.msys2.org/#installation).
2. Launch `MSYS2 UCRT64` from the startmenu.
3. Install dependencies:

    ```shell
    pacman -S mingw-w64-ucrt-x86_64-cmake
    pacman -S mingw-w64-ucrt-x86_64-gcc
    pacman -S mingw-w64-ucrt-x86_64-gdb
    pacman -S mingw-w64-ucrt-x86_64-allegro
    pacman -S mingw-w64-ucrt-x86_64-enet
    pacman -S mingw-w64-ucrt-x86_64-fluidsynth
    pacman -S mingw-w64-ucrt-x86_64-libmad
    ```

4. Perform build:

    ```shell
    cd <path-to-dune-dynasty-src>
    cmake -G Ninja -DCMAKE_BUILD_TYPE=Release .
    ninja
    ```

5. For packaging, you have to copy all required .dll files to the `dist` folder. To do this, simply call the following script:

    ```shell
    /scripts/copy-dlls.sh
    ```

### Debian, Ubuntu

1. Install dependencies:

    ```shell
    sudo apt -y install build-essential cmake liballegro5-dev libenet-dev libmad0-dev libfluidsynth-dev fluidsynth
    ```

2. Perform build:

    ```shell
    cmake -DCMAKE_BUILD_TYPE=Release .
    make
    ```

3. When packaging, there is the problem, that the fluidsynth-library is called `libfluidsynth2` on some distributions, and `libfluidsynth3` on others. To mitigate, call this script, which will copy the library-file to `dist/libs` and patch the executable to use the inlcuded library instead:

    ```shell
    /scripts/copy-libs.sh
    ```

### MacOs

Check out this fork of _Dune Dynasty_ explicitly for MacOS:  
[https://github.com/YuriyGuts/dunedynasty-macos](https://github.com/YuriyGuts/dunedynasty-macos)