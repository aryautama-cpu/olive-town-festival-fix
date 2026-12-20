# Olive Town Festival Fix

My game kept getting stuck on the loading screen on Summer 22 in **STORY OF SEASONS: Pioneers of Olive Town**. Removing the three island expansions let me play again. With this patch, I could keep all 18 DLC installed, load a Summer 22 autosave, and watch the Fireworks Display.

The patch is for **Switch US 1.1.0** (`v589824`), title ID `010082E012A84000`. Check that your main NSO build ID matches `BEBC5ACDDB4E124F84B4F846C5FF8A57` (trailing zero bytes omitted).

I tested it with Direct NSP on a ROG Phone 6 Pro using my own build of Peanuts Native. I haven't tried it on a Switch running Atmosphère or in Eden yet.

Close the game before installing or removing the patch. Pick the ZIP for your setup from [Releases](https://github.com/aryautama-cpu/olive-town-festival-fix/releases/latest).

## Atmosphère on Switch

1. Extract `OliveTown-FestivalFix-Atmosphere.zip` to the root of the SD card. The file should land at `atmosphere/exefs_patches/OliveTown-FestivalFix/BEBC5ACDDB4E124F84B4F846C5FF8A57.ips`.
2. Start the game in Atmosphère. Leave the `.ips` filename as it is. The loader uses it to identify the game build and supports the IPS32 format.
3. To uninstall, move `OliveTown-FestivalFix` out of `exefs_patches` and restart the game. [Atmosphère loader documentation](https://github.com/Atmosphere-NX/Atmosphere/blob/master/docs/components/modules/loader.md)

## Eden

1. Open Olive Town's mod data location from the game menu, or open `load/010082E012A84000/` inside Eden's user data folder.
2. Extract `OliveTown-FestivalFix-Eden.zip` there. You should have `OliveTown-FestivalFix/exefs/BEBC5ACDDB4E124F84B4F846C5FF8A57.ips` inside the title's mod folder.
3. If Eden lists mods in the game's properties, enable **OliveTown-FestivalFix**. Restart the game. To uninstall, move the mod folder out of the game's mod directory.

## Peanuts Native

I added Olive Town to my copy of Peanuts Native 0.2.2.1 and applied the patch on PC while preparing the game. The official 0.2.2.1 release doesn't include the Olive Town profile. You can follow [the pull request](https://github.com/igawa6/peanuts-native/pull/3597) for updates.

If Olive Town already runs on your phone and your pack needs the fix, open **Mods**, add `OliveTown-FestivalFix-Peanuts.zip`, enable it, and choose **Build with mods**. I haven't tested the ZIP import on Android yet. [Peanuts Native FAQ](https://peanuts-native.dev/faq)

If your pack already includes the fix, skip the ZIP. If a future build kit includes it, prepare the game again with that kit.

## What changes

The patch makes `NpcScheduleMasterData.GetNotOpenFestivalScheduleId` return `0` for character IDs 700 and above. The game looks up schedules as usual for everyone below 700. The `.pchtxt` and IPS32 files make the same three changes.

Thanks to [Yentis](https://github.com/Yentis/SoSPioneers-BlackScreenFix) for tracking this down on PC.
