# The editor screen

Choose **Tools ▸ Pixel Monster Maker ▸ Open Editor**. The editor opens in its own window, in the same layout as
Pixel Legion Maker. It works without Play Mode and does not touch your open scene.

You can resize or dock the window. Text and buttons keep their size, and a small window scrolls.

![The editor screen](assets/images/editor.png)

## Picking a monster

- **Categories (left):** All monsters, Humanoid, Action Humanoid, Beast, Insect, Serpent, Flying, Blob and
  Boss, with a count for each.
- **Grid (right):** click a card to open that monster.
- **Search:** type part of a name to filter the grid.
- **Favourites:** click the star on a card to add it; the star button next to the search box shows only favourites.
- **Randomize** (top bar): opens a random monster.

## The preview

The centre shows the monster at a whole-pixel zoom, so every art pixel stays square.

- The line above the preview shows the category, the size class and the standing height in pixels.
- **−** and **+** zoom out and in.
- **Background** changes the backdrop, so you can check the monster on light and dark ground.
- **Flip** turns the monster to face right. Monsters face left by default.
- The motion buttons play **Idle**, **Run**, **Attack**, **Hit** and **Death**. Action Humanoids also have **Walk**,
  **Attack 2**, **Attack 3**, **Guard**, **Taunt** and **Spawn**.
- **Pause** and the timeline step through a motion frame by frame; the counter shows the frame and the frame count.

Background, Flip and zoom change only the preview. They are not saved into the monster.

## Saving

Type a name in the field next to the logo and press **Save**.

- The monster is saved as a prefab in `Assets/PixelMonsterStudio/Units/`, under the name you typed.
- If you close the window with a renamed monster that is not saved, Unity asks whether to save it.
- The saved prefab is a standalone copy, so your game can use it without the catalog.
- **Monsters** (top bar) lists everything you saved. Open one to preview it again or export it.

Saving is a handy way to keep the monsters your game uses together in one folder. The art and motions are the same as
the monster in the catalog.

## Exporting

Press **Export** to write the open monster's frame sheet (PNG + JSON, all its motions) to `Exports/Monsters/` in the
project folder, outside `Assets/`. If the monster is not saved yet, Export saves it first.

See [Exporting and other engines](exporting.md) for the sheet format, bulk export and importing a sheet into another
project.
