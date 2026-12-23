# Changelog

## 1.1.0 (2026-12)

- **8 new monsters in a new category, Action Humanoid** (108 monsters in 8 categories): Oni Berserker, Werewolf Ravager,
  Phantom Samurai, Deep-Sea Fishman, Treant Guardian, Dark Elf Blade, Pumpkin Knight and Plague Doctor. The other 100
  monsters are unchanged.
- **6 extra motions on the Action Humanoids:** walk, two more attacks, guard, taunt and spawn, after the 5 motions every
  monster has. Their faces change with the motion.
- **The editor is now a window that works without Play Mode.** It leaves your open scene alone, keeps its text size when
  you resize it, and opens monsters you saved with 1.0.0.
- **In code:** `MonsterCatalog.ExtraMotionNames`, and `Species.motions` or `HasMotion` tell which monsters have the extra
  motions.
- **Updating from 1.0.0:** see [the FAQ](faq.md#updating-from-100).

## 1.0.0 (2026-11)

The first release as **Pixel Monster Maker**, the monster edition of Pixel Legion Maker.

- **100 monsters** in 7 categories: Humanoid 23, Beast 15, Insect 6, Serpent 14 (with 9 nagas), Flying 15, Blob 15
  and Boss 12. Each is one whole character, pixelated from its own concept art, with its own skeleton.
- **The 5 motions a game uses on every monster:** idle, running, attack, damaged and death, with the `hit` (attack,
  frame 8) and `end` events.
- **Editor screen in Pixel Legion Maker's layout:** categories, search, favourites, a pixel-exact preview with zoom,
  background, flip and a timeline, Randomize, Save and Export.
- **Game API:** `MonsterCatalog`, `MonsterBuilder.Create(catalog, id)` and `Play(motion)`, with `MonsterEvents`.
- **Sheets:** export from the editor, or sheets, frame PNGs and GIFs from the command line. Import an exported sheet
  into any project.
- **Pixel contract:** 32 PPU, Point filtering, uncompressed, no mipmaps, left-facing with a bottom-centre foot pivot.
