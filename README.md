# tethys-builder

**Your PC copy of *Oddworld: Abe's Oddysee* or *Abe's Exoddus* in, a Sega
Saturn disc image out.** This repository holds the converter kits of the Tethys
project, one release per kit. It holds no source code and no game data.

Tethys is a port of both games to the Sega Saturn. Its engine is
[R.E.L.I.V.E.](https://github.com/AliveTeam/alive_reversing), the AliveTeam's
reverse-engineered reimplementation of the two games, retargeted onto Saturn
hardware with the [Saturn Ring Library](https://github.com/ReyeMe/SaturnRingLib).
A kit carries that engine already compiled, and converts the levels, the sound
and the films of the game **you own** into the disc.

## What you need

| | |
|---|---|
| **The game** | The PC version, installed (Steam or GOG) or the files of the retail CD. Buy it if you do not own it, links below. |
| **Python 3** | With Pillow and numpy: `python -m pip install pillow numpy` |
| **For the films only** | Windows, and ffmpeg (`winget install Gyan.FFmpeg`). The disc itself needs neither. |
| **Disk** | A disc with its films is about 450 MB for Oddysee and 700 MB for Exoddus; converting the films also needs temporary space, freed at the end. |

No compiler, no SDK, no git: the kit is self-contained.

| | Steam | GOG |
|---|---|---|
| *Oddworld: Abe's Oddysee* | [store.steampowered.com/app/15700](https://store.steampowered.com/app/15700/) | [gog.com](https://www.gog.com/en/game/oddworld_abes_oddysee) |
| *Oddworld: Abe's Exoddus* | [store.steampowered.com/app/15710](https://store.steampowered.com/app/15710/) | [gog.com](https://www.gog.com/en/game/oddworld_abes_exoddus) |

## Make a disc

1. Download the archive of the latest kit from the
   [Releases](../../releases) page and unpack it.
2. In the unpacked directory:

   ```
   python tethys_convert.py "<the directory the game is installed in>"
   ```

   For a Steam install that directory is, for example,
   `C:\Program Files (x86)\Steam\steamapps\common\Oddworld Abes Oddysee`.

The game and its language are read off your install: there is nothing to
choose. The disc comes out in `out/` as a `.cue` and a `.bin`. It took about
six minutes for Oddysee and eleven for Exoddus on the machine it was measured
on.

## The films

A disc made without films is complete and playable: every film cuts instantly.
To have them, convert your own once, before the disc (Windows, ffmpeg):

```
python tethys_films.py "<the directory the game is installed in>"
```

It takes from twenty minutes to an hour, and leaves the packs in the kit's
`films/` directory, where `tethys_convert.py` finds them by itself.
`python tethys_convert.py "<game dir>" --make-films` does both in one go.

## Use the disc

The image is `MODE1/2352`, a raw track, not a plain ISO.

- **ODE (SAROO, MODE, Fenrir ...)**: copy the `.bin` and the `.cue` together.
- **Burning**: burn the `.cue`, not the `.bin`.
- **Emulators**: Ymir, Kronos and Mednafen all take the `.cue`.

## Languages

| | |
|---|---|
| **Abe's Oddysee** | French, Spanish, English. One engine: your language is read from your own `AbeWin.exe` and written into it. |
| **Abe's Exoddus** | French, Spanish, English. One engine per language. |

An edition in another language (German, Italian ...) has never been run. For
Oddysee, `--lang en` makes an English disc from any install.

## What to expect

This is a port in progress, not a finished product. Each release says which
build of each game its engines are, what was verified and what was never run:
read it before you report a problem, and give the kit's date and the game's
edition when you do. [CHANGELOG.md](CHANGELOG.md) keeps the list.

**Abe's Exoddus is still experimental.** It is behind Oddysee: the frame rate
still drops in places, and that is not fixed yet.

## Licences

The converter scripts are the Tethys project's own code, under the MIT licence.
The engine in `engines/` is compiled from R.E.L.I.V.E., which carries no
licence, and links Sega's SGL. The film tools are under their own terms,
written in the kit beside them:
`ddv_extract.exe` is under the GNU GPL version 2 and its complete source is in
the kit (`tools/ddv_extract/source`), `masher_extract.exe` is MIT.

Oddworld, Abe's Oddysee and Abe's Exoddus belong to Oddworld Inhabitants. This
project is not affiliated with them, with Sega, or with the AliveTeam.
