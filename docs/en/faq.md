# FAQ and troubleshooting

## The editor screen is empty or does nothing

The editor is a scene. Choose **Tools ▸ Pixel Monster Maker ▸ Open Editor**, then press **Play**: it runs in the Game
view. The Open Editor and Open Game Sample items are greyed out during play mode, because a scene cannot be opened
while the game runs. Stop play mode first.

## "The monster catalog is missing"

`Generated/MonsterCatalog.asset` was deleted or did not import. Reimport the Pixel Monster Maker package.

## Compile errors about UnityEngine.UI or sprites after import

Install **uGUI** and the **2D Sprite** package from the Package Manager. The editor screen uses uGUI.

## The monsters look blurry or flicker

- Keep the sprites on **Point** filtering, **no compression** and **no mipmaps**. The package sets these on its own
  art; check any sheet you imported yourself.
- Use a camera size that maps 32 pixels per unit to whole screen pixels, or a pixel-perfect camera.

## How do I make a monster face right?

Set the root's `localScale.x` to `-1`. Monsters face left by default.

## Can I recolour monsters or swap their parts?

No. Each monster is one whole character pixelated from its own concept art, so recolouring the whole sprite would also
recolour its eyes, teeth and weapon. To flash a monster when it is hit, tint its sprite renderers for a moment; see
[Flashing a monster when it is hit](game.md#flashing-a-monster-when-it-is-hit).

## Are projectiles or effects included?

No. The package is characters and motions only. Use the attack's `hit` event to spawn your own projectile or effect at
the right frame.

## Does it work with URP?

Yes. The monsters use the default sprite material, which renders in both the Built-in pipeline and URP, including the
2D renderer. No URP package is needed. HDRP is not supported.

## Can I use the art outside Unity?

Yes. Every monster's sprite sheet is in the package, and the command line export writes sheets, numbered frame PNGs
and GIFs. See [Exporting and other engines](exporting.md).

## Running the tests

EditMode tests are in `Assets/PixelMonsterStudio/Tests/Editor`. Open **Window ▸ General ▸ Test Runner** and run the
EditMode tests. One test is skipped until you have exported sheets.
