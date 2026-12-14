# Kits

One entry per kit, the newest first. A kit is named by its date; its engines
are named by the build of each game they come from (`478.ao.5` is Oddysee,
`478.ae.5` is Exoddus).

## Kit 2026-12-14

| Game | Engine | Languages |
|---|---|---|
| Abe's Oddysee | 515.ao.1 | French, Spanish, English: one engine, the language written from your `AbeWin.exe` |
| Abe's Exoddus | 515.ae.1 | French, Spanish, English: one engine per language |

**In this kit**

- The kit checks for the Python modules it needs before it converts
  anything: Pillow for both games, plus numpy for Exoddus with its sounds.
  If one is missing, it names it, gives the command that installs it
  (`python -m pip install pillow numpy`) and writes nothing. Before this,
  Oddysee stopped partway with "No module named 'PIL'" and "D2 conversion
  failed". The README's steps now include that command.
- Both games, in pause: the scenery in front of Abe and the scrolling text
  of the LCD screens now stay visible, dimmed under the menu as on PS1.
  Before, they were hidden. The pause is now darkened by a layer of the
  console's video chip instead of by its palettes, and the icon of the
  Exoddus SCORE page keeps its colours. When an effect on screen rules
  that layer out (a fade, the laughing gas, the bells' wave, an iris), the
  pause uses the former way, which hides them, for as long as it lasts.
- Both games run faster on busy screens. The speed-ups: finding room in
  video memory takes one pass per row; Exoddus has 128 texture slots; the
  renderer finds things through indexes instead of searching for them.
  Measured in the Mednafen emulator, step by step:
  - finding room in video memory: 773.9 to 132.9 ms over the "Glukkon"
    demo of Exoddus, 42.8 to 14.5 ms over an attract demo of Oddysee;
  - then the renderer, Exoddus, over 98 screens of its demos: 5.9 % less
    per tick, then 4.6 % less. Late ticks went from 4.5 % to 2.8 %. On
    FeeCo Depot, path 13, camera 3, the busiest screen measured, a tick
    went from 41.5 to 34.8 ms;
  - Oddysee: 2.4 % less per tick, then 2.5 % less.

**Verified**

- In the Mednafen emulator, without a RAM cartridge, on discs of this kit's
  engines built from the recorded source:
  - Oddysee French, attract demos 1, 7 and 26, each back on the main menu;
  - Exoddus French, demos 4, 14 and 17 of the Demos page, each back on the
    list;
  - the pause on the English Oddysee disc, at RuptureFarms (the LCD text
    dimmed under the menu), and on the Spanish Exoddus disc.
- On French test discs of the same code, same emulator:
  - the pause in Oddysee on a screen with scenery in front of Abe (drawn,
    dimmed) and at RuptureFarms (LCD text), and in the Mines of Exoddus
    (LCD text). The plane was used on every pause.
  - The former way, forced on the first frame of a pause in both games:
    the scenery and the texts were hidden on that frame, not shown
    undimmed.
- The speed work, on French test discs:
  - every placement in video memory was the same with the old and the new
    search, and so was every picture compared;
  - test builds ran each new lookup beside the search it replaces, at every
    call, over the demos of both games: millions of answers, none
    different;
  - Exoddus: the 22 demos, each to its end. Oddysee: the 30 attract demos,
    each to its end.
- Memory, without a cartridge:
  - Exoddus leaves 59,648 bytes of fast memory to the game in French,
    61,088 in Spanish and 61,152 in English. One pass of the gas needs
    51,156;
  - Oddysee leaves 46.1 KB.
- The new check, from the unpacked kit, on the Oddysee install: with a
  Python that lacks Pillow, it stops with the message above and writes
  nothing.
- The kit's engines are those of the discs above. Discs made by this kit
  from the French games, without films, compared with the discs built from
  the source: Oddysee, 22 of 22 files identical and the same boot area; Exoddus, 29 of 29
  files identical and the same boot area.

**Never run**

- **Either engine on a console.** Emulators under-count the work of the
  console's video chips, and not evenly.
- The pause:
  - going back to the former way by itself (the gas released, the bells'
    wave, an iris or a fade under the pause): only the forced first frame
    ran;
  - the Load and Save pages of Exoddus;
  - the gas clock, the meter countdown and the brew counter of Exoddus.
    They go through the same text path as the LCD screens, which ran.
- The Spanish and English engines, apart from the pause above.
- A whole playthrough of either game with the speed work: only the demos.
- What the kit of 2026-12-10 lists as never run for Exoddus, and the kit of
  2026-12-09b for Oddysee, still holds.
- A disc made by this kit on a real console.
- The new module check on the Exoddus install, and outside Windows.
- The films outside Windows: run once, on Linux with Abe's Oddysee, by a user
  and not by this project. Exoddus under wine was never run.

## Kit 2026-12-10

| Game | Engine | Languages |
|---|---|---|
| Abe's Oddysee | 508.ao.1 | French, Spanish, English: one engine, the language written from your `AbeWin.exe` (unchanged since the kit of 2026-12-09b) |
| Abe's Exoddus | 510.ae.1 | French, Spanish, English: one engine per language |

**In this kit**

- Exoddus: the 3D pad now answers in analog mode (it was silent there), and
  its stick sets Abe's pace: sneak, walk or run, as in Oddysee.
- Exoddus: the pause shows the time played, at the left of its top row. A
  save carries the date from the console's clock, which the console's own
  memory manager shows, and the time played, which a load brings back. A
  save made by an older kit loads with the time played at 0.
- Exoddus, without a RAM cartridge: 16 KB more memory for each screen's
  resources (953,544 bytes instead of 937,160). This is margin against the
  "memory full" stop seen before in Bonewerkz and the Brewery. The Mines'
  gas is still drawn in one pass.

**Verified**

- Exoddus, in the Mednafen emulator, without a RAM cartridge, on the French
  disc of a test build of this work: the 22 demos of the Demos page, each to
  its end and back to the list; a new game; the pause holding the time
  played; a save, and the bytes it wrote in the console's memory (the date,
  79 seconds played); a load from the pause and from the main menu, each
  bringing Abe and the time played back.
- Same emulator, with a 3D pad in analog mode: its buttons, cross and START,
  films passed, and the stick pushed fully, which makes Abe run.
- Two faults found by those runs were corrected, then run again on a second
  test build: the time in the pause showed no figure, and after a load from
  the main menu the time played did not count until the first pause.
- Exoddus: the French disc leaves 67,296 bytes of fast memory to the game,
  above the 51,156 that one pass of the gas needs.
- These tests ran on test builds numbered 509. The engines of this kit were
  built again after their source was recorded: the French one is the
  program of the last test build, byte for byte, except its version
  number. The tests ran on the French disc only.
- Discs made by this kit from the French games, without films, compared with
  the discs built from the source: Oddysee, 22 of 22 files identical and the same boot area; Exoddus, 29 of
  29 files identical and the same boot area.

**Never run**

- **Either engine on a console.** Emulators under-count the work of the
  console's video chips, and not evenly.
- Exoddus: the 3D pad's stick pushed part of the way (sneak and walk); the
  Spanish and English engines, anywhere; a save made by an older kit loaded
  by this one, and the reverse; the date as the console's memory manager
  shows it; a film inside a level; a saved game made in play and loaded with
  a Scrab, a Glukkon, a crawling Slig or a Greeter alive; the credits and the
  end of the game.
- Oddysee: see the kit of 2026-12-09b; its engine has not changed.
- A disc made by this kit on a real console.
- The films outside Windows: run once, on Linux with Abe's Oddysee, by a user
  and not by this project. Exoddus under wine was never run.

## Kit 2026-12-09b

| Game | Engine | Languages |
|---|---|---|
| Abe's Oddysee | 508.ao.1 | French, Spanish, English: one engine, the language written from your `AbeWin.exe` |
| Abe's Exoddus | 508.ae.1 | French, Spanish, English: one engine per language |

**In this kit**

- Oddysee: a new OPTIONS page in the pause menu, with five switches kept
  with the other options. The air shimmers over hot ground (the desert, and
  under the furnace room's catwalk). The picture comes back from a screen
  change through a mosaic. A notice shows the Mudokons saved and killed for
  3 seconds when that count changes. Abe's GameSpeak words get subtitles. A
  notice shows when a game is saved or loaded. Only the last one is on at
  first.
- Oddysee: the pause shows the time played. A save carries the date from the
  console's clock and the time played, which the console's own memory
  manager shows.
- Oddysee: the 3D pad now answers in analog mode (it was silent there), and
  its stick sets Abe's pace: sneak, walk or run.
- Both games: the pieces an explosion throws (gibs) are drawn in one call
  per group instead of one each. Each piece is drawn at its own size, also
  when it flies alone. Before, a piece far from the camera was drawn at half
  size, so a distant explosion now looks a little different from the
  previous kits. Each line of text is drawn in one call too.
- Exoddus: the code that plays the films now stays on the disc until a film
  starts. It is read into memory just before each film, and the game's own
  code is read back after it. This gives 30 KB of the console's fast memory
  back to the game. Each film starts and ends after a short read of the
  disc; how long it takes was not measured.
- Oddysee: code that runs rarely is now compiled for size, to make room for
  the above. The list of freed places in video memory has 16 entries, as in
  Exoddus since the kit of 2026-12-07c.

**Verified**

- Oddysee, on the Ymir emulator, on the French disc of a test build of this
  work, without the change to a piece flying alone: the pause, the OPTIONS
  page, the subtitles, the save and load notices, the shimmering air and the
  mosaic. Nothing abnormal was seen.
- Oddysee, in the Mednafen emulator, without a RAM cartridge, on the French
  disc: the OPTIONS page and its switches, the save and load notices, the 3D
  pad's buttons in analog mode. Abe blown up on a mine of the first level:
  his pieces are drawn, he comes back at the continue point, no stop.
- Exoddus, same emulator, French disc: the boot with its five films, the
  Films page, a new game with its three films and then play, a waiting demo.
  Around each film the film code and then the game's code were read back
  byte for byte. The demo "Greeters explosent" played to its end, no stop.
- Gibs, both games, same emulator: from one saved state, the pieces flying
  alone drawn the old way and then the new way. The game ran exactly as many
  frames in both, three cases, and the distant pieces were drawn at their
  own size.
- Exoddus: the French disc leaves 85,136 bytes of fast memory to the game
  (56,672 in the previous kit); the Spanish one 86,576, the English one 86,640.
  The memory for each screen's resources without a cartridge is unchanged
  (937,160 bytes). Oddysee leaves 53.1 KB to its objects.
- These tests ran on test builds numbered 505, 506 and 507. The engines of
  this kit were built again after their source was recorded: each of
  its four programs is the one of those test builds, byte for byte, except
  its version number. The tests ran on the French discs only.
- Oddysee, 22 of 22 files identical and the same boot area; Exoddus, 29 of
  29 files identical and the same boot area.

**Never run**

- **Either engine on a console.** Emulators under-count the work of the
  console's video chips, and not evenly.
- Oddysee: the Mudokon count notice in play; the 3D pad's stick; a save's
  date and time played in the console's memory manager; the shimmering air
  and the mosaic on a real video chip; a distant explosion in play (the
  distant case was made by moving the pieces in a saved state); a Slig or a
  Mudokon blown up; the Spanish and English discs (the same engine as the
  French one, apart from its language block).
- Exoddus: a film inside a level, and the time a film takes to start and to
  end; the Spanish and English engines, anywhere; the 22 demos, played again
  on this engine (last played on a test build numbered 503); a saved game
  made in play and loaded with a Scrab, a Glukkon, a crawling Slig or a
  Greeter alive; the credits and the end of the game.
- A disc made by this kit on a real console.
- The films outside Windows: run once, on Linux with Abe's Oddysee, by a user
  and not by this project. Exoddus under wine was never run.
- Oddysee: the pad remap prompts, the hint flies in Spanish and in English.

## Kit 2026-12-09

| Game | Engine | Languages |
|---|---|---|
| Abe's Oddysee | 496.ao.1 | French, Spanish, English: one engine, the language written from your `AbeWin.exe` |
| Abe's Exoddus | 504.ae.1 | French, Spanish, English: one engine per language |

**In this kit**

- Exoddus, without a RAM cartridge: 32 KB more memory for the resources of
  each screen (937,160 bytes, from 904,392). That memory came closest to full
  in the Bonewerkz and the Brewery, where two demos used to stop before the
  kit of 2026-12-07b. Nothing changes on screen: it is margin against that
  stop. The copy of the palettes the engine keeps, 32 KB, now sits in the
  console's fast memory instead of taking a share of that heap.
- Exoddus: the four largest gas rooms (two in the Mines, two in the Brewery)
  draw their gas in one pass instead of two. In the room measured, 0.6 ms
  more free time per game tick in the emulator, which showed 30 pictures a
  second either way.
- Exoddus: a sprite in the far plane, drawn at half size, is now sent to
  video memory at half size when its last picture allowed it, as Oddysee
  does since the kit of 2026-12-07b. On the screen measured, 22 % less data
  sent; the picture is the same, pixel for pixel.
- Exoddus: finding an animation's description now takes at most 10 looks
  into a sorted table instead of a walk through 668 rows. This happens each
  time an animation is made, particles included. The gain was not measured.
- Exoddus: where that memory comes from, 44 KB of the console's fast memory
  taken back: text and tables nothing reads on the console (Abe's motion
  names, the names of the creatures' brain functions), code that runs rarely
  compiled for size, the path tables of each level cut to the paths it has,
  the animation table packed, a table of the music sequences that was
  stored twice.
- Oddysee: unchanged. Its engine is the one of the kit of 2026-12-07b.

**Verified**

- Exoddus, in the Mednafen emulator, without a RAM cartridge, on the French
  disc: the 22 demos of the Demos page played one after the other, each to its
  end and back to the list; no sprite dropped, no video memory request
  refused. The mechanism that frees Abe's animations when that memory runs
  short never had to act; on the test build before this one it acted 103
  times over the same 22 demos.
- Exoddus, same emulator and disc: the gas of the Mines room measured drawn in
  one pass.
- Exoddus: the French disc leaves 56,672 bytes of fast memory to the game,
  5,516 above what one pass of the gas needs; the Spanish one 58,144, the
  English one 58,208.
- These measurements were made on test builds numbered 499, 501 and 503, in
  French. The Exoddus engines of this kit were built again after their source
  was recorded: the French one is the same program, byte for byte, except its
  version number. The Spanish and English ones were built then, from the same
  source, and never started.
- Oddysee, 22 of 22 files identical and the same boot area; Exoddus, 29 of
  29 files identical and the same boot area.

**Never run**

- **Exoddus 504.ae.1 on a console.** Emulators under-count the work of the
  console's video chips, and not evenly.
- **Oddysee 496.ao.1 on a console.**
- Exoddus: the Spanish and English engines, anywhere, not even to their main
  menu; a film, a saved game then a load, on this engine; three of the four
  gas rooms drawn in one pass (only the one in the Mines measured); the
  screens that read the palette copy back (an electrocution); a RAM cartridge.
- Exoddus: a saved game made in play and loaded with a Scrab, a Glukkon, a
  crawling Slig or a Greeter alive; the credits and the end of the game.
- Oddysee: the Spanish and English discs (the same engine as the French one, a
  language block apart); an object that moves from the far plane to the near
  one while it is on screen.
- A disc made by this kit on a real console.
- The films outside Windows: run once, on Linux with Abe's Oddysee, by a user
  and not by this project. Exoddus under wine was never run.
- Oddysee: the pad remap prompts, the console's own memory manager listing a
  save, the hint flies in Spanish and in English.

## Kit 2026-12-07c

| Game | Engine | Languages |
|---|---|---|
| Abe's Oddysee | 496.ao.1 | French, Spanish, English: one engine, the language written from your `AbeWin.exe` |
| Abe's Exoddus | 498.ae.1 | French, Spanish, English: one engine per language |

**In this kit**

- Exoddus: blood is drawn in groups, the way Oddysee already draws its own. A
  spray was 50 droplets, each a sprite; it is now 13 sprites, each holding
  four droplets and a dark dither between them. The spray reads fuller and a
  little larger than on the PC.
- Exoddus: fewer hitches where many short-lived particles are born at once,
  such as a Glukkon chanting while a Slig fires. Each particle asks for its
  own place in video memory, and finding one took 2.9 ms on average on the
  screen measured, up to 38 ms. The place a particle has just left is now
  handed to the next one of the same size (what Oddysee does since the kit of
  2026-12-07b, with twice as many places remembered). In the emulator those
  requests cost 2.8 ms per game tick on that screen, against 6.6 before. The
  pictures on screen are the same.
- Exoddus: 2,360 bytes of main memory given back to the engine, which the two
  changes above then use. The engine now reads up to 170 files in the root of
  its disc; the discs hold 167.
- Oddysee: unchanged. Its engine is the one of the kit of 2026-12-07b.

**Verified**

- Exoddus, in the Mednafen emulator, without a RAM cartridge, on the French
  disc: the 22 demos of the Demos page played one after the other, each to its
  end and back to the list; no sprite dropped, no video memory request
  refused.
- Exoddus, same emulator and disc: the demo "Glukkon" replayed from one saved
  state with the change off and on, 6.6 then 2.8 ms per game tick spent on
  video memory requests over 209 ticks; 39 pictures in a row identical pixel
  for pixel. A demo makes three puffs of smoke per bullet impact where a game
  makes one, so these figures are the heavy case.
- Exoddus: on the same game frames a spray is 13 sprites against 50. No gain
  in time was measured on that screen, where one spray shows at a time.
- Exoddus: the French disc keeps 220 bytes of main memory above what the gas
  of the two largest gas rooms of the Mines needs to be drawn in two passes.
- Oddysee is not changed by this work: built from the same source, its
  program differs from 496.ao.1 by one byte, the build number, and 149 of the
  150 files of its disc are identical.
- These measurements were made on test builds numbered 497, in French. The
  Exoddus engines of this kit were built again after their source was
  recorded: the French one is the same program, byte for byte, except its
  version number. The Spanish and English ones were built then for the first
  time, from the same source.
- Two discs made by this kit from a directory holding nothing but the kit,
  French, without films, compared file by file with the discs the project
  builds from source: Oddysee, 22 of 22
  files identical and the same boot area; Exoddus, 29 of 29 files identical
  and the same boot area.

**Never run**

- **Exoddus 498.ae.1 on a console.** Emulators under-count the work of the
  console's video chips, and not evenly: how much smoother the screen measured
  is on a console is not known.
- **Oddysee 496.ao.1 on a console.**
- Exoddus: the Spanish and English engines, anywhere, not even to their main
  menu; three sprays at once (a drill, a Fleech, a Glukkon shot); a saved
  game, a film and the gas rooms on this engine; a RAM cartridge.
- Exoddus: a saved game made in play and loaded with a Scrab, a Glukkon, a
  crawling Slig or a Greeter alive; the credits and the end of the game.
- Oddysee: the Spanish and English discs (the same engine as the French one, a
  language block apart); an object that moves from the far plane to the near
  one while it is on screen.
- A disc made by this kit on a real console.
- The films outside Windows: run once, on Linux with Abe's Oddysee, by a user
  and not by this project. Exoddus under wine was never run.
- Oddysee: the pad remap prompts, the console's own memory manager listing a
  save, the hint flies in Spanish and in English.
- An edition of either game in a language other than French, Spanish or
  English.

**Known**

- Exoddus: the frame rate still drops where many things move at once. The
  screen measured for this kit runs at 15 to 20 pictures per second in the
  emulator; the search for a place in video memory, when the remembered places
  do not fit, still takes 4 to 5 ms and now and then more than 30.
- Exoddus: in one of the FeeCo Depot demos some animations stay undrawn for a
  moment because video memory has no room for their picture (129 times in
  that demo). It was already so with the kit of 2026-12-07b.
- Exoddus without a RAM cartridge: the Brewery has almost no free memory. The
  screen where "Tortured Mudokons" used to stop runs with as little as 4,920
  bytes free. Other screens of the last levels were not counted.
- Oddysee without a RAM cartridge: memory stays tight on the screen under the
  Paramonia bell while Abe gets off Elum.
- Oddysee, the screen of the three Sligs: each shot still costs its muzzle
  flash, its shell and its sound.
- Oddysee: small hitches on some animations at a screen change, reported from
  a console on the kit of 2026-12-05. The cause is not known.
- Oddysee, the screen of the three Sligs: a hitch of about a third of a second
  when the security orbs' laser starts. Not checked since the kit of
  2026-12-05.
- Oddysee: one demo of the menu still ends differently from the PlayStation
  one: Abe turns back a few steps later and leaves the screen. The cause is
  not known.
- Oddysee: at the start of a demo the room stays still and empty for a moment
  (up to 2.8 seconds) before everything appears at once.
- Oddysee: on the console film of the engine of 2026-12-06 the Loading page
  lasted 1 to 4.5 seconds longer than on the engine before it. The cause was
  not found.
- Oddysee, Spanish: a dim speck, one pixel wide and two high, left of each "up"
  arrow on the controls page.

## Kit 2026-12-07b

| Game | Engine | Languages |
|---|---|---|
| Abe's Oddysee | 496.ao.1 | French, Spanish, English: one engine, the language written from your `AbeWin.exe` |
| Abe's Exoddus | 496.ae.1 | French, Spanish, English: one engine per language |

**In this kit**

- Exoddus: a fix for the stops `TETHYS FATAL: wz BWP13C14` and
  `TETHYS FATAL: wz BRP27C09` without a RAM cartridge: the demos "Glukkon" and
  "Tortured Mudokons" played, then stopped there, and a game played on those
  screens of Bonewerkz and of the Brewery was expected to stop the same way.
  Memory was full when Abe walked in. When a file cannot be loaded for lack of
  memory, the game now gives back three of Abe's animation sets, and if that
  is not enough it builds the foreground of the screen being entered at once
  and releases its source data.
- Exoddus: what that costs. After such a moment, the first time Abe is knocked
  back, is thrown forward or leaves an edge, the disc is read for an instant
  before the animation plays.
- Exoddus: the debug overlay (START+L) has a field at the end of row 28, `ev`,
  three digits: the hundreds count the foregrounds built early since the
  console was started, the last two the animation sets given back.
- Oddysee, Monsaic Lines, the screen where three Sligs fire at once: less work
  per frame. In the emulator a game tick takes 24.6 ms of work there, against
  30.0 before. Three changes: a picture of the far plane is stored at the size
  it is drawn at instead of being stored whole and reduced at each draw; the
  video memory a muzzle flash or a shell has just left is handed to the next
  one; a picture already stored is found faster. The pictures on screen are
  the same.

**Verified**

- Exoddus, in the Mednafen emulator, without a RAM cartridge, on the French
  disc, memory read block by block: "Glukkon" plays to its end and comes back
  to the list, Abe's three sets given back (66,700 bytes free on the screen
  where it stopped); "Tortured Mudokons", played next, plays to its end and
  comes back to the list, the foreground built early (as little as 4,920 bytes
  free on its screen during the stay). Abe knocked back afterwards: his
  animation is read again from the disc and plays.
- Exoddus: the Spanish and English discs boot to their main menu in the same
  emulator.
- Oddysee, same emulator, without a RAM cartridge, French disc: the same saved
  state reloaded with the engine before and after, 30.0 then 24.6 ms of work
  per game tick; each change switched on and off on the same game frames, 19
  and 34 pictures in a row, identical pixel for pixel; seven minutes of the
  menu's demos without a stop.
- These measurements were made on test builds numbered 495. The engines of
  this kit were built again after their source was recorded: each is the same
  program, byte for byte, except its build number.
- Two discs made by this kit from a directory holding nothing but the kit,
  French, without films, compared file by file with the discs the project
  builds from source: Oddysee, 22 of 22 files identical and the same boot
  area; Exoddus, 29 of 29 files identical and the same boot area.

**Never run**

- **Oddysee 496.ao.1 on a console.** Emulators under-count the work of the
  console's video chips, and not evenly: whether the screen of the three Sligs
  now holds its frame rate on a console is not known.
- **Exoddus 496.ae.1 on a console.**
- Oddysee: the Spanish and English discs (the same engine as the French one, a
  language block apart); an object that moves from the far plane to the near
  one while it is on screen.
- Exoddus: a demo or a game on the Spanish and English discs; the 20 other
  demos of the French disc on this engine; a reload or a death after one of
  the two releases; the thrown-forward and the edge animations read again from
  the disc; a RAM cartridge.
- Exoddus: a saved game made in play and loaded with a Scrab, a Glukkon, a
  crawling Slig or a Greeter alive; the credits and the end of the game.
- A disc made by this kit on a real console.
- The films outside Windows: run once, on Linux with Abe's Oddysee, by a user
  and not by this project. Exoddus under wine was never run.
- Oddysee: the pad remap prompts, the console's own memory manager listing a
  save, the hint flies in Spanish and in English.
- An edition of either game in a language other than French, Spanish or
  English.

**Known**

- Exoddus without a RAM cartridge: the Brewery has almost no free memory. The
  screen where "Tortured Mudokons" used to stop now runs, with as little as
  4,920 bytes free. Other screens of the last levels were not counted.
- Exoddus: the frame rate drops where many things move at once. Measured, not
  fixed in this kit.
- Oddysee without a RAM cartridge: memory stays tight on the screen under the
  Paramonia bell while Abe gets off Elum.
- Oddysee, the screen of the three Sligs: each shot still costs its muzzle
  flash, its shell and its sound, which this kit does not touch.
- Oddysee: small hitches on some animations at a screen change, reported from
  a console on the kit of 2026-12-05. The cause is not known.
- Oddysee, the screen of the three Sligs: a hitch of about a third of a second
  when the security orbs' laser starts. Not checked since the kit of
  2026-12-05.
- Oddysee: one demo of the menu still ends differently from the PlayStation
  one: Abe turns back a few steps later and leaves the screen. The cause is
  not known.
- Oddysee: at the start of a demo the room stays still and empty for a moment
  (up to 2.8 seconds) before everything appears at once.
- Oddysee: on the console film of the engine of 2026-12-06 the Loading page
  lasted 1 to 4.5 seconds longer than on the engine before it. The cause was
  not found.
- Oddysee, Spanish: a dim speck, one pixel wide and two high, left of each "up"
  arrow on the controls page.

## Kit 2026-12-07

| Game | Engine | Languages |
|---|---|---|
| Abe's Oddysee | 490.ao.2 | French, Spanish, English: one engine, the language written from your `AbeWin.exe` |
| Abe's Exoddus | 491.ae.1 | French, Spanish, English: one engine per language |

**In this kit**

- Oddysee: a fix for the stop `TETHYS FATAL: wz F1P01C03` when Abe gets off
  Elum on the screen under the Paramonia bell, without a RAM cartridge
  (reported from a console on the kit of 2026-12-05). There was enough free
  memory, but in two pieces: the level's own tables sat in the middle of it.
  They now go to the top when a level is loaded, and three of Abe's animation
  sets are given back when a load is refused.
- Oddysee: what that costs. After such a moment, the first time Abe is knocked
  back, is thrown forward or leaves an edge, the disc is read for an instant
  before the animation plays.
- Oddysee: the debug overlay (START+L) has a new field on row 28, `ev`, the
  number of animation sets given back since the console was started.
- Exoddus: demos of the Options > Demos page that did not play. Eight of the
  22 demos of the French disc and nine of the 23 of the Spanish and English
  discs either loaded their level and left Abe standing under the player's
  pad, with no way out but a reset, or stopped on their Loading page on
  `TETHYS FATAL: ZN save`. The demos the menu plays by itself stopped at the
  third.
- Exoddus: a fix for the stop `TETHYS FATAL: ZN save` when a saved game is
  loaded with a Scrab, a Glukkon, a mine car, a crawling Slig or a Greeter
  alive in it (a quick save, or the checkpoint after a death).
- Exoddus: the second processor now finishes decoding the animation pictures
  of the next frame; it was cut off at the first picture drawn. Smoother on
  loaded screens in the emulator, not measured on a console.
- Exoddus: more free memory on every screen: the source data of the
  foreground is released once the foreground is built.
- Exoddus: mine blasts and smoke puffs are stored smaller and drawn at the
  size they had, as in Oddysee.

**Verified**

- Oddysee 490.ao.2, in the Mednafen emulator, without a RAM cartridge, on the
  English disc, memory read block by block at each step: the bell rung, Elum
  mounted, then dismounted on the screen of the report. Without the move of
  the level's tables the emulator stops there as the console did, with its
  memory within 48 bytes of the one on the console photograph; with it Abe
  gets off, and a second time after mounting again. Abe shot
  afterwards: his knock-back plays, read again from the disc. Back to the main
  menu and a new game: nothing left behind.
- Exoddus, in the Mednafen emulator, without a RAM cartridge, on a French test
  disc built from the same sources: the 22 demos of the Demos page played one
  after the other, 20 go to their end and come back to the list; four demos
  the menu starts by itself, in a row; a quick save and its reload in a game.
- Exoddus 491.ae.1, the three discs, same emulator: "Minecar" on the French
  and English discs, "Mudokons 3" on the English one, "Crawling Sligs" on the
  Spanish one. Each plays and comes back to the list.
- Two discs made by this kit from a directory holding nothing but the kit,
  French, without films, compared file by file with the discs the project
  builds from source: Oddysee 22 of 22 files identical, Exoddus 29 of 29 and
  the same boot area. The Oddysee boot area differs by one byte, the day of
  its date: the project's French disc was mastered a few minutes before
  midnight, the engine in the kit a few minutes after.

**Never run**

- **Oddysee 490.ao.2 on a console.** The stop was reported from a console; the
  cause was found and the fix checked in an emulator only.
- Oddysee 490.ao.2: the French and Spanish discs (the same engine as the
  English one, a language block apart); the thrown-forward animation read
  again from the disc; START+Y and START+Z after a dismount; any level but
  the menu, Paramonia and RuptureFarms.
- **Exoddus 491.ae.1 on a console.**
- Exoddus: on the Spanish and English discs, the demos other than the three
  named above.
- Exoddus: a saved game made in play and loaded with a Scrab, a Glukkon, a
  crawling Slig or a Greeter alive: the demos do it from the game's own
  recorded saves.
- Exoddus: the credits and the end of the game.
- A disc made by this kit on a real console.
- The films outside Windows: run once, on Linux with Abe's Oddysee, by a user
  and not by this project. Exoddus under wine was never run.
- Oddysee: the pad remap prompts, the console's own memory manager listing a
  save, the hint flies in Spanish and in English.
- An edition of either game in a language other than French, Spanish or
  English.

**Known**

- Exoddus without a RAM cartridge: the demos "Glukkon" and "Tortured
  Mudokons" start, play, then stop on `TETHYS FATAL: wz BWP13C14` and
  `TETHYS FATAL: wz BRP27C09`. Memory is full when Abe walks into that screen
  of Bonewerkz and of the Brewery, and a game played there is expected to stop
  the same way. The second already did in the kit of 2026-12-06.
- Exoddus: the frame rate drops where many things move at once. Measured, not
  fixed in this kit.
- Oddysee without a RAM cartridge: memory stays tight on the screen under the
  Paramonia bell while Abe gets off Elum.
- Oddysee, Monsaic Lines, the screen where three Sligs fire at once: the frame
  rate and the game speed drop while they fire. Reported again from a console
  with the overlay: the screen needs a hair more than one frame of work per
  frame. Not addressed in this kit.
- Oddysee: small hitches on some animations at a screen change, reported from
  a console on the kit of 2026-12-05. The cause is not known.
- Oddysee, the screen of the three Sligs: a hitch of about a third of a second
  when the security orbs' laser starts. Not checked since the kit of
  2026-12-05.
- Oddysee: one demo of the menu still ends differently from the PlayStation
  one. No phrase is involved; the cause is not known.
- Oddysee: at the start of a demo the room stays still and empty for a moment
  (up to 2.8 seconds) before everything appears at once.
- Oddysee: on the console film of the engine of 2026-12-06 the Loading page
  lasted 1 to 4.5 seconds longer than on the engine before it. The cause was
  not found.
- Oddysee, Spanish: a dim speck, one pixel wide and two high, left of each "up"
  arrow on the controls page.

## Kit 2026-12-06

| Game | Engine | Languages |
|---|---|---|
| Abe's Oddysee | 486.ao.2 | French, Spanish, English: one engine, the language written from your `AbeWin.exe` |
| Abe's Exoddus | 490.ae.1 | French, Spanish, English: one engine per language |

**In this kit**

- Exoddus: a fix for the stop `TETHYS FATAL: wz STP01C30` on the way back from
  a demo chosen on the Options > Demos page. It happened every time, whether
  the demo ended by itself or was stopped by a button. Back on that page the
  menu could not find one free piece of memory large enough for Abe's speech
  animations: it now comes back without the door animation it does not play
  there, and what the demo leaves behind is freed earlier.
- Oddysee: the demos the menu plays by itself speak again. No GameSpeak phrase
  of a recorded demo was spoken, so every demo that depends on one went wrong:
  Abe did not mount Elum, the rings were not given and the mines stayed, the
  Slig was not possessed.
- Oddysee: at the end of the Loading page the first room is painted under a
  short black, instead of arriving in bands over a picture with the wrong
  colours.
- Oddysee keeps the fix of the kit of 2026-12-05 (the stop under the Paramonia
  bell).

**Verified**

- Exoddus 490.ae.1, in the Mednafen emulator, without a RAM cartridge, on the
  French disc: a demo of the Demos page stopped by a button and another left
  to its end, the way back to the main menu, a demo the menu starts by itself,
  a game started and left through the pause menu. No stop; the memory of the
  menu is the same after each way back.
- Exoddus 490.ae.1, Spanish and English discs, same emulator: a demo of the
  Demos page stopped by a button, with the same result.
- Oddysee 486.ao.2 on a console without a RAM cartridge, French disc: the
  thirty demos of the menu were filmed and compared with the PlayStation
  ones. The four that ended differently because of a missing phrase (12, 21,
  22, 26) now end the same way.
- A disc made by this kit from a directory holding nothing but the kit,
  Exoddus French without films, compared file by file with the disc the
  project builds from source: 29 of 29 files identical, and the same boot
  area.

**Never run**

- **Exoddus 490.ae.1 on a console.** The stop was found and the fix checked in
  an emulator only.
- Exoddus: the credits and the end of the game, which go back to the menu the
  same way a demo does.
- Oddysee: the Paramonia bell itself has not been replayed by this project
  since its fix. Whether the first room now comes up whole after the Loading
  page was not checked on the console film.
- A disc made by this kit on a real console.
- The films outside Windows: run once, on Linux with Abe's Oddysee, by a user
  and not by this project. Exoddus under wine was never run.
- Exoddus: the saves of this engine. The two-part save was tried on 478.ae.3,
  in Mednafen.
- Oddysee: the pad remap prompts, the console's own memory manager listing a
  save, the hint flies in Spanish and in English.
- An edition of either game in a language other than French, Spanish or
  English.

**Known**

- Exoddus: the frame rate drops where many things move at once. Measured, not
  fixed in this kit.
- Oddysee: one demo of the menu still ends differently from the PlayStation
  one. No phrase is involved; the cause is not known.
- Oddysee: at the start of a demo the room stays still and empty for a moment
  (up to 2.8 seconds) before everything appears at once.
- Oddysee: on the console film of this engine the Loading page lasted 1 to 4.5
  seconds longer than on the previous engine's. The cause was not found.
- Oddysee, Monsaic Lines, the screen where three Sligs fire at once: the frame
  rate and the game speed drop while they fire (reported from a console). Not
  addressed in this kit.
- Oddysee, the same screen: a hitch of about a third of a second when the
  security orbs' laser starts. Not checked since the kit of 2026-12-05.
- Oddysee, Spanish: a dim speck, one pixel wide and two high, left of each "up"
  arrow on the controls page.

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
