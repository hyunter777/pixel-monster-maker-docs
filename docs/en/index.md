# Pixel Monster Maker

Pixel Monster Maker is **108 animated pixel-art monsters for Unity 6**, in the same pixel style and editor layout as
Pixel Legion Maker. Every monster is one whole character, made from its own concept art with its own
skeleton, with the 5 motions a game needs: idle, running, attack, damaged and death.

![The Pixel Monster Maker editor screen](assets/images/editor.png)

## What ships with the package

- **108 monsters in 8 categories:** Humanoid 23, Action Humanoid 8, Beast 15, Insect 6, Serpent 14, Flying 15, Blob 15 and Boss 12.
  See [The monsters](monsters.md) for every name and id.
- **Ready prefabs:** each monster is a prefab with an Animator, its motions and hit/end events, in
  `Assets/PixelMonsterStudio/Generated/`. The catalog `Generated/MonsterCatalog.asset` lists them all.
- **Ready sprite sheets:** every monster's frame sheet (PNG + JSON) is already in its `Monsters/` or `Rigs/` folder.
- **The editor window:** browse, preview, save and export monsters, without Play Mode (see [The editor screen](editor.md)).
- **A game sample:** a small scene that lines monsters up and plays their motions from buttons.
- **A small game API:** create a monster from code by id, play a motion, react to the hit frame
  (see [Using monsters in a game](game.md)).

The package is **characters and motions only**. Projectiles, effects and AI are up to your game; the `hit` event
tells it when to spawn them.

## Start here

1. Follow the [quick start](quick-start.md) to open the editor and the game sample.
2. Find the monsters you want in [The monsters](monsters.md).
3. Put them in your game with [Using monsters in a game](game.md).
4. Need the art outside Unity, or in another project? See [Exporting and other engines](exporting.md).

## Tested environment

- Unity **6000.0** or newer (Unity 6). Tested on 6000.0.47f1, 6000.4.1f1 and 6000.7.0b11.
- The Built-in render pipeline or URP (including the 2D renderer), uGUI and the 2D Sprite package. No URP package is
  required. HDRP is not supported.
- Pixel contract: 32 pixels per unit, Point filtering, no compression, no mipmaps, left-facing, bottom-centre foot
  pivot.
