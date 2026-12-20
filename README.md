# Olive Town Festival Fix

This patch addresses the Summer 22 Fireworks Display freeze in **STORY OF SEASONS: Pioneers of Olive Town**, Switch US update **1.1.0** (`v589824`). It targets title ID `010082E012A84000` and main NSO build ID `BEBC5ACDDB4E124F84B4F846C5FF8A57` (trailing zero bytes omitted).

The patch was tested on a ROG Phone 6 Pro with a local Peanuts Native 0.2.2.1 build, Direct NSP, and all 18 DLC. A copied Summer 22 autosave loaded, the fireworks played to the end, and the character could move again afterward. The Atmosphère and Eden layouts follow their loaders' conventions and still need an end-to-end test on those platforms.

Download the ZIP for your platform from [Releases](../../releases/latest). Fully close the game before adding or removing the patch.

## Atmosphère on Switch

1. Extract `OliveTown-FestivalFix-Atmosphere.zip` to the root of the SD card. The file should land at `atmosphere/exefs_patches/OliveTown-FestivalFix/BEBC5ACDDB4E124F84B4F846C5FF8A57.ips`.
2. Launch update 1.1.0 in Atmosphère. The loader matches the filename to the main NSO build ID. The file uses IPS32 inside the `.ips` extension.
3. To remove the fix, delete or move the `OliveTown-FestivalFix` subfolder, then relaunch. [Atmosphère loader documentation](https://github.com/Atmosphere-NX/Atmosphere/blob/master/docs/components/modules/loader.md)

## Eden

1. Open Olive Town's mod data location from the game menu, or open `load/010082E012A84000/` inside Eden's user data folder.
2. Extract `OliveTown-FestivalFix-Eden.zip` there. You should have `OliveTown-FestivalFix/exefs/BEBC5ACDDB4E124F84B4F846C5FF8A57.ips` inside the title's mod folder.
3. Check that the mod is enabled in the game's properties if your Eden version shows a mod list. Relaunch the game. Disable the mod or move its folder out to undo it.

## Peanuts Native

For a build that already includes this fix, like the local 0.2.2.1 test build, launch the game normally. If Peanuts ships the fix in a future build kit or release, use that version's Prepare or rebuild so it can apply the fix.

If your Peanuts build supports this title and the fix is absent, open the game's **Mods** screen, add `OliveTown-FestivalFix-Peanuts.zip`, enable the mod, and choose **Build with mods**. Direct NSP/XCI mod support is available in 0.2.2.1. This test used a desktop-prepared Direct NSP pack and did not exercise the phone's mod-import screen. [Peanuts Native FAQ](https://peanuts-native.dev/faq)

## What changes

The patch updates `NpcScheduleMasterData.GetNotOpenFestivalScheduleId` in the matching main module. Character IDs 700 and higher take the existing zero-result path. Lower IDs still follow the original festival schedule logic. The repository includes the editable `.pchtxt` and its IPS32 equivalent.

Thanks to [Yentis](https://github.com/Yentis/SoSPioneers-BlackScreenFix) for documenting the schedule guard in the PC fix. This release implements the guard for the Switch build.
