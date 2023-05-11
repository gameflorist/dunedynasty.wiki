# Installation

You will need the `\*.PAK` data files from the EU v1.07 release of _Dune II_. See the file [data/FILELIST.TXT](/dist/data/FILELIST.TXT) for a complete list of needed files.

Place them into one of the following places:

 1. In a directory named `data` next to the dunedynasty executable.
    This is the simplest option.

 2. In your personal data directory.
    The location depends on your operating system.

    On Unix, this will be `~/.local/share/dunedynasty/data`.

    On Windows 32bit, this will be something like:  
    `C:\users\<your user>\Application Data\Dune Dynasty\data`

    And on Windows 64bit it will be:  
    `C:\users\<your user>\AppData\Roaming\Dune Dynasty\data`

Once the data files are in place, you may start the game by running
`dunedynasty.exe` or `dunedynasty`.

On Linux you will also have to install the libraries __Dune Dynasty__ depends on:

```shell
sudo apt install liballegro5.2 liballegro-acodec5.2 liballegro-image5.2 libenet7 libfluidsynth3 libmad0 libgl1
```

If `libfluidsynth3` is not available on your distribution, try `libfluidsynth2` instead.