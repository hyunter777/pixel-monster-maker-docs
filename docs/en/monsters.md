# The monsters

Every monster is one whole character, made from its own concept art with its own skeleton. Variety comes
from many species, not from swapping parts.

| Category | Monsters |
|---|---|
| Humanoid | 23 |
| Action Humanoid | 8 |
| Beast (four-legged) | 15 |
| Insect (many-legged) | 6 |
| Serpent (5 snakes and 9 snake-bodied nagas) | 14 |
| Flying | 15 |
| Blob | 15 |
| Boss | 12 |
| **Total** | **108** |

All 108 have the same 5 motions (`idle`, `running`, `attack`, `damaged`, `death`) at 30 fps. See
[Motions](game.md#motions) for frame counts and events.

The 8 **Action Humanoids** move in 3D before each frame is turned into pixels, so arms, legs and weapons keep their shape
through big swings. They share one skeleton, their faces change with the motion, and they have 6 extra motions: `walk`,
`attack2`, `attack3`, `guard`, `taunt` and `spawn`.

## Size classes

Each monster has a size class: **Small** (6), **Medium** (90) or **Boss** (12). Monsters keep their real pixel size, so a
boss is larger than a goblin at the same pixels per unit.

## Every monster and its id

Use the **id** with `MonsterBuilder.Create(catalog, id)` and `catalog.Find(id)`.

### Humanoid (23)

| Name | id | Size |
|---|---|---|
| Orc Warlord | `orc_warlord` | Medium |
| Goblin Scout | `goblin_scout` | Medium |
| Skeleton Warrior | `skeleton_warrior` | Medium |
| Orc Brute | `orc_brute` | Medium |
| Zombie Shambler | `zombie_shambler` | Medium |
| Imp Caster | `imp_caster` | Medium |
| Cultist Acolyte | `cultist_acolyte` | Medium |
| Cursed Bone Knight | `bone_knight` | Medium |
| Swamp Lizardman | `lizardman` | Medium |
| Mummy Revenant | `mummy_revenant` | Medium |
| Vampire Assassin | `vampire_assassin` | Medium |
| Ratman Plaguebringer | `ratman_plague` | Medium |
| Pale Ghoul | `pale_ghoul` | Medium |
| Skeleton Archer | `skeleton_archer` | Medium |
| Kobold Shade | `kobold_shade` | Medium |
| Mushroom Brute | `mushroom_brute` | Medium |
| Goblin Shaman | `goblin_shaman` | Medium |
| Minotaur Brute | `minotaur_brute` | Medium |
| Cave Troll | `cave_troll` | Medium |
| Gnoll Raider | `gnoll_raider` | Medium |
| Shadow Wraith | `shadow_wraith` | Medium |
| Lantern Reaper | `lantern_reaper` | Medium |
| Frost Yeti | `frost_yeti` | Medium |

### Action Humanoid (8)

| Name | id | Size |
|---|---|---|
| Oni Berserker | `oni_berserker` | Medium |
| Werewolf Ravager | `werewolf_ravager` | Medium |
| Phantom Samurai | `phantom_samurai` | Medium |
| Deep-Sea Fishman | `deepsea_fishman` | Medium |
| Treant Guardian | `treant_guardian` | Medium |
| Dark Elf Blade | `darkelf_blade` | Medium |
| Pumpkin Knight | `pumpkin_knight` | Medium |
| Plague Doctor | `plague_doctor` | Medium |

### Beast (15)

| Name | id | Size |
|---|---|---|
| Dire Wolf | `dire_wolf` | Medium |
| Hellhound | `hellhound` | Medium |
| Razor Boar | `razor_boar` | Medium |
| Alpha Hellhound | `alpha_hellhound` | Medium |
| Sewer Rat | `sewer_rat` | Medium |
| Bone Hound | `bone_hound` | Medium |
| Void Panther | `void_panther` | Medium |
| Armored Wolf | `armored_wolf` | Medium |
| Crystal Beast | `crystal_beast` | Medium |
| Cave Bear | `cave_bear` | Medium |
| Frost Sabertooth | `frost_sabertooth` | Medium |
| Fire Salamander | `fire_salamander` | Small |
| Nightmare Steed | `nightmare_steed` | Medium |
| Thorn Stag | `thorn_stag` | Medium |
| Stone Basilisk | `stone_basilisk` | Medium |

### Insect (6)

| Name | id | Size |
|---|---|---|
| Venom Spider | `venom_spider` | Small |
| Desert Scorpion | `desert_scorpion` | Medium |
| Cave Beetle | `cave_beetle` | Medium |
| Cavern Crab | `cavern_crab` | Medium |
| Giant Ant | `giant_ant` | Medium |
| Blade Mantis | `blade_mantis` | Medium |

### Serpent (14)

| Name | id | Size |
|---|---|---|
| Sand Worm | `sand_worm` | Medium |
| Venom Viper | `venom_viper` | Small |
| Royal Cobra | `royal_cobra` | Medium |
| Frost Serpent | `frost_serpent` | Medium |
| Abyss Eel | `abyss_eel` | Small |
| Medusa | `medusa` | Medium |
| Naga Warrior | `naga_warrior` | Medium |
| Lamia | `lamia` | Medium |
| Cobra Queen | `cobra_queen` | Medium |
| Naga Sea Witch | `naga_sea_witch` | Medium |
| Frost Naga | `frost_naga` | Medium |
| Desert Lamia | `desert_lamia` | Medium |
| Gorgon Matriarch | `gorgon_matriarch` | Medium |
| Naga Guard | `naga_guard` | Medium |

### Flying (15)

| Name | id | Size |
|---|---|---|
| Vampire Bat | `vampire_bat` | Medium |
| Stone Gargoyle | `stone_gargoyle` | Medium |
| Storm Imp | `storm_imp` | Medium |
| Crimson Wyvern | `crimson_wyvern` | Medium |
| Sky Drake | `sky_drake` | Medium |
| Bone Harpy | `bone_harpy` | Medium |
| Plague Mosquito | `plague_mosquito` | Medium |
| Void Manta | `void_manta` | Medium |
| Ember Crow | `ember_crow` | Medium |
| Bone Gargoyle | `bone_gargoyle` | Medium |
| Phoenix Wyvern | `phoenix_wyvern` | Medium |
| Storm Harpy | `storm_harpy` | Medium |
| Carrion Vulture | `carrion_vulture` | Medium |
| Ghost Owl | `ghost_owl` | Medium |
| Giant Hornet | `giant_hornet` | Medium |

### Blob (15)

| Name | id | Size |
|---|---|---|
| Emerald Slime | `slime` | Small |
| Magma Horror | `magma_horror` | Medium |
| Frost Jelly | `frost_jelly` | Small |
| Mimic Sentinel | `mimic_sentinel` | Medium |
| Beholder Tyrant | `beholder_tyrant` | Medium |
| Void Lord | `void_lord` | Medium |
| Plague King | `plague_king` | Medium |
| Acid Ooze | `acid_ooze` | Medium |
| Crystal Cube | `crystal_cube` | Medium |
| Eyeball Mass | `eyeball_mass` | Medium |
| Flesh Horror | `flesh_horror` | Medium |
| Shadow Puddle | `shadow_puddle` | Medium |
| Amber Hive | `amber_hive` | Medium |
| Skull Eater | `skull_eater` | Medium |
| Sword Slime | `sword_slime` | Medium |

### Boss (12)

| Name | id | Size |
|---|---|---|
| Ogre Warlord | `ogre_warlord` | Boss |
| Ancient Golem | `ancient_golem` | Boss |
| Demon Lord | `demon_lord` | Boss |
| Lich King | `lich_king` | Boss |
| Void Titan | `void_titan` | Boss |
| Kraken Titan | `kraken_titan` | Boss |
| Siege Juggernaut | `siege_juggernaut` | Boss |
| Plague Behemoth | `plague_behemoth` | Boss |
| Frost King | `frost_king` | Boss |
| Fallen Seraph | `fallen_seraph` | Boss |
| Crimson Wyrm | `crimson_wyrm` | Boss |
| Bone Dragon | `bone_dragon` | Boss |

