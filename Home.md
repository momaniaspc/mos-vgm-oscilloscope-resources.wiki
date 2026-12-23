# My VGM Oscilloscope View Resources *WIP* 
### _**Check out the old [Google Doc](https://docs.google.com/document/d/e/2PACX-1vRfAMjqIPuyjfmBsirrz4swJvcBiHFHVT622L2W-tz9pKdCArZeP4Sb3O3Mo06VXmVaE1qxLnHixIkv/pub) too!**_

This wiki contains the software and sites I personally use to make my oscilloscope views.\
In order to make one, you'll need music files, a way to separate the channels/stems, and then the software to visualize them.

Any sites or programs that I haven't downloaded from yet/used will have an asterisk [*] next to the name.\
If you know of any other software/websites I could add here, let me know! Having more options ain't a bad thing!

## Oscilloscope Visualization Software

| Software | Note |
| :---: | --- |
| [Corrscope](https://github.com/corrscope/corrscope)  | This is the app I use to render every visualization. |
| [SidWizPlus](https://github.com/maxim-zhao/SidWizPlus)* | I haven't tried this one out yet, but after reading the page for it, it seems very interesting. |

## Editing Software

| Software | Note |
| :----------------------: | --- |
| [Davinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve) | I use this to edit the layout in my videos and for editing stems normally.|
|[Audacity](https://www.audacityteam.org/download/) | I use this whenever I need to edit audio a little more heavily (effects, frequency passes, vocal isolation, etc.)|
| [Tenacity](https://codeberg.org/tenacityteam/tenacity) | A fork of Audacity I've used in the past, back when security was a concern for the original program. |

All 3 of these annoy me in their own little ways.

## Audio File Websites/Resources

### Sequenced Music 
You'll need the original files in order to get the stems.
| Website | System | Note |
| :---: | :---: | --- |
| [Zophar.net](https://www.zophar.net/music) | Multisystem | Usually has the required files I need. Has both sequenced and streamed game rips.|
| [HCS64](https://vgm.hcs64.com/) | Multisystem | Yeah so this website kinda has All the music. New and old games alike (even PC). Only has the in game files used. |
| [VGM Rips](https://vgmrips.net/packs/) | Multisystem | Has music for everything ripped with the .vgm/.vgz file format. Think Sega Genesis and 80s/early 90s arcade systems. I use this to download single track files. |
| [CaitSith2's PSF page](https://www.caitsith2.com/psf/index.htm)* | PS1 | Index of PSF files. |
| [SMW Music - SMW Central](https://www.smwcentral.net/?p=section&s=smwmusic) | SNES | Custom SNES music made by fans.|
| [CPS-3 Arcade Midis](https://drive.google.com/file/d/19QrxR8wQyREy_pwFatGrjXvFfOQ2Z7Kv/view) ([Street Fighter 3 SF2 Fix](https://drive.google.com/drive/folders/1m_nQMi_XsyJAlSiT_q7O1rqwuU82em-P?usp=drive_link)) | Multisystem | Midi conversions of CPS-3 arcade game music by [citation needed]. The SF3 fix only seems to be needed sometimes. |
| [Cave Story Music](https://www.cavestory.org/download/music.php) | PC | Original Cave Story module files. |
| [Chiptune Up!](http://2a03.free.fr/)* | NES | Custom NES music made by fans. |
| [Chip Music](https://chipmusic.org/music)* | NES |  ^^ |
| [Battle of the Bits](https://battleofthebits.com/browser/EntryByFormat/nsf/)* | NES | ^^ |
| [CVGM](https://www.cvgm.net/demovibes/)* | Multisystem | Custom video game music for various platforms (unsure if you can download songs yet). |

### Tracker Modules
| Website | Note |
| :---: | --- |
| [The Mod Archive](https://modarchive.org/index.php) | Hosts a lot of them. My main source. |
| [Amiga Music Preservation](https://amp.dascene.net/home.php) | Very similar to TMA. |
| [Lemon64 - Music](https://www.lemon64.com/music/)* | Commodore 64 music. | 
| [Mod Land](https://ftp.modland.com/pub/modules/)* | Whole buncha random shit in here. Maybe you'll find something cool. |

### Streamed Music
| Website | Note |
| :---: | --- |
| [KHInsider](https://downloads.khinsider.com/) | Has a lot of VGM in both MP3 and FLAC. Even has uploads of CDs! Almost 0 Sonic music, though. |
| [Sitting on Clouds](https://www.sittingonclouds.net/) | It's a bit buggy, and you can't download individual tracks, but it has a lot of music. |
| [Folksoundomy: Game Soundtracks](https://archive.org/details/folksoundomy_gamesoundtracks?tab=collection)* | On the Internet Archive. |
| [Rock Band Multitrack Stems](https://docs.google.com/spreadsheets/d/1afPMWrbg8XYqn8EceF3-Muf5Pu98nGjgUjp3y9EGsdA/edit?gid=1446392575#gid=1446392575) | Self-explanatory. |
| [Remixpacks Stems Index](https://docs.google.com/spreadsheets/d/1BtUSgPffbcaW4bMuGClYi8FGvaYmYyc1p4SkfpNty-U/edit?gid=0#gid=0)* | Stems of non-vgm music. |

# Audio Players and Splitters
### [Foobar2000](https://www.foobar2000.org/)
Foobar is a great program to start with, but there are also better options. You'll need certain components for it to separate stems.\
I suggest you grab both the 32-bit and 64-bit versions.

| Components | Note |
| :---: | --- |
| [Video Game Music Decoder](https://www.foobar2000.org/components/view/foo_input_vgel)* | Combination of the 2 under this. Player only, it seems. |
| [Game Emu Player](https://www.foobar2000.org/components/view/foo_gep) | 32-bit only. A jack-of-all-trades. Supports a good amount of systems. |
| [foo_input_vgm](https://ux.getuploader.com/foobar2000/download/248) | Generally for Sega consoles. Pairs well with vgmrips. qvgmsplit is easier and faster to use. |

You can check out more components [here](https://www.foobar2000.org/components/tag/game+music). Not all of them can split files, but having a regular player is useful too.

### Standalone Audio Format to .WAV Splitters
Some of these can play music alongside splitting them. Some cant.
| Program | System | Note |
| :---: | :---: | --- |
| [Multidumper](https://github.com/maxim-zhao/multidumper) | Multisystem | _**Command line only.** Not a player._ As of now this is my go-to for SNES tracks, but it can do .VGM, NES, and GB(C) too. Apparently the .vgm aspect is outdated. |
| [qvgmsplit](https://github.com/nyanpasu64/qvgmsplit)| Multisystem | _Not a player._ My main program for splitting .VGM files. |
| [Audio Overload](https://www.bannister.org/software/ao.htm)* | Multisystem | MacOS only... kinda. The current version is Mac only, but there is a very old Windows version available. Don't bother with it. |
| [VG Music Studio](https://github.com/Kermalis/VGMusicStudio) | GBA, DS, Wii (apparently) | My go-to for DS, and mostly GBA. Quite tedious to export wavs, but you get used to it. SDATs are required for DS. |
| [agbplay](https://github.com/ipatix/agbplay) | GBA | Typically what I use for GBA. Supports Sammy audio engine games. |
| [Duckstation w/ Multi Channel Export](https://infu.mmm.page/music-software-ps1-nerdy#b-417275) | PS1 | This is a "custom" version of the Duckstation emulator that will dump every audio channel into separate wavs instead of just one. The link goes to a guide by INFU on how to compile this version on your own. If you _really_ can't figure it out, contact me on Discord and I can just give you a pre-compiled version. |
| [SPCPlay](https://github.com/dgrfactory/spcplay) | SNES | Most likely the highest accuracy SNES player here. Has many options, like disabling channel envelopes. It exports WAVs in an odd manner, causing them to not line up very well, however.|


### MIDI Stuff
I don't know how to use FL Studio yet, so I've been using other programs to deal with MIDI. Just use an actual DAW for editing and exporting, lol.
| Program |  Note |
| :---: | --- |
| [VGMTrans](https://github.com/vgmtrans/vgmtrans) | This program takes games (or the music files) and lets you convert the music to MIDI and sf2/dls. I don't export to MIDI very much these days, but this is **the** program to do it with. It even has GBA and DS support. Results vary heavily depending on the system. |
| [KeppyMidiConverter](https://github.com/froggie3/KMC) |  A regular MIDI player with sf2/dls support. Surprisingly hard to find something like this. Exporting single MIDI channels is annoying, but that's what OmniConverter is for. |
| [OmniConverter](https://github.com/BlackMIDIDevs/OmniConverter) |  This is able to convert MIDI channels into separate WAVs. It doesn't actually play MIDI, though. That's what KeppyMidiConverter is for. |
| [SynthFont 1](https://www.synthfont.com/) | MIDI | It's a _very_ clunky program, but I've used it a lot to convert to WAVs in the past. |

Check out the [vgmdocs](https://loveemu.github.io/vgmdocs/) by loveemu for _**way**_ more options to convert to MIDI. \
If those somehow aren't enough for you, check out the software ValleyBell created for MIDI conversion [here](https://github.com/ValleyBell/MidiConverters).

# Tracker Stuff
| Program | Note |
| :---: | --- |
| [Furnace](https://github.com/tildearrow/furnace) | A multi-system chiptune tracker. It can do multi-channel export as well. Doesn't allow importing regular game music files, though. I'll use this for user-created chiptune covers. |
| [DN-Famitracker](https://github.com/Dn-Programming-Core-Management/Dn-FamiTracker) | Similarly to Furnace, it's a tracker made specifically for NES/Famicom music. Same use case. |
| [OpenMPT](https://openmpt.org/) | A general tracker. I use this to export any modules I find. |
| [xmplay](https://support.xmplay.com/) | A standard music player with tracker support. I use this to get background footage of its tracker roll. |

# N64
Don't. Just don't bother with this system yet, lmfao. Unless you can edit MIDI well, I don't think it's worth it. \
I'm putting these here regardless.
| Program | Note |
| :---: | --- |
|[N64 Tools Suite](https://github.com/jombo23/N64-Tools)| Contains multiple tools for extracting MIDI from N64 music (among other things). The results are not good from what I've tried. |
| [Tracker64](https://github.com/M0liusX/tracker64)* | IDK TBH -_- |
