# Scripting API

Everything is in the `FlyCat.PixelMonsterStudio` namespace (runtime assembly `PixelMonsterStudio.Runtime`).

## MonsterCatalog

ScriptableObject that lists every monster: `Assets/PixelMonsterStudio/Generated/MonsterCatalog.asset`.

| Member | Description |
|---|---|
| `species` | `List<Species>`: all 108 monsters. |
| `Find(string id)` | The species with that id, or `null`. |
| `InCategory(string category)` | The species of one category, in display order. |
| `Count(string category)` | How many species a category has. |
| `Categories` | `"Humanoid", "Action Humanoid", "Beast", "Insect", "Serpent", "Flying", "Blob", "Boss"`. |
| `MotionNames` | `"idle", "running", "attack", "damaged", "death"`: every monster has these. |
| `ExtraMotionNames` | `"walk", "attack2", "attack3", "guard", "taunt", "spawn"`: Action Humanoids only. |

### MonsterCatalog.Species

| Field | Description |
|---|---|
| `id` | The key games use, e.g. `"goblin_scout"`. |
| `displayName` | Name shown on the card, e.g. `"Goblin Scout"`. |
| `category` | One of `Categories`. |
| `sizeClass` | `Small`, `Medium` or `Boss`. |
| `heightPx` | Standing height in pixels. |
| `prefab` | The ready monster prefab. |
| `controller` | Its Animator Controller. |
| `thumbnail` | Card picture (may be empty). |
| `motions` | The motion names this monster has. |

## MonsterBuilder

Creates a monster in the scene.

| Member | Description |
|---|---|
| `static Create(catalog, id, parent = null, sortingLayer = 0)` | Creates the monster and plays `idle`. |
| `Root` | The monster's GameObject. Destroy it to remove the monster. |
| `Animator`, `Events`, `Unit` | Its Animator, `MonsterEvents` and `MonsterUnit`. |
| `Species` | Its catalog entry. |
| `Play(string motion, float normalizedTime = 0)` | Plays a motion by name. |
| `HasMotion(string motion)` | Whether the monster has that motion. |
| `CurrentState` | The motion playing now. |
| `Actions` | Its `MonsterActionPlayer`. |

## MonsterUnit

On every monster prefab.

| Member | Description |
|---|---|
| `Play(string motion, float normalizedTime = 0)` | Plays a motion by name. |
| `speciesId` | The catalog id of the monster. |
| `displayName` | The name it was saved under (empty: the species name). |

## MonsterEvents

On every monster prefab. See [Events](game.md#events).

| Member | Description |
|---|---|
| `onHit`, `onEnd` | UnityEvents for the hit frame and the end of a one-shot motion. |
| `Fired` | `event Action<string eventName, string stateName>` for every event. |
| `returnToIdle` | Go back to idle after every one-shot motion except death. |
| `Hit`, `End` | The event names `"hit"` and `"end"`. |

## MonsterActionPlayer and MonsterActionLibrary

See [Custom actions](game.md#custom-actions).

| Member | Description |
|---|---|
| `MonsterActionPlayer.library` | The `MonsterActionLibrary` it plays from. |
| `MonsterActionPlayer.Play(string actionName)` | Plays a saved action. Returns `false` if there is none with that name. |
| `MonsterActionPlayer.Stop()` | Stops the action. |
| `MonsterActionPlayer.IsPlaying`, `Current` | Whether an action plays, and which. |
| `MonsterActionPlayer.StepStarted`, `Finished` | Events for each step and for the end of the action. |
| `MonsterActionLibrary.actions` | The list of actions; each has a `name` and `steps` (motion + repeat). |
| `MonsterActionLibrary.Find(name)`, `Put(action)`, `Remove(name)` | Look up, add or replace, and remove an action. |
