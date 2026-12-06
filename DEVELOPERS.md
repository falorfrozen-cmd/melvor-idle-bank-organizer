# Working with Bank Organizer (for mod developers)

How the mod decides where an item goes, so items your mod adds land in the right tab. All of this is in [`BankOrganizer.cs`](BankOrganizer.cs).

## Where items go

`Classify(Item)` returns a tab index, or `-1` to leave the item where it is. First match wins:

| # | Test on the item | Tab |
|---|---|---|
| 1 | Has `OpenableCapability` (chests, nests, seaweed) | Inbox (so you can open it) |
| 2 | Id is in one of the explicit lists (ores, logs, fish, hides, runes...) | that list's tab |
| 3 | Has `EquipmentCapability` and `ToolbeltCapability` and `WeaponCapability` (e.g. Farmer's Scythe) | Skilling Gear |
| 4 | `EquipmentCapability` with `CanEquipQuantity` and type Ammo or has a weapon capability (arrows, javelins) | Craft & Fletch |
| 5 | Equipment with no weapon capability, not Ammo, no stats, no power/protection ratings and no `Combat` bank tag | Skilling Gear |
| 6 | Any other equipment: style from stats (below) | Melee / Ranged / Magic Gear, or Combat Gear |
| 7 | `FoodCapability` | Fish & Food |
| 8 | `ToolbeltCapability`: id ends `Key` or contains `ChestKey` | Collectables |
| 9 | Toolbelt, not stackable and not consumed, slot starts `Combat` | Combat Gear |
| 10 | Toolbelt, not stackable and not consumed, any other slot | Skilling Gear |
| 11 | Other toolbelt items (potions, scarecrows, charms that get consumed) | Tools & Potions |
| 12 | `HuntingTrapCapability` or `BuryCapability` | Hunting & Drops |
| 13 | `FishingBaitCapability` | Fish & Food |
| 14 | `CompostCapability` | Farm & Herbs |
| 15 | Description is exactly "Valuable item to be sold.", or id ends `Key` / `KeyHalf`, or contains `ChestKey` | Collectables |
| 16 | Id ends `Rune` | Magic |
| 17 | Fallback: the item's **product** bank tags, in this order: Woodcutting, Mining, Fishing, Farming, Hunting, Ranching, Cooking, Herblore, Smithing, Crafting, Fletching, Runecrafting, Beastcrafting, Firemaking, Magic | matching tab |
| 18 | Nothing matched | unchanged |

**To make your item land where you want:** give it the right capability (a potion needs a consumed toolbelt capability, a food item a food capability) and, for materials, a product bank tag of the skill that makes it. Items with none of these stay where the game put them.

### Combat style (step 6)

Equipment damage type is always "Normal", so the style comes from the stat profile:
- Melee: Stab, Slash, Crush, Block bonuses and `MeleeStrengthBonus`.
- Ranged: Accurate, Powerful, LongRange and `RangedStrengthBonus`.
- Magic: Offensive, Defensive and `MagicDamageBonus`.
- Overrides: ammo and bows, crossbows, javelins, boomerangs and throwing hammers are Ranged; staves and wands are Magic; non-weapons with `Mage` or `Wizard` in the id are Magic; ids with `Lantern` or `Pumpkin` are Combat Gear.
- Equal-stat capes, rings and amulets, and gear with tiny stats, go to Combat Gear.

If your gear has unusual stats, check `preview.txt` after pressing F9 to see where each item would go.

## Sorting inside a tab

`SortTab` sorts with the game's own `StackableInventory.SortItems`. It never changes the bank's sort mode.
- Group first (`Group(tab, item)`): gear by slot, skilling gear by skill and slot, food by type, materials by kind.
- Then gear by item level (highest first), then the game's default order (`DefaultSortOrder`, highest first). Everything else sorts by stack gold value (`SellsFor.Quantity * Quantity`).
- Level is the highest `LevelCondition` in the item's `EquipmentCapability.Requirements`, unless the OneStyle record gives an item level.

## Items created while the game runs

Items registered at runtime (the OneStyle ones have ids starting `OsR`) are not in the item registry when Apply runs, so they cannot be pre-routed. Instead, once Apply has run (`auto.on` exists), every ~1 second the mod checks Inbox and moves anything it can classify. It re-sorts only the tabs it touched. This only needs your item to land in Inbox, which the game does by default.

## OneStyle integration (optional, by reflection)

The mod has no compile-time reference to OneStyle. At runtime it:
1. Looks for a loaded assembly named `OneStyle`.
2. Calls `OneStyle.RareItems.RecordOf(Item)` (public static) for items whose id contains `OsR`.
3. Reads `ILvl` (int), `Rarity` (enum cast to int: 0 Normal, 1 Magic, 2 Rare, 3 Rare4, 4 Unique) and `Affixes` (a list of objects with `Id` string and `Tier` int, T1 best).
4. Reads the affix list for the settings window from `OneStyle\data\affixes.json` next to the mod folder (fields `Id`, `Name`, `Text`, `Slots`).

Everything is wrapped in a try/catch. If any of it is missing the mod falls back to normal behaviour and the filter's window is hidden.

### If you want your own mod's items filtered or sorted the same way

Today the integration is hard-wired to OneStyle's names. To hook another mod in, expose the same shape, a public static `RecordOf(Item)` returning an object with `ILvl`, `Rarity` and `Affixes`, or open an issue or pull request to generalise the lookup (for example a small interface, or a JSON file mapping item ids to tabs).

## Files the mod writes (in `mods\BankOrganizer\`)

| File | Purpose |
|---|---|
| `settings.json` | OneStyle filter settings (on/off, rules per style) |
| `preview.txt` | Every planned move, plus one line per OneStyle item with its affixes and where it would go |
| `auto.on` | Marker: delete it to stop auto-routing new items |

## Build

See the README. The project references three game assemblies by path (`MelvorModLoader.dll`, `GodotSharp.dll`, `GamesByMalcs.Melvor2.dll`) with `Private=false`, so no game files are copied or shipped. Set `-p:GameDir=` to your install.
