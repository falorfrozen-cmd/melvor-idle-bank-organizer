# Bank Organizer for Melvor Idle 2

![Bank Organizer](images/header.png)

A mod for [Melvor Idle 2](https://store.steampowered.com/) (Steam) that sorts your whole bank into tabs and keeps new drops sorted. It builds on the tab layout of Easy Bank Setup, but routes items by what they are, so combat gear, skilling gear, ammo and everything else land in the right place.

Requires [Melvor Mod Loader](https://falorfrozen-cmd.github.io/MelvorModLoader/) 0.3.0+. Tested on Melvor Idle 2 v0.11.7.

## Features
- **15 tabs:** Inbox, Melee / Ranged / Magic Gear, Combat Gear, Skilling Gear, Ores & Bars, Wood & Seeds, Fish & Food, Craft & Fletch, Farm & Herbs, Magic, Collectables, Tools & Potions, Hunting & Drops.
- **Combat gear split by style** from its stats. Equal-stat capes and jewelry and light items go to Combat Gear.
- **Skilling Gear** for non-combat equipment (scythe, nets, pickaxes, skilling hats and gloves). Ammo goes to Craft & Fletch. Chests, nests and seaweed stay in Inbox so you can open them.
- **Sorting inside every tab:** gear by slot then strongest first, skilling gear by skill, food into sub-groups, everything else by stack gold value.
- **Auto-routing:** new items in Inbox move to their tab and the tab re-sorts.
- **Optional OneStyle junk filter** (appears only if OneStyle is installed): per item type, pick affixes (searchable list, AND / OR, minimum tier). Rolled gear that fails goes to a Junk tab. Uniques and locked stacks are never touched. Nothing is sold or deleted.
- Never changes the bank sort mode.

## Install
1. Install Melvor Mod Loader.
2. Download the zip from [Releases](../../releases) and extract so you have `Melvor Idle 2\mods\BankOrganizer\BankOrganizer.dll`.
3. Back up your save. Remove Easy Bank Setup from `mods` (it conflicts).
4. Start the game, load a character, press **F9** (or Mods menu > Bank Organizer), review the preview and press Apply.

## Build from source
Needs the .NET 10 SDK and the game installed. The project builds straight into the game's `mods` folder.

```powershell
dotnet build -c Release -p:GameDir="C:\Program Files (x86)\Steam\steamapps\common\Melvor Idle 2"
```

Close the game first, since it locks the DLL.

## Notes
- The game is in alpha; updates may need a rebuild. Back up your save before the first Apply.
- See [CHANGELOG.md](CHANGELOG.md) for updates and [DEVELOPERS.md](DEVELOPERS.md) if you make mods and want your items to sort correctly.
- No affiliation with Melvor Idle or its developers. This repository ships no game files.

## Thanks
Easy Bank Setup, Melvor Mod Loader, Malcs and the Melvor Idle team, OneStyle.

MIT license.
