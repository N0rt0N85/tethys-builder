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
| **Python 3** | Tested with Python 3.11, with Pillow and numpy: `python -m pip install pillow numpy`. On Windows, install it from [python.org](https://www.python.org/downloads/) and tick *Add python.exe to PATH*; if `python` opens the Microsoft Store instead, type `py`. |
| **For the films only** | On Windows: ffmpeg (`winget install Gyan.FFmpeg`). Elsewhere: ffmpeg, gcc and wine, with the codec put in the wine prefix by `winetricks cinepak`. The disc itself needs none of them. |
| **Disk** | A disc is about 90 MB without its films, 450 MB with them for Oddysee and 700 MB for Exoddus. Making the films needs temporary space on top, freed at the end: see [The films](#the-films). |

No compiler, no SDK, no git: the kit is self-contained.

| | Steam | GOG |
|---|---|---|
| *Oddworld: Abe's Oddysee* | [store.steampowered.com/app/15700](https://store.steampowered.com/app/15700/) | [gog.com](https://www.gog.com/en/game/oddworld_abes_oddysee) |
| *Oddworld: Abe's Exoddus* | [store.steampowered.com/app/15710](https://store.steampowered.com/app/15710/) | [gog.com](https://www.gog.com/en/game/oddworld_abes_exoddus) |

## Make a disc

1. On the [latest release](../../releases/latest), download
   **`Tethys-kit-<date>.zip`** and unpack it. Not the two *Source code*
   archives GitHub adds to every release: they hold only this page.
2. Open a terminal in the unpacked directory (Windows: right-click inside the
   folder in Explorer, *Open in Terminal*). Once, install the two Python
   modules the conversion uses (the kit stops and says so if one is missing):

   ```
   python -m pip install pillow numpy
   ```
3. Then type:

   ```
   python tethys_convert.py "<the directory the game is installed in>"
   ```

   For a Steam install that directory is, for example,
   `C:\Program Files (x86)\Steam\steamapps\common\Oddworld Abes Oddysee`.

The game and its language are read off your install: there is nothing to
choose. A line appears as each level is done, the first after a minute or two.
The disc comes out in `out/` as a `.cue` and a `.bin`. It took about six
minutes for Oddysee and eleven for Exoddus on the machine it was measured on.

## The films

A disc made without films is complete and playable: every film cuts instantly.
To have them, convert your own once, before the disc:

```
python tethys_films.py "<the directory the game is installed in>"
```

Off Windows the film programs of the kit run under wine. That was run once,
on Linux with Abe's Oddysee, by a user and not by this project; Exoddus under
wine was never run.

It takes from twenty minutes to an hour, and leaves the packs in the kit's
`films/` directory, where `tethys_convert.py` finds them by itself.
`python tethys_convert.py "<game dir>" --make-films` does both in one go.

Making the films writes a great many temporary files: up to about 2 GB per
film being made, about 3 GB measured with two at once (the default on eight
cores). Keep them on a fast internal disk: on an SD card, one film took close
to an hour. `--work <dir>` puts them elsewhere, `--jobs <n>` sets how many
films are made at once, and a run that was stopped continues where it stopped.

## Use the disc

The image is `MODE1/2352`, a raw track, not a plain ISO.

- **ODE (SAROO, MODE, Fenrir ...)**: copy the `.bin` and the `.cue` together.
- **Emulators**: Ymir, Kronos and Mednafen all take the `.cue`.
- **Burning**: burn the `.cue`, not the `.bin`. A Saturn as sold does not
  start a CD-R: it needs a modchip, or a boot method of its own.

In the game, **START+Y** saves where you stand and **START+Z** goes back there.
The buttons drawn in the game's screens are the Saturn pad's. In both games
the 3D pad also works in its analog mode, where the stick sets Abe's pace,
and the pause shows the time played. In Abe's Oddysee the pause menu also
has an OPTIONS page (OPCIONES in Spanish).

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
read it before you report a problem. [CHANGELOG.md](CHANGELOG.md) keeps the
list.

**Abe's Exoddus is still experimental.** It is behind Oddysee: the frame rate
still drops in places, and that is not fixed yet.

## Reporting a problem

Open an issue on the [Issues](../../issues) page and give:

- the kit's date (in the name of its archive and of its directory);
- the game's edition: Steam, GOG or CD, and its language;
- where the disc ran: which emulator, which ODE, or a console;
- what `tethys_convert.py` printed, when the problem is in making the disc
  (the kit's `README.txt` says how to get its full output).

## Licences

The converter scripts are the Tethys project's own code, under the MIT licence
([LICENSE](LICENSE)). The engine in `engines/` is compiled from R.E.L.I.V.E.,
which carries no licence, and links Sega's SGL. The film tools are under their
own terms, written in the kit beside them:
`ddv_extract.exe` is under the GNU GPL version 2 and its complete source is in
the kit (`tools/ddv_extract/source`), `masher_extract.exe` is MIT.

Oddworld, Abe's Oddysee and Abe's Exoddus belong to Oddworld Inhabitants. This
project is not affiliated with them, with Sega, or with the AliveTeam.
