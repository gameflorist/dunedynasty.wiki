_Dune Dynasty_ supports various fan-made campaigns:

- [Dune 2 eXtended](http://forum.dune2k.com/topic/18360-dune-2-extended-project/)
- [MrFlibble's Alternate Scenarios](https://www.mediafire.com/file/9vs75nukou8o3wq/Dune2-MrFlibble%2527sAlternateScenarios.zip/file)
- [Stefan Henriks' Atreides campaign](http://arrakis.dune2k.com/downloads.html)
- [Super Dune II](http://forum.dune2k.com/topic/20065-super-dune-ii-classic/)

These should be placed in the existing subdirectories inside the `campaign` directory.

Click the arrows next to the __"The Building of a Dynasty"__ subtitle in the main menu to switch between campaigns.

You can also create your own campaigns.  A campaign should consist of
a `META.INI` file, a `REGIONX.INI` file for each playable House, where X
is the first letter of the House name, and a complete set of scenarios
for each House, named `SCENX001.INI` through `SCENX022.INI`.  See Stefan
Hendriks' Atreides Campaign (subfolder `shac`) as a simple example.

Each campaign can also contain custom balance tweaks, specified in
`PROFILE.INI` and `HOUSE.INI`.  Please refer to the sample files in the
campaign directory for more information.

Finally, the scenarios can either be distributed as loose INI files or
as a single PAK file.  Data stored in PAK files must be listed in `META.INI`.
See _MrFlibble's Alternative Scenarios_ (subfolder `mfas`) as a simple example of
scenarios stored in a PAK file.