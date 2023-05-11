_Dune Dynasty_ supports the following music sources:

- Midi (using your machine's default Midi device)
- Adlib (built-in emulation)
- FluidSynth (General Midi via SoundFonts)
- Various External music sets ([see below](#external-music-sets))

By default, _Dune Dynasty_ will randomly mix music from all these sources. You can disable any sources in the game's "__Options and Extras__"-menu.

There you will also find a __Jukebox__ to listen to all available songs from all available sources.

## Midi

_Dune Dynasty_ can play music via the system MIDI output on Windows and Linux (ALSA). If you use [Timidity++] as an ALSA sequencer client on Linux you should start it with smaller buffer sizes to avoid the "drunk drummer" problem:

```txt
timidity -iA -B 4,8
```

## FluidSynth

FluidSynth allows playing music via a specified SoundFont. You will need
to set the `sound_font` path in the [configuration file](#configuration) to an
appropriate sound font (.sf2) file, e.g.

```ini
[audio]
sound_font=/usr/share/sounds/sf2/FluidR3_GM.sf2
```

Popular SoundFonts are e.g.:

- [Timbres of Heaven](https://midkar.com/soundfonts/index.html)
- [Arachno Soundfont](https://www.arachnosoft.com/main/soundfont.php)

## External music sets

_Dune Dynasty_ can play various external music sets, e.g. recordings of the original PC or Sega Mega Drive soundtrack, music from different Dune games like _Dune 2000_ or Cryo's 1992 _Dune_, or even the motion picture soundtracks.

Each of these have their own subdirectory in the `music` directory. Instructions and download/purchase links are provided below and in the respective `FILELIST.TXT` files.

Here is a list of supported Music packs:

- Original _Dune II_ (PC) music:
  - [rcblanke's SC-55 recording](https://www.vogons.org/viewtopic.php?t=33823&start=42)
  - [ShaiWa's MT-32 recording](https://dune2k.com/Download/783)
  - [Dune II - The Maker Adlib recording](https://dune2themaker.fundynamic.com/downloads/mp3adlib.zip)
  - [Dune II - The Maker MT-32 recording](https://dune2themaker.fundynamic.com/downloads/mp3mt32.zip)
  - [Dune II - The Maker SC-55 recording](https://dune2themaker.fundynamic.com/downloads/mp3sc55.zip)
- [___Dune II___ Sega Mega Drive music](http://nyerguds.arsaneus-design.com/dune/dunesega/)  
  Mostly different songs from PC version, but also ___very___ good!
- ___Dune 2000___ game music  
  Unfortunately, this game cannot be purchased anymore at the moment.
- ___Dune___ (1992) game (by Cryo) music by Stéphane Picq and Philippe Ulrich:  
   The excellent award-winning soundtrack for _Dune II_'s predecessor - the 1992 _Dune_ game by _Cryo_. It is very atmospheric, and makes _Dune II_ a much more relaxing and chill experience. Two versions are supported:
 
  - [Adlib Gold recording by DOS Nostalgia](https://www.dosnostalgia.com/?p=542)
  - ___Spice Opera___ by Exxos  
     A remastered CD release of the soundtrack. Unfortunately it is not available for purchase anymore (but Google might be your friend here).

- ___Dune (1984)___ Original Motion Picture Soundtrack by Toto and Brian Eno  
  Seems to be only available on CD. Purchase e.g. from [amazon.com](https://www.amazon.com/-/de/dp/B000006YDD/) or [amazon.de](https://www.amazon.de/Dune-Toto/dp/B000006YDD/) and rip files to MP3.
- ___Dune: Part One (2021)___ Original Motion Picture Soundtrack by Hans Zimmer  
  Purchase e.g. from [amazon.com](https://www.amazon.com/music/player/albums/B09F1Y3NCK/) or [amazon.de](https://www.amazon.de/music/player/albums/B09F2HWHGJ).
- ___Dune: Part One (2021)___ "The Dune Sketchbook" soundtrack by Hans Zimmer  
  Purchase e.g. from [amazon.com](https://www.amazon.com/music/player/albums/B09C3YS6DX) or [amazon.de](https://www.amazon.de/music/player/albums/B09C3YZZPW).

In addition to enabling/disabling music sets (via the game's "Options and Extras" menu), you can also disable individual songs from music sets. You have to do this by editing your config-file.

Example: If you want to include Dune 2000 music, but exclude "Robotix":

```ini
[music/dune2000]
ROBOTIX=0
```