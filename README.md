# Stratagem Sorter

Regroups and recolors the stratagem menu so related stratagems sit together and each group has its own color.

Part of the **Helldivers Hotfixer Modpack**, a set of HellForge mods for Helldivers 2 ([github.com/Telair-JC/helldivers-hotfixer](https://github.com/Telair-JC/helldivers-hotfixer)). Optional, but recommended in both experiences. Included in: Complete Experience and Vanilla+ Experience.

**Version 0.9.0 (beta).** Patch notes: [Complete](https://telair-jc.github.io/helldivers-hotfixer/complete.html), [Vanilla+](https://telair-jc.github.io/helldivers-hotfixer/vanilla-plus.html). Per-mod changes: [CHANGELOG.md](CHANGELOG.md).

## What it does

- Groups such as Orbital, Air, Sentries, Emplacements, Companions, Backpacks, Expendables, Melee, the vehicles and exosuits, and the Energy, Ballistic, Explosive and Chemical weapons.
- Stratagems added by other mods are filed into those groups automatically; anything that does not fit goes into a Modded Stratagems group.
- The same colors appear where you buy stratagems on the ship.

## Install

1. Put `stratagem-sorter-0.9.0.zip` in `<HellForge>\mods` (keep it as the zip).
2. Switch it on on the Mods page.
3. Play. Changes apply to the next session.

### Load order

No order is needed against the pack's other mods.

### Co-op

Flagged as a shared gameplay mod, so every player in a lobby must run the same copy (MOD SYNC can offer a joiner the host's copy).

## Log

`mod-local.stratagem-sorter.log` (under the CONSOLE page's log folder).

## Credits

- Written for the Helldivers Hotfixer Modpack by Telair. Stratagems from other mods (Giblett's mods, the Stratagem Compendium) are filed into the groups automatically.

## Repo layout

```
stratagem-sorter/ the mod folder: hellforge-mod.json, hellforge-data.json, icon.png, images/ (the added stratagem icons), sorter.dll (prebuilt)
CHANGELOG.md
LICENSE
```

License: MIT, see `LICENSE`.

## Releasing (maintainers)

Nothing in this mod holds the game's own bytes. Use **Prepare for sharing** (or `prepare-for-sharing.bat`) all the same, so every mod in the pack is zipped the same way, and upload `<HellForge>\exports\stratagem-sorter-0.9.0.zip` to the Release.
