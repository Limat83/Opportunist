<p align="center">
  <img src="Media/Logo.png" alt="Opportunist" width="620">
</p>

<p align="center">
  <strong>WoW Forever 1.60.1 &nbsp; · &nbsp; Rogue &nbsp; · &nbsp; 0.24.0 Beta</strong>
</p>

[Download Opportunist 0.24.0 ZIP](https://github.com/Limat83/Opportunist/releases/download/v0.24.0/Opportunist-0.24.0.zip) · [Player guide](docs/Guide.md) · [Release notes](https://github.com/Limat83/Opportunist/releases/tag/v0.24.0) · [Русский](README.ru.md)

**Opportunist** keeps your Rogue’s spells, energy and combo points in view. Switch builds without rearranging your HUD, see which pockets to pick and find chests that can still improve your Lockpicking.

**New in 0.24.0**

Smart enhancements checks both poison and stone on each weapon. Open Effect Timers to show durations on ability icons and a separate Death Mark badge that follows the original enemy. Reset your Pickpocket Haul session without losing daily totals or history. Pick Pocket now recognizes satyrs. Russian clients automatically use the translated interface.

<p align="center">
  <img src="docs/screenshots/stealth.png" alt="Rogue in stealth with two weapon poisons, six spells, full energy and five empty combo points" width="780">
</p>

## Get started

Use the addon ZIP from **Releases**. GitHub’s **Code → Download ZIP** only contains the documentation and artwork.

1. Download **Opportunist-0.24.0.zip** using the link above. Extract the archive to get the **Opportunist** folder.
2. Place that folder in `_forever_/Interface/AddOns/`. Check that the file is at `AddOns/Opportunist/Opportunist.toc`.
3. Start the game, enable Opportunist and type **`/opp`**. Try `/opp test` to preview the HUD. Run it again to return to live tracking.

**Beta coverage** · Combat and Subtlety have been played in game. The Assassination preset has had a basic in-game test. Feedback on talent combinations is welcome. Some screenshots show an earlier build.

## Choose when your finishers light up

In **Glow**, choose a threshold of 1–5 combo points for each finisher you want to highlight. Try Eviscerate at 3 points in Combat and 5 in Subtlety. Add the icons under **Abilities**. Each profile remembers your choices and panel positions.

**Shank max efficiency** accounts for Flash of Steel and highlights Shank when you can use the full energy refund. Subtlety also requires 3 or fewer combo points.

![Glow · Combat](docs/screenshots/glow.png)

## One layout for each build

Opportunist remembers a separate layout for each talent tree within each slot. Switching slots or changing trees restores your last edits. Use `/opp save` before experimenting and `/opp load` to restore that manual preset. Check both slots with `/opp profiles`.

<table>
<tr>
<td width="50%" align="center"><strong>Combat</strong><br><img src="docs/screenshots/combat.png" alt="Riposte lights up after a parry. The timer shows how long you have to react." width="450"><br>Riposte lights up after a parry. The timer shows how long you have to react.</td>
<td width="50%" align="center"><strong>Subtlety</strong><br><img src="docs/screenshots/subtlety.png" alt="Track your finishers alongside combo points, energy and cooldowns." width="450"><br>Track your finishers alongside combo points, energy and cooldowns.</td>
</tr>
</table>

### Put Riposte where you can see it

Type `/opp group off` and then `/opp move`. Drag each spell with the **right mouse button** and use `/opp lock` when done.

Prefer a clear screen between parries? Enable **Riposte only on proc** under **Combat**. The indicator appears during a confirmed proc and ignores clicks while locked. Cast with your keybind. Turn on **Preview** to reposition it.

<p align="center">
  <img src="docs/screenshots/split.png" alt="Riposte and a second spell beside the character, four spells below the energy bar" width="360">
</p>

## Weapon Enhancements

Right-click MH or OH to save a poison and a sharpening stone or weightstone for that hand. Left-click to apply one enhancement at a time, poison first if both are needed. **Smart enhancements** is on by default. It uses the warning thresholds **Minutes left** for both effects and **Charges left** for poison, even with alerts off. Defaults are 2 minutes and 10 charges. Set charges to 0 to ignore them. When both effects are current, left-click does nothing. Turn off smart enhancements to alternate poison and stone on every click. Hover to see the next item. When both effects are active on one weapon, the stone has a separate timer below the poison. Poisons also show charges. Here, Deadly Poison has **132 charges** but expires in **1:59**.

<table>
<tr>
<td width="50%" align="center"><img src="docs/screenshots/poisons.png" alt="Poison selection for the main hand" width="290"></td>
<td width="50%" align="center"><img src="docs/screenshots/warning.png" alt="Deadly Poison expires in 1 minute 59 seconds" width="414"></td>
</tr>
</table>

## Rogue Supplies

Set stock targets with **/opp supplies**. At a vendor, review the **Shopping list** total. **Buy all reagents** buys missing poison ingredients across all pages, subject to stock, funds and transaction limits. It skips finished poisons.

![Rogue Supplies · Stock](docs/screenshots/supplies.png)

## Pick Pocket and track your haul

A bag above a nameplate marks a potential target. It disappears temporarily after a successful pick. Right-click the minimap icon or type `/opp haul` to compare coins, items and their value across the session, today and all time.

Click **Stats** in Haul or type `/opp thief` to open **Master Thief**. Compare farming spots, review loot by creature type or NPC and browse stolen items. Use **Pick Pocket** settings for single-line **Compact Haul** and the target timer.

<p align="center">
  <img src="docs/screenshots/haul.png" alt="Two Dark Iron Slavers with pocket markers and the Pickpocket Haul window" width="760">
</p>

Compare income per hour and time spent in each area under **Master Thief → Places**.

![Master Thief · Places](docs/screenshots/thief.png)

## Pick locks in your bags

Out of combat, hover over a locked box and **right-click the key** to cast Pick Lock. Once the cast succeeds, right-click again to open the box. Works with the default bags and Bagnon. Bring Thieves’ Tools and check the skill requirement.

<p align="center">
  <img src="docs/screenshots/junkbox.png" alt="Sturdy Junkbox in Bagnon with the Right-click to pick lock prompt" width="432">
</p>

### Lockbox Manager

Click the box counter or type **/opp boxes**. Outside combat, **Pick next** prioritizes potential skill gains. Click **Open next** separately to open an unlocked box. The counter disappears when your bags have no recognized boxes.

![Lockbox Manager](docs/screenshots/lockboxes.png)

## Find chests for your next skill point

Map and minimap pins combine reference sites with your own discoveries. Opportunist can record a chest even when your skill is too low to open it. Hover over a pin to compare your skill with the requirement and estimated training range.

- `/opp chest train` shows potential skill-ups. At **229**, the Battered Footlocker below still offers a low chance.
- `/opp chest all` shows every known location. A pin marks a possible spawn. Actual locations and skill ranges may vary.
- `/opp chest` records your position manually.

<table>
<tr>
<td width="50%" align="center"><img src="docs/screenshots/gorge.png" alt="Lockpicking locations in Searing Gorge" width="450"></td>
<td width="50%" align="center"><img src="docs/screenshots/footlocker.png" alt="Battered Footlocker tooltip at skill 229 in the Badlands" width="450"></td>
</tr>
</table>

<details>
<summary><strong>See the settings and saved preset</strong></summary>

Open `/opp` to change spell order, icon size and energy bar dimensions. The second talent slot here contains a saved Subtlety preset.

<p align="center">
  <img src="docs/screenshots/settings.png" alt="Subtlety preset saved in slot 2 in version 0.15.4" width="500">
</p>

</details>

## Beta feedback

[Report an issue](https://github.com/Limat83/Opportunist/issues) with your client language, addon version, talent tree and steps to reproduce it. Include the relevant lines from `/opp probe` or, for a lockbox, hover over it and run `/opp box`. Remove personal details before posting.

The [player guide](docs/Guide.md) covers commands, presets, estimated timers and troubleshooting.

---

[MIT](LICENSE) · Limat83 · Independent community addon for WoW Forever.
