# Opportunist player guide

[Back to overview](../README.md) · [Руководство на русском](Guide.ru.md)

**New in 0.24.0**

Smart enhancements checks both poison and stone on each weapon. Open Effect Timers to show durations on ability icons and a separate Death Mark badge that follows the original enemy. Reset your Pickpocket Haul session without losing daily totals or history. Pick Pocket now recognizes satyrs. Russian clients automatically use the translated interface.

Cyrillic spell search is case insensitive. Slash commands are the same in both languages.

## Features

- **Any spell can be tracked.** Defaults are Sinister Strike, Riposte, and Slice and Dice. Add abilities from the settings window (`/opp` → *Abilities* → *Add spell*) or with `/opp add <id|name>`; remove the ones you do not need.
- **Energy bar** with a numeric readout; width and height are configurable.
- **Slice and Dice ready highlight.** In combat, when SnD is not active, combo points are available, and energy is sufficient, the icon glows gold.
- **Dual spec.** Each Rogue has a separate bar for each talent group, even when both builds use the same tree. The active layout loads on login and on a group switch.
- **Spec presets.** The addon detects Combat / Assassination / Subtlety and loads a starting set. The Subtlety preset uses **Garrote, Hemorrhage, Shank, Eviscerate, Rupture and Death Mark** (when learned); **Slice and Dice is not included by default** and can be added manually. The **Profiles → Defaults** button in settings reloads the set for the current spec after confirmation. Riposte works in any tree when learned.
- **Assassination.** Mutilate shows readiness and optional energy. Eviscerate shows readiness and requires combo points. Neither icon shows a cooldown sweep. Slice and Dice tracks the buff, Shank and Cold Blood show cooldowns, and Riposte joins the starting bar if learned.
- **Combo points.** A separate panel with 5 or 6 round pips (based on the talent and `UnitPowerMax`), a center-out gold fill, and a small pop animation when a point is gained. It moves independently of the spell bar and poison tiles while still following the global Lock/Unlock state. Settings: show, hide when empty, size, spacing.
- **Weapon Enhancements.** Right-click MH or OH to save a poison and a sharpening stone or weightstone for that hand. Left-click to apply one enhancement at a time, poison first if both are needed. **Smart enhancements** is on by default. It uses the warning thresholds **Minutes left** for both effects and **Charges left** for poison, even with alerts off. Defaults are 2 minutes and 10 charges. Set charges to 0 to ignore them. When both effects are current, left-click does nothing. Turn off smart enhancements to alternate poison and stone on every click. Hover to see the next item. Clear removes one choice. Confirm any replacement prompt yourself. When a weapon has both effects, the poison stays on the main tile and the stone appears below with its own timer. Each effect triggers its own warning. Only poisons show charges. OH hides when empty. Adjust warning thresholds and sound on this page. The craft button opens the Poisons profession.
- **Combat layout.** New Combat profiles and **Profiles → Defaults** place Riposte and Slice and Dice on the left. The lower row contains Sinister Strike, Eviscerate, Shank, Blade Flurry and Adrenaline Rush when learned. Icons move independently at 42 px. Use **Line up** before enabling **Move as one bar** for a single row.
- **Clickable spell icons.** Left-click casts the spell through a secure action button; right-drag moves the icon (or the whole grouped bar). Other panels are moved with left-drag while unlocked.
- **Lock / Unlock.** The HUD is locked by default. Use *Unlock elements* in `/opp`, close the window, and drag (icons use right-drag). *Lock elements* prevents accidental movement while keeping left-click casting functional.
- **Minimap button.** Left-click to open settings, right-click to toggle **Pickpocket Haul**. Drag the button to reposition it.
- **Pickpocket Haul.** Click the X in the top-right corner to hide the window without losing its position or statistics. An optional shortcut is available under WoW Key Bindings → AddOns → Opportunist → Toggle Pickpocket Haul. No key is assigned by default.
- **Settings** open with `/opp`. Use Layout for appearance, Abilities for tracked spells, Energy & Combo for resources and Combat for Riposte, buffs and auto-attacks. Weapon Enhancements, Pick Pocket and Lockpicking each have a page. Save or restore presets in Profiles. Preview and lock controls are always available.
- **Icon states:** green border — usable; blue tint — not enough energy; gold — proc (Riposte after a parry); timer — buff or cooldown.
- Riposte lights up after a parry. The SnD timer is estimated from spent combo points when the client does not expose an exact aura expiration time.
- In `/opp` → **Combat**, enable **Riposte only on proc** to show Riposte only during a proc. While locked, this indicator ignores clicks. Use your normal keybind to cast. To reposition it, unlock the HUD, enable **Preview** and right-drag the icon. Turn **Preview** off to hide it again. Changes during combat apply after combat.

## Bag lockboxes

### Lockbox Manager

Left-click the lockbox icon to toggle the manager. Right-drag it to save a new position. The icon counts all recognized lockboxes in your bags, including unlocked boxes. It hides in combat or when the count reaches zero. Toggle it under **Lockpicking → Show manager icon**.

Open **Lockpicking → Lockbox Manager** or enter `/opp boxes` outside combat. Each type shows the required skill and counts of pickable, blocked, unlocked and unverified (?) boxes. Skill colors use the map's approximate training bands. Busy slots are skipped.

**Pick next** attempts one lock, prioritizing potential skill gains. Wait for the cast, then click **Open next** to open one unlocked box. The next items appear below the buttons. Loot follows your game settings. Close trading windows and release modifiers. The list refreshes automatically, including delayed unlocks. **Refresh** remains available for a manual check. The manager works independently of the right-click option.

### Right-click in bags

In `/opp` → **Lockpicking**, **Right-click bag lockboxes** is enabled by default. It runs independently of the map filter and EasyLockpick.

1. Out of combat, hover over a locked box in your backpack or four equipped bags. Default bags and Bagnon are supported.
2. When the key appears, right-click the box to cast Pick Lock. If the client cannot pass left clicks through the button, right-click the gold-bordered key in the center of the slot.
3. Wait for the unlock to finish. Right-click again to open the box normally.

You need Pick Lock and Thieves' Tools. Known lockboxes, junkboxes and locked fishing chests require a readable lock line. When both ranks are known and your skill is too low, a red tooltip line shows your skill, the requirement and how many points you need. Right-click to see the warning on screen. Red locks and requirements above your reported skill keep their normal behavior. Close merchant, trade, mail, bank and auction windows. Use an unmodified right-click. If you also use EasyLockpick, keep its modifier set to Alt, Ctrl or Shift.

## Lockpicking map

Open **Lockpicking** in `/opp` to configure recording, map pins and minimap pins independently.

**Skill-ups only** is on by default for zone maps, continent overviews and the minimap. With 223 skill and no bonuses, locks requiring 150, 175 and 200 remain visible. Locks requiring 110 or 225 are hidden. The filter works independently of **Skill colors**. It hides unknown requirements and shows no locations at the character's skill cap or when the skill is unavailable.

Use `/opp chest all` to turn the filter off and `/opp chest train` to restore it. Personal records are preserved. A pin marks a potential spawn location even after a recent opening.

- **Skill colors** uses the Rogue's current Lockpicking skill on both maps. Red means below the requirement after bonuses. Orange, yellow, green and grey indicate high, medium, low and unlikely chances of gaining a point. Light blue indicates unknown difficulty.
- Estimated difficulty compares base skill with the opening rank. Yellow starts at +25, green at +50 and grey at +100 or skill 300. Continent pins use the hardest accessible tier or the lowest requirement if none is within reach.
- Tooltips show your current skill. Disable **Skill colors** to restore status colors. Green then means opened, red means a low-skill attempt, gold means a manual mark and blue means a reference site.
- Hover a zone pin to see coordinates and the requirement if available. **Shift + right-click** removes it.
- Minimap pins pulse within 25 yards. Use the map and minimap to locate nearby chests.
- `/opp chest` or **Mark here** records your position manually. `/opp chest count` counts locations in your zone.

Locations use your Rogue's position at the attempt. Nearby records merge within about 8 yards. Pins show past discoveries and do not predict respawns. All Rogues on the account share `OpportunistChests`, which survives **Reset all**.

Recognition depends on readable object, cast, error or loot source data. Use a manual mark if these are unavailable or the name is unrecognized. Name and error matching covers English and Russian. Reference for practice chest IDs — [Icy Veins](https://db.icy-veins.com/wow-forever/objects/chest/?page=8) / [Wowhead](https://www.wowhead.com/classic/object=123330/buccaneers-strongbox).

Hover over a zone map or minimap pin for the chest name, required rank and estimated skill-up range when available. Ranks refer to skill before opening. For example, an attempt at 169 in the 70–169 band can raise skill to 170. Individual gains are not guaranteed.

The estimate uses the [Forever rule described by Cutpurse’s Compass](https://www.curseforge.com/wow/addons/cutpurses-compass). The upper bound is the opening rank plus 99, capped at 299. Skill is also capped at five times character level. [Practice box reports vary](https://www.zockify.com/forever/rogue/lockpicking/).

**Classic reference sites** shows 136 reference pins across 13 zones on the world map and minimap. Hover over the continent overview to see each zone's ranks. Open a zone and hover over a pin for coordinates and its minimum skill. For example, Badlands has both 150 and 175 locks. Pins use the Pick Lock spell icon. Personal discoveries are stored separately and take priority.

Coordinates and ranks are from ClassicDB by object ID, including [179486](https://classicdb.ch/?object=179486) and [179498](https://classicdb.ch/?object=179498). The main route was cross-checked against the [Forever guide](https://wowforever.gg/en/guides/rogue-lockpicking-1-300/). Locations and ranks may differ in Forever. Training boxes aboard the ship near Ratchet and at Alther's Mill share a pin at each site.

## Setting up dual spec

1. Log in on your Rogue and select a talent group.
2. Open `/opp`. Check the slot and tree above the tracked spells, then edit the bar as usual.
3. Switch talent groups in game. A new slot starts with the preset for the detected tree. Customize the second bar and switch back to restore the first.

Changing trees within a slot restores the latest layout for that tree. A new tree starts with its manual preset if available, otherwise with learned abilities from the default preset. Each layout stores the list, order, coordinates, icon size, spacing, grouping, Improved SnD, all Glow settings and learned cooldown durations. Each slot and talent tree remembers its own finisher thresholds, SnD electric glow and Shank max efficiency. Energy, combo point, short buff, weapon enhancement and swing timer positions follow each profile and manual preset. Panel appearance, poison preferences, Haul and global scale stay shared. Secure button changes wait until combat ends.

Outside combat, click **Save preset** (`/opp save`) to keep one manual copy per character, slot and tree. **Load preset** (`/opp load`) restores that layout, Glow settings and Improved SnD, keeping learned cooldowns and shared settings. Overwriting or loading asks for confirmation. Switching slots automatically restores your latest edits and leaves the manual copy intact.

Use `/opp profiles` to see both slots. **Profiles → Defaults** restores the active starting spell list. **Reset all** clears all automatic and manual presets for this character, plus shared settings and statistics. The addon uses the talent tree as a fallback on clients without a group API. Profiles are kept in the per-character variable `OpportunistProfiles`.

To display energy values above the bar fill, open `/opp` and enable **Energy & Combo → Show numbers**.

## Installation

1. Copy the `Opportunist` folder into `...\Interface\AddOns\`.
2. In game, type `/opp` to open settings.

Open settings with `/opp`. The legacy alias has been retired.

- **Energy & Combo → Cost marker** (off by default) uses Sinister Strike, Hemorrhage or Mutilate. Click the adjacent button to cycle through tracked spells and Auto. **Manual cost** overrides the threshold. Set it to 0 to use game data. Unavailable costs hide the marker. The selection is saved with each talent slot.
- **Glow → Shank max efficiency** is off by default. Gold sparks appear when Shank is ready and the entire energy return fits after paying the attack cost. Subtlety also requires 3 or fewer combo points. Hover over the setting to check the detected Flash of Steel rank. A learned talent with an unknown rank is treated as 5/5.
- **Combat → MH/OH swing timers** is on by default. Gold tracks the main hand and blue tracks the off hand. Each bar fills after a swing, counts down in seconds and hides when the interval ends. Speed changes may only be reflected at the next swing. Use `/opp test` for simulated 2.6 and 1.4 second cycles. Use `/opp move`, left-drag the pair together, then `/opp lock`.
- **Layout → Show keybinds** displays compact labels on icons at least 24 pixels wide. Supports standard bars and macros that report a spell ID. S, C and A stand for Shift, Ctrl and Alt. Long bindings are hidden.
- **Energy & Combo → Style** cycles through dots, squares and bars. **Full combo alert** changes their color at the cap. Preview with `/opp test`.

## Commands

```
/opp                     open settings
/opp move                unlock and close settings
/opp group on|off        grouped bar / individual icons
/opp add 5171            add a spell by ID
/opp add slice           add a spell by name
/opp remove 5171         remove a spell
/opp list                list tracked spells
/opp boxes               open Lockbox Manager
/opp box                 diagnose bag lockboxes after hovering over one
/opp chest               mark your current location
/opp chest train         show only eligible skill-up sites
/opp chest all           disable the skill-up filter
/opp chest count         show chest count for this zone
/opp save                save the active spec bar
/opp load                restore the saved bar for this spec
/opp profiles            show the current and saved talent groups
/opp arrange             line icons up
/opp resetpos            reset positions
/opp lock | /opp unlock       lock / allow moving
/opp energy on|off       energy bar
/opp swings on|off       main-hand and off-hand swing timers
/opp supplies            stock targets and shopping list
/opp weapons on|off      weapon panel (also /opp poison on|off)
/opp labels on|off       icon labels
/opp hide on|off         hide out of combat
/opp imp [auto|0-3]      check Improved SnD, enable detection or set the rank manually
/opp buffs on|off        short buff row
/opp thief               Master Thief
/opp stolen              pickpocket totals
/opp haul                toggle Pickpocket Haul
/opp haul on|off         explicitly show or hide Pickpocket Haul
/opp pocketsreset        clear remembered "no pockets" mobs
/opp test                preview mode
/opp probe               diagnostics
/opp debug               combat log to chat (parries, auras, casts)
/opp reset               confirm a full settings and statistics reset outside combat
```

## How it works on Forever

Forever is a modern client with secret values and no combat log for addons, so Opportunist:

- **Energy** may arrive as a secret value: it cannot be added or compared, but it can be passed to `StatusBar:SetValue` and `FontString:SetText`. The bar works; "enough energy" is determined from `C_Spell.IsSpellUsable` and its `noPower` flag, the same way the default UI does it.
- **Auras** are looked up by spell ID (`C_UnitAuras.GetPlayerAuraBySpellID`), with a name fallback. If `expirationTime` is secret, the timer is estimated from the cast and spent combo points.
- **Riposte** in proc-only mode needs a player parry or the Riposte activation overlay. The indicator stays hidden when the client reports that you cannot use Riposte or reach your target. The regular button also supports a time-limited fallback when the spell becomes usable.
- The addon uses `issecretvalue` to check restricted values. Timers estimated from public events can differ from server times.

Limitations:

- The SnD timer is an estimate when the client does not expose the exact aura expiration.
- Special handling (Riposte window, SnD timer from combo points) is attached to the `riposte` / `snd` keys. Other ranks or manually added IDs behave like regular spells (aura / cooldown / usability).

## Death Mark

**Combat → Death Mark timer** shows the time to detonation on the tracked icon. The countdown uses your target debuff when available or six seconds from a successful cast. Changing targets clears the cast timer. The icon resumes its normal cooldown display when the mark ends.

## Improved Slice and Dice

In **Combat**, enable **Hide SnD out of combat** to hide just the main Slice and Dice icon between fights. Preview still shows it. Stationary gold sparks indicate that Riposte or Slice and Dice is ready. Once Slice and Dice is active, blue arcs travel around the icon.

Under **Glow**, enable gold highlights for individual finishers. Eviscerate, Rupture, Kidney Shot, Expose Armor and Death Mark start at 5 CP. New profiles enable Slice and Dice and Eviscerate in all specs, plus Death Mark in Subtlety. Other finishers start disabled. Profiles and presets store each setting. Select 1–5 CP for each ability and add its icon under **Abilities**. The highlight appears in combat when the ability is ready. If the game hides cooldown times, Opportunist still checks ability usability and tracks successful Kidney Shot and Death Mark casts across ranks. The icon stays visible below the threshold. Changing the threshold enables the highlight. Use `/opp glow` to check tracked finishing moves, including Rupture and Death Mark. Use `/opp evis` for Eviscerate alone.

**Glow → SnD glow min CP** sets the minimum combo points for the gold Slice and Dice ready glow (1–5, default 2). Profiles and presets save this value. The active buff timer is unaffected.

With **Venom** learned, the short-buff row shows a six-second timer after a successful Shank. The timer follows the active buff when its expiration is available.

In **Combat**, turn off **SnD in short buffs** to remove Slice and Dice from the short-buff row only. **Glow → SnD electric glow** controls the animation on both icons. The arcs turn orange and speed up in the last five seconds. Turn the effect off to keep a steady border and countdown.

In **Combat**, **Auto Improved SnD** is on by default. Use /opp imp to see the rank and source. **Auto** uses the detected rank. **Fallback** uses **Manual rank** if talent data is unavailable. Uncheck Auto to force **Manual**. Each preset saves both settings. The rank affects the duration estimate on cast. The timer uses the actual remaining time when the client provides it.

## Rogue Supplies

1. Open **Weapon Enhancements → Rogue Supplies** or type `/opp supplies`. On **Stock**, use **+** and **−** to set each target. Hold Shift for steps of five. Zero disables tracking. Each rank has its own target shared across this character's specs.
2. **Alerts** reports shortages in chat at login and when stock falls below a target. Restocking re-arms the alert.
3. Use **Open Poisons** once and again after learning recipes. The addon remembers available ingredients for learned poisons. **Shopping list** combines shared ingredients and deducts bag contents. Unknown recipes leave the finished poison on the list.
4. Click **Rogue Supplies** beside a vendor window or Shift-click the minimap icon to open the shopping list. **Need** counts individual items. **Cost** rounds up to whole bundles. **Vendor subtotal** includes only available money purchases at this vendor. When a vendor sells ingredients for a known recipe, the list favors those over the finished poison. **Buy** shows the quantity and cost for one click. It buys up to the remaining need in whole bundles, limited by vendor stock, transaction size and your money. Click again after the bag count updates if more are needed. Craft manually.
5. **Buy all reagents** shows the price of missing poison ingredients available here across all pages. Hover to check quantities and bundle rounding. One click submits the order in vendor-sized batches. Other supplies and finished poisons are excluded. If your money is insufficient or the order changes before the click, nothing is purchased. Check the remaining list after bag updates if a purchase is interrupted.

## Master Thief

Under **Pick Pocket**, set **Dungeon badges** independently of **World & raid badges**. Both inherit the previous badge setting on upgrade. Enemy nameplates must be visible.

Click **Stats** in Haul or type `/opp thief` to open **Master Thief**. Compare farming spots, review loot by creature type or NPC and browse stolen items. Use **Pick Pocket** settings for single-line **Compact Haul** and the target timer.

Hourly income includes coins and vendor prices known at loot time. It appears after one active minute. Time accrues to the last pick location and pauses after 60 seconds without another pick. **Places** highlights your highest hourly rate among areas with at least five picks and one active minute.

**Target timer in Haul** estimates the selected NPC’s refill using **Restock (min)**. Actual server timing can vary. Existing totals and NPC records remain available. Place, creature type and item reports start with 0.19.0. **Clear history** clears these reports too.

## Add-on policy

Development follows the [Blizzard UI Add-On Development Policy](https://us.forums.blizzard.com/en/wow/t/ui-add-on-development-policy/24534) and the [Blizzard EULA](https://www.blizzard.com/en-us/legal/2c72a35c-bf1b-4ae6-99ec-80624e1b429c/blizzard-end-user-license-agreement).

- The addon is free and distributed as readable Lua source without ads or donation requests.
- Spells and poisons require a player click on a secure button. If the game prompts to replace a poison, the player confirms it.
- The addon sends no chat commands and performs no background character control. Diagnostic output stays local.
- Restricted GUIDs are excluded from per-mob records. Available pickpocket loot still contributes to Haul totals.

This is an independent project. No Blizzard approval is implied.

## Diagnostics

```
/opp probe
```

Prints build/interface, spec, tracked spells with IDs, `known/usable/noPower`, cooldowns, auras, energy, combo points (`UnitPower` and `GetComboPoints`), poison state, and element positions.

If something behaves unexpectedly, enable `/opp debug` and play a fight: parries, Riposte/SnD changes, and casts with combo point counts are written to chat. Run it again to disable.

## Tests

`tests/run_tests.lua` contains unit tests against mocked WoW APIs (Lua + `lupa`):

```bash
python -c "import pathlib; from lupa.lua51 import LuaRuntime; LuaRuntime(unpack_returned_tuples=True).execute(pathlib.Path('Opportunist/tests/run_tests.lua').read_text(encoding='utf-8'))"
```

Run from the parent folder of `Opportunist`; the suite loads modules in TOC order. If `lupa` is not installed, point `PYTHONPATH` at a local copy.

In game, verify combat transitions with `/opp hide on`, preview with `/opp test`, both poison buttons and `/opp haul`. An upgrade does not require resetting saved settings.

## Files

```
Opportunist/
  Opportunist.toc
  Media/        — game icon and publication artwork
  Bindings.xml  — optional Haul shortcut
  Core.lua      — data, state, events, commands, spec presets
  UI.lua        — spell icons, energy bar, combo points, positions
  Options.lua   — settings window and spell picker
  Poisons.lua   — weapon tiles, picker, warnings, craft toggle
  MasterThief.lua — pickpocket reports and hourly income
  Stolen.lua    — pickpocket stats, nameplate badges, Haul window
  ChestSites.lua — reference sites and skill ranks
  Chests.lua    — lockpicking attempts and location storage
  Lockboxes.lua — Lockbox Manager
  BagLocks.lua  — secure right-click bag lockpicking
  ChestPins.lua — world map and minimap pins
  Probe.lua     — /opp probe
  tests/run_tests.lua
  LICENSE
```

## Credits

- API behavior on Forever was cross-checked against other addons; no third-party code was copied.

## License

MIT — see [LICENSE](../LICENSE).
