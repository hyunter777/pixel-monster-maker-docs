# Using monsters in a game

There are three ways to bring a monster into your game. They all give you the same monster: an Animator with the
motions and a `MonsterEvents` component for the hit and end events.

| Way | Good for |
|---|---|
| [Drag a prefab](#prefabs-in-the-scene) | Monsters placed by hand in a level |
| [Create from code](#creating-monsters-from-code) | Spawners, waves, random encounters |
| [Use a sprite sheet](exporting.md) | Another project or another engine |

## Prefabs in the scene

Every monster is a ready prefab in `Assets/PixelMonsterStudio/Generated/`, and monsters you save in the editor are
prefabs in `Assets/PixelMonsterStudio/Units/`. Drag one into the scene, then play a motion from your script:

```csharp
GetComponent<MonsterUnit>().Play("attack");
```

## Creating monsters from code

```csharp
using FlyCat.PixelMonsterStudio;
using UnityEngine;

public class Spawner : MonoBehaviour
{
    public MonsterCatalog catalog;   // Assets/PixelMonsterStudio/Generated/MonsterCatalog.asset

    void Start()
    {
        var orc = MonsterBuilder.Create(catalog, "orc_brute", transform);  // plays idle
        orc.Root.transform.localScale = new Vector3(-1, 1, 1);             // face right
        orc.Events.returnToIdle = true;                                    // back to idle after one-shot motions
        orc.Events.Fired += (evt, state) =>
        {
            if (evt == MonsterEvents.Hit) Debug.Log("Deal damage now");    // attack, frame 8
        };
        orc.Play("attack");
    }
}
```

- `MonsterBuilder.Create(catalog, id, parent)` creates a monster and plays `idle`. To remove it, destroy `Root`.
- Assign the catalog in the Inspector. Ids are listed in [The monsters](monsters.md).
- `catalog.Find(id)` looks a monster up, `catalog.InCategory("Boss")` lists one category and `catalog.species` lists
  all 108. Random encounters only need a random index into one of these lists.

## Motions

| Motion | Frames | Plays | Event |
|---|---|---|---|
| `idle` | 24 | loop | |
| `running` | 12 | loop | |
| `attack` | 22 | once | `hit` at frame 8 |
| `damaged` | 11 | once | |
| `death` | 24 | once | |

The 8 Action Humanoids also have these:

| Motion | Frames | Plays | Event |
|---|---|---|---|
| `walk` | 24 | loop | |
| `attack2` | 22 | once | `hit` at frame 8 |
| `attack3` | 30 | once | `hit` at frame 14 |
| `guard` | 24 | loop | |
| `taunt` | 36 | once | |
| `spawn` | 30 | once | |

All motions run at 30 fps. `Play("attack")` plays any motion by name, and `HasMotion(name)` checks that a monster has
one, so ask `HasMotion("guard")` before you play an extra motion on any monster.

## Events

`MonsterEvents` sits on the monster's root:

- **`onHit`** (UnityEvent): the hit frame of an attack. Deal damage or spawn your projectile here.
- **`onEnd`** (UnityEvent): the last frame of a one-shot motion (attacks, damaged, death, taunt, spawn).
- **`Fired(eventName, stateName)`** (C# event): every event, with the motion it came from.
- **`returnToIdle`**: when on, every one-shot motion except death goes back to idle by itself. Death always stays on its last frame.

## Facing and placement

- Monsters face **left**. To face right, set the root's `localScale.x` to `-1`.
- The pivot is at the feet, bottom centre, so place the root on the ground line.
- The art is 32 pixels per unit. Keep the camera on a whole-pixel size for crisp pixels.

## Flashing a monster when it is hit

A monster is made of several sprite parts, so tint all of them together:

```csharp
foreach (var part in monster.GetComponentsInChildren<SpriteRenderer>())
    part.color = new Color(1f, 0.4f, 0.4f);   // set back to Color.white a moment later
```

## Custom actions

A custom action is a list of motions played in a row, for example *attack, attack, idle*. Saved monsters carry a
`MonsterActionPlayer`, which plays actions from the `MonsterActionLibrary` asset in their save folder
(`Units/MonsterActions.asset`). Fill the library in its Inspector, then:

```csharp
GetComponent<MonsterActionPlayer>().Play("double_attack");
```

The game sample shows the saved actions as a second row of buttons.
