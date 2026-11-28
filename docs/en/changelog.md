# Changelog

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
