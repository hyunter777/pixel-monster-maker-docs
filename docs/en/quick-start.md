# Quick start

## 1. Install

1. Make sure the project has **uGUI** and the **2D Sprite** package (Window ▸ Package Manager). A new Unity 6
   project made from the 2D template already has both.
2. Import the Pixel Monster Maker package. Everything goes into `Assets/PixelMonsterStudio/`.

After import, **Tools ▸ Pixel Monster Maker** holds three items:

| Menu item | What it does |
|---|---|
| **Open Editor** | Opens the editor window. There is no need to press Play. |
| **Open Game Sample** | Opens the game sample scene. Press **Play** to try it. |
| **Online Documentation** | Opens this manual. |

## 2. Look through the monsters

Choose **Tools ▸ Pixel Monster Maker ▸ Open Editor**. The editor opens in its own window: there is no need to press
Play, and your open scene stays as it is.

1. On the left, pick a category. On the right, click a monster in the grid.
2. In the centre, click **Idle**, **Run**, **Attack**, **Hit** or **Death** to play a motion. The 8 Action Humanoids
   have a second row with 6 more.
3. Use the search box to find a monster by name, and the star on a card to keep it in your favourites.

See [The editor screen](editor.md) for every button.

## 3. Try the game sample

Choose **Tools ▸ Pixel Monster Maker ▸ Open Game Sample** and press **Play**. Six monsters stand in a row; the buttons
at the bottom play the same motion on all of them.

![The game sample](assets/images/game-sample.png)

- **Attack** and **Hit** play once and return to idle.
- **Death** stays on its last frame.

![The game sample after Death](assets/images/game-sample-death.png)

The sample's script, `Samples/MonsterGameSample.cs`, is the smallest example of using the monsters in a game.

## 4. Put a monster in your scene

Pick the way that fits your game:

- **Drag a prefab:** drag any prefab from `Assets/PixelMonsterStudio/Generated/` into the scene.
- **Create it from code:** `MonsterBuilder.Create(catalog, "orc_brute", parent)`. See
  [Using monsters in a game](game.md).
- **Use the sprite sheets:** take a monster's sheet from `Monsters/` or `Rigs/`, or export one. See
  [Exporting and other engines](exporting.md).
