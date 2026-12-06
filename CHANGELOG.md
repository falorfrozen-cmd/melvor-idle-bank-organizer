# Bank Organizer 0.3.0

## New
- **OneStyle junk filter** (optional, appears only if OneStyle is installed). Switch it on in the Bank Organizer window.
  - Separate Melee, Ranged and Magic pages.
  - One rule per item type (weapon, gloves, ring... or all types): pick an affix from a searchable list, add more with AND / OR, and choose the minimum tier that counts.
  - Rolled gear that misses its rule goes to a new **Junk** tab. Uniques, locked stacks and non-OneStyle gear are never touched. Nothing is sold or deleted.
  - Each rule shows how many items in your bank it affects and a plain-English summary.
  - The Junk tab only exists while the filter is on.
- **Sorting inside every tab**, not just routing:
  - Gear: by slot, then strongest first (item level, then tier). OneStyle item level and rarity are read directly.
  - Skilling Gear: by skill, then slot.
  - Fish & Food: baits, raw fish, cooked fish, raw meat, basic ingredients, cooked food.
  - Everything else: sub-groups, then highest stack gold value.
  - New drops re-sort their tab automatically.
- **Redesigned window**: compact, readable, searchable affix picker, ON/OFF switch, fits the screen with less scrolling.

## Changed
- Chests, nests and seaweed (anything openable) stay in Inbox.
- Equal-stat capes and jewelry and light items go to Combat Gear; Farmer's Scythe, nets and pickaxes go to Skilling Gear.

## Notes
- Tested on Melvor Idle 2 v0.11.7, Melvor Mod Loader 0.3.0. Back up your save before the first Apply.
- Upgrading: replace `BankOrganizer.dll`. Existing settings carry over.
