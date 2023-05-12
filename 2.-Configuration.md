Just as the data-files, the configuration file `dunedynasty.cfg` will be read from one of two places:

 1. In the same directory as the dunedynasty executable.

 2. In a personal data directory. This is the default behaviour - meaning `dunedynasty.cfg` will be created here on initial launch.

    On Unix the configuration file is located at:  
    `~/.config/dunedynasty/dunedynasty.cfg`

    On Windows 32bit, this will be something like:  
    `C:\users\<your user>\Application Data\Dune Dynasty\dunedynasty.cfg`

    And on Windows 64bit it will be:  
    `C:\users\<your user>\AppData\Roaming\Dune Dynasty\dunedynasty.cfg`

See the sample file `dunedynasty.cfg-sample` for a list of configuration
options.  You can modify the existing `dunedynasty.cfg` file or
replace it with `dunedynasty.cfg-sample`.

## Portable mode

If you place `dunedynasty.cfg` in the same directory as the dunedynasty executable, _Dune Dynasty_ will operate in portable mode - keeping everything (e.g. savegames) inside the install directory.

## Video Settings

Display mode and resolution can be changed in the game's "Options and Extras" menu. The game initially launches in _Fullscreen Window_ mode (using your Desktop-resolution).

You might want to increase or decrease the scaling factors of the menubar, sidebar and viewport. You can do this in-game in the __Game Control__ menu.