# Exporting and other engines

Every monster can leave Unity as a plain frame sheet: a PNG with one row per motion, and a JSON file that describes
the rows, the frame size, the foot position and the events.

## Sheets that ship with the package

You do not have to export anything to get the art. Every monster's sheet is already in the package, in its own
folder under `Assets/PixelMonsterStudio/Monsters/` (for example `Monsters/AbyssEel/`):

- `<id>.png` and `<id>.json`: the frame sheet, all its motions.
- `<id>_full.png`: the full-size picture of the monster.

## Exporting from the editor

Open a monster in the [editor screen](editor.md) and press **Export**. The sheet is written to `Exports/Monsters/` in
the project folder (outside `Assets/`, so Unity does not import it again).

## Bulk export from the command line

The command line exports the monsters you **saved** in the editor (`Units/`), several formats and scales at once. Save
the monsters you want first, then close the Editor and run Unity in batch mode on your project:

```
Unity.exe -batchmode -quit -projectPath <your project>
  -executeMethod FlyCat.PixelMonsterStudio.Editor.MonsterBatchExport.Run
  -monsterOut <folder> -monsterMonsters all -monsterFormat sheet,frames,gif -monsterScale 2 -monsterPadding 4
```

| Option | Meaning |
|---|---|
| `-monsterOut <folder>` | Output folder, below the project folder. |
| `-monsterMonsters all` | `all` exports every saved monster; or list saved monster codes, comma separated (`MON_...`). |
| `-monsterFolder <folder>` | Save folder to read, if not `Assets/PixelMonsterStudio/Units/`. |
| `-monsterFormat sheet,frames,gif` | `sheet` is always written. `frames` adds one PNG per frame (`<monster>/<motion>/<motion>_000.png`), `gif` adds one looping GIF per motion. |
| `-monsterScale 1..4` | Whole-number nearest-neighbour scale. `1` writes the art pixels unchanged. |
| `-monsterPadding <px>` | Empty pixels around the art in every frame. |

Numbered frame PNGs are the easiest format for engines such as Godot, GameMaker or a web game.

## The sheet format

```json
{
  "fps": 30,
  "frameWidth": 72,
  "frameHeight": 64,
  "originX": 36,
  "groundPx": 8,
  "scale": 1,
  "clips": [
    { "name": "idle", "row": 0, "frames": 24, "loop": true, "events": [] },
    { "name": "attack", "row": 2, "frames": 22, "loop": false,
      "events": [ { "name": "hit", "frame": 8 }, { "name": "end", "frame": 21 } ] }
  ]
}
```

- Frames are `frameWidth` × `frameHeight` pixels. `row` counts from the top of the PNG and frames run left to right.
- The feet are `originX` pixels from the left of a frame and `groundPx` pixels above its bottom.
- `events` give the frame of `hit` (attack) and `end` (one-shot motions).

## Importing a sheet into another Unity project

Copy the PNG and its JSON into the other project's `Assets/`, select either one and choose
**Assets ▸ Pixel Monster Maker ▸ Import Frame Sheet**. For a sheet outside the project, use
**Import Frame Sheet From File…**, which copies it into `Assets/` first.

The import writes, next to the sheet in `<name>_Animations/`:

- one sprite per frame, with the pixel import settings,
- one animation clip per motion, with the hit and end events,
- an Animator Controller (default state: idle),
- a prefab with a SpriteRenderer, the Animator and `MonsterSheetEvents`, ready to drop into a scene.

Importing the same sheet again updates these assets in place, so references to them keep working.
