# Kits

One entry per kit, the newest first. A kit is named by its date; its engines
are named by the build of each game they come from (`478.ao.5` is Oddysee,
`478.ae.5` is Exoddus).

## Kit 2026-12-05

| Game | Engine | Languages |
|---|---|---|
| Abe's Oddysee | 485.ao.1 | French, Spanish, English: one engine, the language written from your `AbeWin.exe` |
| Abe's Exoddus | 478.ae.5 | French, Spanish, English: one engine per language |

**In this kit**

- Oddysee: a fix for the stop `TETHYS FATAL: wz F1P01C03` at the start of
  Paramonia, on the way back down after ringing the bell. It was reported from
  a console without a RAM cartridge, and it blocked the level every time. The
  screen under the bell did not fit in memory once Elum was standing on it.
  Without a cartridge the game now has 49 KB more memory for its resources,
  and the data a screen's foreground pieces are drawn from is given back as
  soon as they are drawn.
- The films can be made outside Windows: `tethys_films.py` runs the kit's film
  programs under wine (ffmpeg, gcc and wine, with `winetricks cinepak`).
- The Exoddus engines are those of the kit of 2026-12-04, unchanged.

**Verified**

- A disc made by this kit from a directory holding nothing but the kit,
  Oddysee French without films, compared file by file with the disc the
  project builds from source: 22 of 22 files identical, and the same boot
  area.
- When the kit was assembled, the French and Spanish Oddysee discs built from
  source were found to be this same engine outside its language block.

**Never run**

- **Oddysee 485.ao.1 has not run anywhere yet, neither in an emulator nor on a
  console.** The fix was worked out from the tester's photograph of the stop
  and from the game's data. If Paramonia still stops for you, open an issue
  with a photograph of the screen.
- A disc made by this kit on a real console.
- The films outside Windows: run once, on Linux with Abe's Oddysee, by a user
  and not by this project. Exoddus under wine was never run.
- Exoddus: the saves of 478.ae.5. The two-part save was tried on 478.ae.3, in
  Mednafen.
- Oddysee: the pad remap prompts, the console's own memory manager listing a
  save, the hint flies in Spanish and in English.
- An edition of either game in a language other than French, Spanish or
  English.

**Known**

- Oddysee, Monsaic Lines, the screen where three Sligs fire at once: the frame
  rate and the game speed drop while they fire (reported from a console). Not
  addressed in this kit.
- Oddysee, the same screen: a hitch of about a third of a second when the
  security orbs' laser starts. It may be gone with the memory this kit frees;
  that was not checked.
- Oddysee, Spanish: a dim speck, one pixel wide and two high, left of each "up"
  arrow on the controls page.

## Kit 2026-12-04

| Game | Engine | Languages |
|---|---|---|
| Abe's Oddysee | 478.ao.5 | French, Spanish, English: one engine, the language written from your `AbeWin.exe` |
| Abe's Exoddus | 478.ae.5 | French, Spanish, English: one engine per language |

**In this kit**

- Oddysee has one engine for the three languages. The text, the font tables and
  the menu layouts of your own executable are written into it when the disc is
  made.
- Oddysee saves the instant beside the last checkpoint: START+Y saves, START+Z
  goes back to it.
- Exoddus has its quicksave on START+Y / START+Z, and the PlayStation and
  keyboard buttons painted into its screens are now the Saturn pad's.
- The film tools were rebuilt on sources that carry a licence; the films they
  make are the same.

**Verified**

- Discs made by this kit from a directory holding nothing but the kit, compared
  file by file with the discs the project builds from source: Oddysee Spanish
  22 of 22 files, Oddysee English 22 of 22, Oddysee French with its films 149
  of 149. Exoddus French, 167 of 167, was compared with the kit before this one
  (2026-11-28, the same Exoddus engine), not again with this one.
- Oddysee 478.ao.5 seen in the Mednafen emulator on 2026-12-04, in the three
  languages: menus, pad settings, the scrolling signs, pause, the controls
  pages, the save page.

**Never run**

- A disc made by this kit on a real console. Exoddus 478.ae.5 built from source
  was played on one (level 1, 2026-11-11); Oddysee 478.ao.5 has only been seen
  in an emulator.
- Exoddus: the saves of 478.ae.5. The two-part save was tried on 478.ae.3, in
  Mednafen.
- Oddysee: the pad remap prompts, the console's own memory manager listing a
  save, the hint flies in Spanish and in English.
- An edition of either game in a language other than French, Spanish or
  English.
- The films anywhere but on Windows.

**Known**

- Oddysee, Spanish: a dim speck, one pixel wide and two high, left of each "up"
  arrow on the controls page.
