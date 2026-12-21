# Magian Trials (Level 75 cap)

A mod for [XI: Forever Offline](https://xiforever.com/) that switches on the **Trial of the Magians** weapon system and keeps it
**strictly level 75 and below**.

## What it does
- Turns Magian trials on and brings back the **Magian Moogle**, **Delivery Crate** and **Splintery Chest** in Ru'Lude Gardens
  (the server ships with them off).
- Keeps only trials whose starting item and reward are level 75 or lower (132 of the 759 trials in the server's data).
- **Relic and mythic weapon trials are disabled** for now.
- The **Splintery Chest** offers only the level 75 weapons. Choosing one opens a window in the style of the game's examine window
  (item picture, the game's own stat lines, job list, Ex mark) with **Accept** and **Decline** buttons.
  Without the add-on, the server prints the stats in the chat log and asks "Accept ...?" in a prompt.

## Install
1. In the launcher, open the **MODS** page and choose **Add a mod...**, then pick `magian75-<version>.zip`
   from the [releases](../../releases). (If this mod has been published with updates, the launcher can also update it itself.)
2. Install it, make sure it is on, then restart the server and the game.
3. In the game, `/magianchest` shows whether the weapon window is connected. `/magianchest test` shows a sample window.

**Note:** the launcher warns that Hardcore and Randomized characters lose their shield while any mod is on.

## Settings (top of `server/modules/magian75/lua/magian_75_cap.lua`)
- `levelCap` - the highest level a trial's items may have (75).
- `disabled` - the relic and mythic weapons whose trials are off. Empty the list to bring them back.
- `chestWeapons` - what the chest offers: `{ item id, name, skill, damage, delay, level, jobs }`.
- `perPage` - weapons per page in the text menu.

## How it works
- A server module (`server/modules/magian75/`) filters the trials, sets `ENABLE_MAGIAN_TRIALS`, and replaces the chest's menu.
  A zone data file (`data/zones/rulude_gardens/npcs.yaml`) brings the NPCs back without turning on Wings of the Goddess or Abyssea.
- An Ashita add-on (`ashita/addons/magianchest/`) draws the weapon window. The server sends it one hidden chat line per weapon, and the
  add-on's buttons answer with `!magianchest accept` or `decline`. The add-on only says hello to the server in Ru'Lude Gardens.
- `install.py` places both parts and switches the add-on on in the game's start script. Removing the mod takes them out again.

## Compatibility
Forever `v0.4.*` and `v0.5.*` (see `supports` in `mod.json`).

## Building a release
```
python tools/make_release.py
```
makes `dist/magian75-<version>.zip`, `dist/mod.json` and `dist/SHA256SUMS.txt`. Pushing a tag that matches `mod.json`'s version
(for example `v0.8.2`) does this on GitHub and publishes the release.

## Credits and license
Made by Dream. Licensed under the **GNU GPL v3** (see `LICENSE`), the same as the server and launcher it extends.

- [XI: Forever Offline](https://xiforever.com/), [Phoenix](https://github.com/phoenixffxi/Phoenix) and
  [LandSandBoat](https://github.com/LandSandBoat/server): the server this mod runs on (GPL v3).
- The add-on makes item pictures the way the project's XITrove add-on does.

This is an unofficial, non-commercial fan project and is not affiliated with or endorsed by Square Enix.
FINAL FANTASY is a registered trademark of Square Enix Holdings Co., Ltd. FINAL FANTASY XI (c) SQUARE ENIX CO., LTD.
This repository contains no game files or artwork.
