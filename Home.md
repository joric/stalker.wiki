Welcome to the stalker wiki! Also see my [Supraworld](https://github.com/joric/supraworld/wiki/) and [Subnautica 2](https://github.com/joric/subnautica/wiki/) wikis. Also see my [bin2cfg](https://github.com/joric/stalker/blob/main/scripts/bin2cfg.py) converter.

* Live map: https://joric.github.io/stalker/
* Source code: https://github.com/joric/stalker/
* Issue tracker: https://github.com/joric/stalker/issues
* Titleset repository: https://joric.github.io/stalker2_tileset
* Reddit post: https://www.reddit.com/r/stalker/comments/1hd6me2/stalker_2_map_in_full_64k_resolution/

<details>
<summary>The map is updated to game version 2.0.6 (click to expand)</summary><br>

* 2026-09-19 Updated to 2.0.6 (18 Sep 2026), 76650 markers. Updated some localization texts.
* 2026-09-11 Updated to 2.0.5 (10 Sep 2026), 76650 markers. Fixed binary format for bin2cfg.
* 2026-08-29 Updated to 2.0.4 (28 Aug 2026), 76575 markers. Added BP_Interactable items and DLC cells.
* 2026-08-26 Updated to 2.0.3 (26 Aug 2026), 74247 markers. All data converted with bin2cfg.
* 2026-08-24 Updated to 2.0.2 (23 Aug 2026), 74480 markers. Uses ZoneKit and DLC data.
* 2026-08-22 Updated to 2.0 (20 Aug 2026). Added DLC map. No DLC markers just yet.
* 2026-01-15 Updated to 1.8.1 (18 Dec 2025), 62046 markers.
* 2025-11-19 Updated to 1.7 (17 Nov 2025), 61395 markers.
* 2025-09-26 Updated to 1.6 (23 Sep 2025), 61297 markers.
* 2025-07-04 Updated to 1.5 (25 Jun 2025), 61497 markers.
* 2025-06-20 Updated to 1.4.2 (29 May 2025).
* 2025-03-03 Version 1.2.1 (14 Feb 2025), first commit.

Track Steam updates here: https://steamdb.info/app/1643320/patchnotes/

</details>

## Usage

Search anything in selected language, backlink to location and copy cheat commands to clipboard with a single click.

* Use search box to find stuff (uses currently selected language).
* Use chain icon to copy map address to clipboard to share backlinks.
* Use crosshair icon in the item popup to copy item location for the teleport console command.
* Click on items or quest tags to copy console command to get the item or run related quest.
* You can also backlink with a search term, e.g. http://joric.github.io/stalker/#kora-1911

<details>
<summary>Install Simple BP ModLoader to enable cheats (click to expand)</summary><br>

Use [Simple BP ModLoader](https://www.nexusmods.com/stalker2heartofchornobyl/mods/304) to enable console (Nov 2024 [UETools](https://www.nexusmods.com/stalker2heartofchornobyl/mods/64) crashes since 1.5 update). 

* Use `XTeleportTo <x> <y> <z>` to jump to location, e.g. `XTeleportTo 446880 654920 -2150` (Rookie Village).
* Use `XSetFactionGodMode Player true` or `UETools_God` for god mode (`XSetGodMode true` does not work).
* Use `XSetNoClipGSC true 1000` for noclip, e.g. `UETools_BindToggle C "XSetNoClipGSC true 1000" "XSetNoClipGSC false"`.
* Use `XStartQuestNodeBySID` to open doors, e.g. `XStartQuestNodeBySID E07_MQ01_SendSignal_HubDoor_Open`.
* Use `XStartQuest` to start quests (`XStartQuest E08_MQ03`), finish with `XDKFinishQuest` (`XDKFinishQuest E08_MQ01 true`).
* Use `XCreateItemInInventoryByID A939S 0 500 1` to spawn ammo (gives 500 9.39mm bullets).
* Use `XAddMoneyToPlayer 1000000` to get money.
* Use `slomo X` to speed up time (best!).

Items for getting cracked 2.0 edition (use `XCreateItemInInventoryByID ID 0 Quantity Durability` to add to inventory):

```
HeavyAnomaly_SIRCA_Armor # SSP-100M Discovery SIRCAA Armor
A939S GunRhino_HG GunGvintar_ST GunLavina_ST GunLavina_MagIncreased # 9.39 ammo, revolver, vintar, lavina, 30x mag
A012D DLC01_GunZulu_SG GunD12_SG RU_ColimScope_1, GunD12_MagLarge # buckshot, maxed D12, D12, collimator, 20x drum
AGA GunGauss_SP GunGauss_Scar_SP GunGauss_MagIncreased # gauss ammo, gauss guns, gauss mags
```

More console commands and item names:

* https://steamcommunity.com/sharedfiles/filedetails/?id=3370986723 (bunch of ids)
* https://steamcommunity.com/sharedfiles/filedetails/?id=3375681819 (named guns)

</details>

## Development

* Download latest [CUE4Parse.CLI](https://github.com/joric/CUE4Parse.CLI/wiki) from the releases section, add exe to system path.
* Put mapping file ([Stalker2.usmap](https://www.nexusmods.com/stalker2heartofchornobyl/mods/116)) to the game root directory (you can dump your own mapping with [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS/releases)).
* Run `export_assets.cmd` to export base assets (re-run it if `build_markers.py` generates new `missing_files.txt`).
* Run `build_markers.py` to build markers (delete `cache.json` first, if exists), run `build_sprites.py` to build sprites.
* Run `copy_lang.cmd` to export languages, `build_icons.py` to copy icons (may need `export_assets.cmd` re-run).
* Or, simply run `full_rebuild.cmd` to clean-up and rebuild everything (also converts bin files to cfg).

## CFG Files

My parser reads Stalker 2 text files. The 1.6 update (2025-09-24) introduced cfg files encoded into cfg.bin. You have options:

* https://www.nexusmods.com/stalker2heartofchornobyl/mods/1653 (also features separate download for DLC configs)
* https://github.com/joric/stalker/blob/main/scripts/bin2cfg.py (my bin to cfg converter, experimental)
* https://github.com/sdwvit/s2cfgtojson Stalker 2 config files parser by @sdwvit and @thexii

You can also get the base game configs (not DLC) from ZoneKit. You don't have to download all 700 Gb. If you add the ZoneKit to your Epic Games library, you can click the 3-dots > Options to install only The Lesser Zone Kit, which is only around 1.85 GB.

Since 2.0.3 I updated the bin2cfg script (fixed float literals and crash on float infinity in `QuestNodePrototypes.cfg.bin`). Now all data is 100% converted. Note they pack all folders in single files now. It was 151k files in the main game now it's only 117.

<details>
<summary>You can also use the original npm module, s2cfgtojson to convert bin to cfg, it may get more updates (click to expand)</summary><br>

```convert.mjs
// run "npm install s2cfgtojson" first
import { Struct } from 's2cfgtojson';
import * as fs from 'fs';
const config = new Struct();
const name = String.raw`C:\Temp\Exports\Stalker2\Content\GameLite\GameData\AbilityPrototypes.cfg.bin`
const parsed = Struct.fromBinary(fs.readFileSync(name));
fs.writeFileSync('out.json', JSON.stringify(parsed, null, 2)); // to JSON
fs.writeFileSync('out.cfg', parsed.toString(parsed)); // to CFG
```

</details>

## Tileset

The PDA map is in `Stalker2/Content/GameLite/FPS_Game/UIRemaster/UITextures/PDA/WorldMap/T_WorldMap_UDIM.uasset`, it is a 65536х65536 virtual texture. UDIM stands for [U-Dimension](https://dev.epicgames.com/documentation/en-us/unreal-engine/streaming-virtual-texturing-in-unreal-engine) (it is a texture naming convention that enables multiple texture images to map to separate UV regions). It is not an asset FModel can process (see [#127](https://github.com/FabianFG/CUE4Parse/pull/127)), you need to extract raw bitmap data and convert it to typical container/format. You can use ZenTools to extract `T_WorldMap_UDIM.ubulk` from `pakchunk16-Windows.utoc`. The virtual texture is simply a bunch of tiles (in a lossy 6:1 DXT1 compression format) stiched together (the raw data size of the compressed 3GB would be over 18 GB). I've made scripts that can export virtual textures from .ubulk in a custom number of chunks.

* Tileset scripts: https://github.com/joric/stalker2_tileset/tree/main/scripts
* Tileset wiki: https://github.com/joric/stalker2_tileset/wiki

You don't need to re-export it (it's rarely updated), just know it's in a separate repository that's used as a file server.

### Tileset Extras

There are user maps (e.g. Stalker 1 overimposing Stalker 2), see: https://github.com/joric/stalker2_tileset/wiki#extras

**Upd.** 2026-10-02 there's an interesting Cost of Hope map by @YALOKGAR1 that removes fog. Looks like an overhead grab from an injected tool (author says he doesn't use ZoneKit, he also doesn't use UE4SS in favor of ReShade plugins).

* https://www.nexusmods.com/stalker2heartofchornobyl/mods/2906 Zone Open Map (no fog)
* https://www.nexusmods.com/stalker2heartofchornobyl/mods/2904 Zone Underground Map (dlc/no dlc)

The maps are called T_DLCWorldMap_UDIM, T_ZU_UndergroundMapDLC_UDIM and T_ZU_UndergroundMap_UDIM, you can extract them with FModel to png files after adding mods to the game. All maps are 16k. Added them to a separate repository:

* https://joric.github.io/stalker2_extras/ 

There's also vector-based topographic map by @commandoby in steam workshop (already added to extras):

* https://steamcommunity.com/sharedfiles/filedetails/?id=3564815639

## Heightmaps

Big thanks to @orisha77 who did all the job, both raster heightmap and vector outlines, see [#10](https://github.com/joric/maps/issues/10) for details. Also see [Subnautica#heightmaps](https://github.com/joric/subnautica/wiki#heightmaps). Enable relief and heightmaps in the layers menu to check it out.

* https://orisha77.github.io/stalker2-topo/ Online demo
* https://github.com/orisha77/stalker2-topo/ Source code and readme

It features sets with lines every 10, 5, and 2 meters, I used the latter, 2 meters spacing with 10 meters index. On a topo map, contour lines are drawn at a regular interval (say every 2 m). Every Nth line (5th line in this case) is drawn thicker/bolder, it's called Index Contour, a standard cartography term. The thin lines in between are just regular contours.

## Localization

You will need [S2HOC Multi Localization Utility](https://www.nexusmods.com/stalker2heartofchornobyl/mods/540) to convert ubulk file to JSON and vice-versa. The localization asset is `Stalker2/Content/_Stalker_2/Localization/LocalizationDB.uasset`, S2HOC can extract it for you and dump JSONs automatically, you just give it path to the game. I've made a script that exports localization to JSON files:

* Localization script: https://github.com/joric/stalker/blob/main/scripts/copy_lang.cmd

Since 2.0 update there is no LocalizationDB so I just convert locres files to json, no need in S2HOC.

## Regions

See `Stalker2/Content/LevelBitmaps/T_Regions_Map.uasset`, it's a texture that marks regions. Every region is different color. It's not very fixed function pipeline friendly because it needs pixel access. The exported 2048x2048 png file is just 20 kb though.

The regions texture was autotraced to SVG with [autotracer.org](https://www.autotracer.org/) (https://joric.github.io/stalker/scripts/T_Regions_Map.svg), scaled into 8192x8192, edited to match `T_GLOBAL_MAP_BASE.uasset` and exported to geojson with [svg2geojson](https://github.com/Phrogz/svg2geojson). It's virtually impossible to edit SVG's in map's native 65536x65536 resolution, so you'd have to scale it up on the client to match the markers.

* Regions script: https://github.com/joric/stalker/blob/main/scripts/convert_svg.cmd

**Possible Improvements**

There is a better way to do regions, you could feed that texture to `rasterio.features.shapes` to make a GeoJSON and then optimize it in [mapshaper.org](https://mapshaper.org/). In TopoJSON polygons use a list of arc segments and there is no duplicated geometry. You can remove line intersections by running `-clean` in the mapshaper console. You can export both TopoJSON and GeoJSON (the latter is easier to render). Example script: [make_regions.py](https://gist.github.com/joric/f375c9642268cffca4e7b7160d309dec). To avoid hand re-labeling you can just hit test known markers.

Subnautica 2 is scripted now: `mapshaper regions.json -simplify 10%% -clean -explode -o prettify ../data/regions.json`.

Also speaking of tiles, you have much better option than `gentiles.py`. Vips supports non-pot alpha maps and it's faster.

`vips dzsave %src% %dest% --layout google --tile-size 512 --background "0 0 0 0" --suffix .webp[Q=70] --vips-progress`

## Markers

Stalker 2 uses UE5 blueprints with a proprietary plugin that stores all the metainfo in .cfg files. Most of the marker data is in the .cfg files that are in the `Stalker2/Content/GameLite/GameData/SpawnActorPrototypes` folder.

For the markers you'd have to scan all .cfg files in GameData and extract spawn coordinates and other properties. I personally just use FModel to export all .cfg files as raw data, then read them from the disk.

I got about 60k markers from .cfg files. It does not include desctuctible objects (ESpawnType::DestructibleObject, e.g. pots), because that would be 120k+ markers. Still lacks reference info such as quests and container spawns.

To identify the markers, draw them all in the square CRS (about 812900 units wide) and compare them to what's happening in the game.

The 812900 is the largest landscape allowed in UE5 (8129x8129, NOT 8192) with 100x scaling, see [UE5 Techincal Guide](https://dev.epicgames.com/documentation/en-us/unreal-engine/landscape-technical-guide-in-unreal-engine).

* Markers script: https://github.com/joric/stalker/blob/main/scripts/build_markers.py

## OOB Markers

Some markers appear out of bounds. Markers at the top left corner are usually out of place because they are not filtered by level name and they have their own coordinate system. They should be filtered by WorldMap_WP (except some service markers). Markers at the top right are totally legit, there is a test site on the main map.

If you look at `Stalker2/Content/GameLite/GameData/SpawnActorPrototypes` there's plenty of maps: `map_P_TeleportHouse_01`, `Skif_Home Underground_Base`, `StuffTestMap`, etc. Partially they are cutscene footage, partially test maps, some of them may be "interior cells" (as in Bethesda games).

## Items

There are a lot of markers in MarkerPrototypes, SpawnActorPrototypes and other cfg files but quite a few items are still in the standard Unreal Engine maps as blueprints, so there are two sources of items, CFG files and UMAP files.

CFG files do not have all items, about half of the game uses conventional UE map making, looks like it was made in a rush.


### CFG Items

They are exported from CFG files (created by a proprietary GSC plugin). It'a pretty straightforward, you just scan all of them and collect coordinates. You can extract them in bulk as raw data (uasset), there is about 300 megs of CFG files.

* `Exports/Stalker2/Content/GameLite/GameData`
* `Exports/Stalker2/Content/GameLite/DLCGameData`

For SSP-100M (deluxe edition) look for `HeavyAnomaly_SIRCA_Armor` looks like it's completely scripted and also needs "seek and you shall find quest" (journalist stashes).

#### NPCs

Usually spawned as ESpawnType::Obj. Generally, there is a ton of `BP_NPC_*` classes in `WorldMap_WP.json` but their references to .cfg files are yet to find. Sidorovich seem to linked via `// BP_NPC_Sidorovich` comment in `50D530D64ECEC8C5C8499C95EA5BA59B.cfg`, there's a single reference to a blueprint in WorldMap.uasset.

It also has `SpawnedPrototypeSID = Sidorovich` field. It's overlapped with a lot of other markers. The location is precise though, the underground bunker path really goes there and makes an U-turn. If you teleport to his marker's location (`XTeleportTo 443589.238372 654426.936737 -3010.04712`) you'll land precisely on his head.

#### Stashes

Stashes use generators to generate random items. Some things are completely scripted, e.g. the stash on top of the water tower (with SID `7E0BEBD44F766B65C019A1AF34907893`) does not have a generator, it's is filled in `QuestNodePrototypes\SQ01.cfg`.

#### Generators

Example:

```js
{
  "sid": "C1EEB89C4D27EE16CAC1A2BC85378947",
  "references": [
    "Cordon_GD_GiveCache_BP_StashCheap"
  ],
  "type": "ESpawnType::ItemContainer",
  "name": "Bag",
  "clue": "GDN_22_StashOnMilitaryKPP",
  "spawns": [
    "StashMedicine_Smart",
    "Stash_Ammo_Smart_CommonRare",
    "Veteran:Cordon_MilitaryCheckpoint_StashGenerator1_C1EEB89C4D27EE16CAC1A2BC85378947"
  ]
}
```
Rank in `ItemGeneratorSettings` supposed to check for the player rank (which is NOT shown in the game). Game difficulty is given separately in the generator 'Diff' field, it does not affect the player rank. You can switch player rank with `XSwitchPlayerRank [Newbie|Experienced|Veteran|Master]` and separately set game difficulty in menu at any time.

#### Upgrades

Upgrades refer to item prototypes that have their own `LocalizationSID`, e.g. `Stash_Blueprint_M860_Upgrade_1` generator refers to `ItemGeneratorPrototypes.cfg` and `Blueprint_M860_Upgrade_1` that refers to the `BlueprintPrototypes.cfg` record, and finally in the string table there are two records related to `GunM860_Upgrade_Attachment_Mag`.

#### Hubs

Hub is basically a building that closes the doors on attack. There are may be multiple hubs per location (e.g. Zalissya has a main building and a side building). Game map seem to deduplicate those hubs (same location hubs have the same `MarkerSID` but different `SID`), use average coordinates and `CloseDoorRadius` for the hub radius (orange color). They are actually "bases" on the game map but the corresponding markers have the `ESpawnType::Hub` type.

#### Triggers

There's a trigger volume `48716F37408178733ECBE58FB6F4613B` in the basement that has references from other files, e.g. `Content/GameLite/GameData/SpawnActorPrototypes/WorldMap_WP/46E399AC4C52E90CC5AA0CA869E16653.cfg` (ESpawnType::Shelter) it's referred as one of 5 "volumes" that are probably a list of shelters, scattered around the village. The "RestrictorVolume" doesn't appear in .cfg files. The trigger next to the player's bed in Zalissya (CD0767DC4762AD400AE9C695678C180C) appears to be a door trigger. It is cross-referenced in a quest `Content\GameLite\GameData\QuestNodePrototypes\Zalesie_Hub.cfg`:

A notable thing in the game is "point of not return". It is trigger `D02A946045E08A6276CC6FAC8F89CE3F` that references `GDTQ02_BP_OnTriggerEnterEvent_Path_*` that is a part of `GDTQ02_BP_ShowTutorialWidget_PointOfNoReturn` node. It shows a message with language id `sid_tutorial_tutorial_pointofnoreturn_head`.

#### Weapons

Use file search (Packages - Search) to find files by name. Most object properties are in the GameLite/GameData directory.

* Item descriptions use `*Prototypes.cfg`, akin to YAML but nested, parse it line by line ([scripts](https://github.com/joric/stalker/tree/main/scripts)).
* Base weapon descriptions are in `Content/GameLite/GameData/ItemPrototypes/WeaponPrototypes.cfg`.
* Weapon shooting patterns use ordinary JSON files, search for ShootingPatterns. Shotgun uses 8 bullet patterns (apparently randomly selected, see [shotgun_pattern.html](https://gist.github.com/joric/c07e9c27dd7ab8067fdd908498eea8b9)).
* There is csv about weapon properties `Exports\Stalker2\Content\GameLite\GameData\xls\WeaponPrototypes.csv`
* Also a csv about faction relations: `Exports\Stalker2\Content\GameLite\GameData\Relations.csv`
* Caliber upgrade, see ChangeCaliber045Effect in UpgradePrototypes.cfg
* Weapon models are mostly in nanite format, there are no hires LODs.

### Blueprint Items

They are exported from Umap files (standard UE5 maps). Extracting items from umap files is a little bit more complicated you export umap binaries as json files (e.g. in FModel). There is about 70 GB of data in json.

* `Stalker2/Content/_Stalker_2/maps/_Stalker2_WorldMap`
* `Stalker2/Content/_Stalker_2/maps/_Stalker2_WorldMap/WorldMap_WP/_Generated_`

You can export individual cells (`_Generated_` folder), but you need them all for the complete map anyway.
You can find cell name by Blueprint UAID in `Stalker2/Content/_Stalker_2/maps/_Stalker2_WorldMap/WorldMap_WP.json`.

Umap files contain important items such as `BP_DoorView`, `BP_CodeLock`, and `BP_Cardlock`. You need those to complete the map.
I use Blueprint Guid as sid for Blueprint items (without dashes) if Guid exists, otherwise it falls back to Blueprint UAID.

Blueprint UAID looks like `BP_PlayerStash_C_UAID_00D861D9738D0AC601_1932023010`, it's unique for every blueprint instance.

#### Cells

Cells only matter for Blueprint items, extracted from UMAP assets. Blueprint items are mapped to cells in `WorldMap_WP.json`.

**Upd.** DLC01 introduced new cells, located here: `Stalker2/Plugins/GameFeatures/S2_DLC1/Content/CB/_Stalker_2/maps/_Stalker2_WorldMap/`. Found them accidentally by linetracing `BP_CodeLock_C_UAID_C0EAC3615776AE8202_1917099958`. I could not find common registry so I just scan and export the entire directory using `MainGrid_*.umap` mask. Probably need to use some kind of registry asset for that, like `AssetRegistry.bin` or something, as there is no `WorldMap_WP.umap` there. If there's no registry then it's still probably possible to speed it up, CUE4Parse code should be able to read cell exports, so it would be able to map desired blueprints names to cells without full read.

The MainGrid cell may be calculated from latlng of the marker. The global L0 grid is 256x256 cells ranged from -128 to 128.

```js
  let latlng = e.target.getLatLng();
  let w = getMapSize(mapId); // 8129000
  let x = Math.floor((latlng.lng / w - 0.5) * 128);
  let y = Math.floor((latlng.lat / w - 0.5) * 128);
  console.log(`marker cell: MainGrid_L0_X${x}Y${y}_DL0`)
```

Levels in grid cells can vary from L0 to L6 (there are just 4 L6 cells), but most items are in L0.

Some personal items are in those strange DLxxx cells, e.g. the Wild Island bed `BP_Bed_OnBed_C_UAID_00D861FD685406C601_2144311330` is in `MainGrid_L0_X12Y17_DL6ABA6B9`. The nearby locker `BP_PlayerStash_C_UAID_00D861FD685406C601_2081831329` is in the ordinary DL0 cell though: `MainGrid_L0_X12Y17_DL0`.

Looks L0 is static but DL changes e.g. `MainGrid_L0_X12Y17_DL6ABA6B9`. That must be an update or a revision of the cell.

Different item types are located in different cell types. There is no system; most items are in the MainGrid, Props and Terrain.

Cell types seem interchangeable, e.g. BP_DoorView may be both in Props and in Terrain, but MOSTLY in Terrain, padlocks, levers and buttons are usually in MainGrid. Apparently there are no strict rules for item placement.

Some scanners are not in MainGrid cells but in NavigationDataChunks that also apparently have different grid size and geometry. Looks like grid offsets for MainGrid and Navigation cells are off by one, probably grid dimensions are wrong (it's rather 147 than 128 for the navigation chunks). The nearby scanner in cell MainGrid_L0_X-8Y8 is calculated correctly with cell size 128 though. Either the cell size is different or the grids may be shifted relative to each other.

#### Personal Items

CA_lie_bed contextual action determines a usable bed, but not player's. There are no player's beds or chests coordinates in cfg files.
All those items are blueprint classes in .umap files, namely `BP_Bed_OnBed_C` and `BP_PlayerStash_C`.
There are no references from .cfg files besides "PlayerStash" in `ItemContainerPrototypes.cfg` and multiple "AddToPlayerStash" flags.

To find items you look for the partition section in the global map (WorldMap_WP.umap).

Then you look for the skeletal or static mesh component in the `MainGrid_L0_X12Y17_DL0` partition in the `_Generated_` folder.

See example player bed (`BP_Bed_OnBed_C_UAID_00D861D9738D0AC601_1977297011`) and player stash (`BP_PlayerStash_C_UAID_00D861D9738D0AC601_1932023010`) in Rookie Village, Cordon region.

#### Scanners

Scanners are about the same as personal items, there are no scanner locations in .cfg files, only in .umap. Scanner classes found in maps are: `{'BP_TopazScanner_Overworld_C': 10, 'BP_TopazScanner_Prologue_C': 3, 'BP_TopazScanner_Broken_C': 2}`.

#### Teleports

There are blueprint classes `BP_Teleport_Portal_Bubble_C` (in .umap) that work as teleports.
The teleport blueprint has EndPoint property, that is the target (uses relative coordinates).

There are also `BP_TeleportPlaceholder_C` classes, but they don't seem to have any representation in the world tiles. There are references to teleport placeholders, e.g. `B29F394A4F431CD6BD7FB7A1D6CBC683` refers to `BP_TeleportPointPlaceholder_C_UAID_2CF05D9D9CF6A6E501_1235471597`, but the exact 
mechanics is yet unclear.

The teleport target `BP_Teleport_Portal_Bubble_C_UAID_30D042F7BCC8A5F901_1538757755` (near the elevator, `927C1F97416A55D00195298B60BBE3B1`) seems off,
it should be on the roof above the pillow anomaly (`1E5622954B9C4C06EBAE87882B1EAA92`). Currently there are no placeholders or other markers nearby. Maybe the target translation is relative to something else. Rotation does not fix it.

#### Doors

Similar to personal items, all doors are in umap files, namely `BP_DoorView_C` and `BP_Stalker2Door_C` classes (the latter is rare).
They have `bIsLocked` flag. `XUnlockDoor DoorUID` or `XOpenDoor DoorUID` don't seem to work on stalker 2 doors.

Stalker 2 doors are controlled through signal components, mostly UnlockDoorReceiver and ReceiverOn (for bunker doors). Each of those signal components have its own guid. GFG files use Guid without dashes, e.g. `106B18EA-46E5BA51-380B878E6-ABB99DC` is mentioned in cfg files as `"SignalReceiverGuid": "106B18EA46E5BA51380B878E6ABB99DC"`. Some signals are connected internaly in UMAP files through buttons, levers and destructible padlocks.

There's still an issue with the component that is responsible for the doors that open with grenades. I checked every signal receiver for `BP_DoorView_C_UAID_E89C255E1016C20202_2004590303` cell `Terrain_L0_X-3Y-6_DL0` (the infamous chimera door in pripyat). I could not find the "explosive" component. It may be ForceOpenDoorReceiver or it may be another blueprint that actually sends the signal akin to levers/keypads.

Another door is at Cordon `BP_DoorView_C_UAID_00D861D9738DAEE201_1638133507`, cell `Terrain_L0_X0Y5_DL0`. It may be opened with gas tank (it has no blueprint, there should be InstancedStaticMesh entity with mesh SM_gen_gas_cylinder somewhere in prop cells) but there is apparenly no direct connection between gas tanks and doors because you can just roll it away. It looks like they open with any explosion but it's limited to a certain door side (HittableComponent perhaps?)

#### Keypads

There are two classes BP_Cardlock and BP_CodeLock that are kind of interchangable, I guess the latter was added later as it sometimes uses Cardlock UAID naming. They send unlock signals to doors using the door unlock guid.

To find the keycode you just search for "CodeComponent" and there's a field `"CorrectCode": "1268"` or whatever. E.g. see `MainGrid_L0_X2Y39_DL0.json`.

A good keypad door to investigate is `BP_DoorView_C_UAID_00D861D9738DACC701_1632770753` in `Terrain_L0_X0Y4_DL0`. The key code is `1268`. Teleport to door with `XTeleportTo 422465.97 656694.56 874.8045`.

Keypad door to armory opens with code 8506. You get the code from `sid_notes_E11_MQ04_Protocol78_Instruction_body`.
It appears to be `BP_DoorView_C_UAID_18C04D7E659CAACD01_1306808572` in `Props_L0_X-16Y17_DL0`. The unlock receiver there is `6BEF6BCA447D12A3111C5FBD18434A24` it appears in `Props_L0_X-16Y17_DL0.json`.

Note sometimes there are two signal senders that use the same guid, do don't deduplicate there.

#### Keys

Quests (in CFG files) usually use UnlockDoorReceiver guid as a reference to a door (via "SignalReceiverGuid" property).

There is a quest section that opens the door with `North Checkpoint Key`. If you check string table it refers to `E02_MQ03_RihterNorthKey` that's used in quest E02_MQ03. The unlock guid is directly linked to `BP_DoorView_C_UAID_D8BBC11C280D10D201_1504827848` in `Props_L0_X-2Y16_DL0` via `"SignalReceiverGuid": "C151CEF94F982C95F2292FA661D3CC18"`.

You can trace this section back to parent quest to figure out how the keys work. Looks like the door opens the moment you pick up the key.

E.g. the `SQ03_SendSignal_OpenHouse` subquest that opens a 2-state object (removes floor debris and opens the cave entrance) is opened by a series of events related to a "Subbota" character, i.e. `SQ03_Technical_SubbotaTalked`, `SQ03_AddNote_Subbota` when you get `MaksSubbotaPDANote`. You can trigger it using `XStartQuestNodeBySID SQ03_AddNote_Subbota` or you can spawn the character using `XStartQuestNodeBySID SQ03_P_SpawnObjectNPCMonster_MaksSubbota` but he doesn't have the note on him, you get it during Subbota-related quests.

#### Interactive Objects

There are more interactive objects, such as BP_Lever, BP_Padlock, BP_Button, BP_Latch, BP_Valve. They use mechanics similar to keypads.

## Easter Eggs

### Photos

Developer photos are located in umap as BP_Photos blueprints. You can export textures in FModel, they are in `Stalker2/Content/_Stalker_2/props/posters/Textures`. Photos seem unmarked and untitled, just the material and the image index in the texture atlas (`#Image[4]` field). There are two 4096x4096 textures that use 14x7 grid, calculating image position in the atlas is trivial. See https://joric.github.io/stalker#F43BD864B6C0502702_1495178811 for the Grigorovich photo. Wiki links use global naming, "Old Photo N" where N is 1-256 (image_index + atlas_number * 14 * 7 + 1). Some photos are rotated but there is no data indicating rotation in 2d space, I used this script to check images marked by hand: [rot_checker.py](https://gist.github.com/joric/43ae125078acafdefd7f0c8a33f18f09).

<details>
<summary>Developer photos on the map (click to expand)</summary>

<img width="887" height="691" alt="image" src="https://github.com/user-attachments/assets/5a9916d8-38d9-4b1b-9fd1-b828214077f2" />


</details>

## Quests

Quest names start from episode name then M for main quests, S for side quests. There are orphaned quests, such as `EQ14`.

Examples:

* `E01_MQ01` is the 1st quest ("sid_journal_E01_MQ01_Name": "There and Back Again")
* `E02_MQ01` is the 2nd quest ("sid_journal_E02_MQ01_Name": "A Tough Awakening")
* `E02_SQ01` is the side quest ("Zhorik" quests, no name in the string list)

There are two folders, `QuestPrototypes` contains name definitions, `QuestNodePrototypes` contains quest graph.

The `Scripts/OnGameLaunch/OnGameLaunchScripts.cfg` file seem to have all the quest sequence but commented out.

* Game launches `Scripts/OnGameLaunch/OnGameLaunchScripts.cfg` that runs `OnGameLaunchScripts_E01_MQ01.cfg`.
* `OnGameLaunchScripts_E01_MQ01.cfg` runs `rootgraph_E01_MQ01` which is listed in `QuestNodePrototypes/rootgraph.cfg`.
* The output pin of `rootgraph_E01_MQ01` is `E01_MQ01_End` which is listed in `E01_MQ01.cfg`.
* `E01_MQ01_End` runs `E01_MQ01_Finish` that has `JournalAction = EJournalAction::Finish`.
* The output pin of `rootgraph_E02_MQ01` is `E02_MQ01_End` which is listed in `E02_MQ01.cfg`.

We cannot pin quests to exact map locations. Mission is related to multiple items scattered across the map.
The proper thing to do is to add quest references to items, akin to Fallout London.


#### Quest Items

Some items are tied to guests and added to stashes during quests via `EQuestNodeType::ItemAdd` nodes.

The `EQ110_HermitPDA` is added to Hermit's backpack via quest connector `EQ110_P.cfg`. The node name is `EQ110_P_ItemAdd_EQ110_HermitPDA`, it has `NodeType = EQuestNodeType::ItemAdd` and `TargetQuestGuid = 06FA06464829ACE48D0D6CBBD1962021` (backpack sid).

## Misc

Hints from STALKER G.A.M.M.A discord (https://discord.gg/8qg377vE54) and other sources, added comments.

<details>
<summary>Item Properties (click to expand)</summary><br>

_items on the ground are split into ~80k cfg files, not all of them are items tho, but its still thousands or tens of thousands of individual cfgs that contain the loose items pakchunk0-Windows\Stalker2\Content\GameLite\GameData\SpawnActorPrototypes\WorldMap_WP_

Note markers have SpawnType = ESpawnType::Marker, see 44DE8E9A4E838F5C0051AAB546F5A247.cfg

_I don't remember exactly, but I think XShowUnitAndSquadUIDs RADIUS might show SIDs of items ingame, including stashes_

XShowUnitAndSquadUIDs does not work. But it's an interesting idea to use UE4SS lua scripts to find items with raycasting.

</details>

<details>
<summary>Virtual Textures (click to expand)</summary><br>

_the active WP landscape size is 816000x816000 ue units, UI view scaled size is 32512x32512 the map texture projected on a plane which 32.512x32.512 units and then rendered in sections to UI. I simply measured it with live coordinates. This scale is what my teleport-anywhere-on-the-map-by-click mod uses._

I actually use 812900 and 65536x65536. At 816000 everything will be off (pot/non-pot textures? map/tile borders?).

_that world map is from T_WorldMap_UDIM.uasset it's virtual texture and all mips data are in ubulk i did modify fmodel source to extract tiles, cause otherwise it can't handle that texture ... i think i deleted everything, i was just a challenge to get that mip0 texture_

All the data is in ubulk packed with oogle. Stock FModel cannot open it: `[ERR] System.OverflowException: Array dimensions exceeded supported range. at CUE4Parse.UE4.IO.IoStoreReader.Read(Int64 offset, Int64 length)`. If you rollback and rebuild FModel with patch [#127](https://github.com/FabianFG/CUE4Parse/pull/127) it opens T_WorldMap_UDIM.uasset but says `Value cannot be null. (Parameter 'sourceArray')`. With `AlwaysUseChunkedReader = true` and `AllowLargeFiles = true` it reads ubulk, but still fails at image saving (`[ERR] System.NullReferenceException: Object reference not set to an instance of an object`).

With [pyUE4Parse](https://github.com/MinshuG/pyUE4Parse) it will be too slow. The data is Oogle compressed, see `IoStoreReader.py`: `def Read(self, chunkid: FIoChunkId) -> BinaryStream` and the python unpaker stucks. If you stop the ubulk reader early and continue to texture conversion, UE4Parse throws exception "Virtual Textures are not implemented". It needs a virtual texture reader, e.g. backported from [CUE4Parse](https://github.com/FabianFG/CUE4Parse). My take (WIP): https://github.com/joric/pyUE4Parse/blob/vt/vt_example.py.

A simple script to export virtual textures: https://github.com/joric/stalker/blob/main/scripts/vt_simple.py It's still kind of complex though, considering tile borders and Morton code. Read more about it here: https://discourse.threejs.org/t/virtual-textures/53353 (virtual textures), https://devblog.foxworks.cz/post?id=67 (DXT1 compression).

There's bread virtual texture in 4k - `Stalker2/Content/_Stalker_2/props/food/Textures/T_foo_bread_01_D.uasset`, 12 Mb in DXT1, raw data is about 72 mb (1:6 compression), multiple mips, mip0 is 64 Mb (4096 * 4096 * 4) RGBA ([T_foo_bread_01_D.jpg](https://i.imgur.com/S7ufxxy.jpeg)).

</details>

<details>
<summary>CFG Inheritance (click to expand)</summary><br>

Also see: https://www.nexusmods.com/stalker2heartofchornobyl/articles/138 (How to Override Sections of a Cfg)

1) refkey is similar to inheritance in oop. We can both override values from the parent and add new ones.
2) refkey to a generator with an ItemGenerator field overwritten rather than appending that field from the parent.
3) refkey on structure with refkey works badly and leads to errors and crashes. While it worked inside the original files, it just crashes when you move it to other files. Experiments pointed to the problem in refkey inheritance.
4) If you don't need to save fields from the original generator, it's better to completely override it, just using the same sid. If your generator is loaded later, it will completely overwrite the one loaded before it. If they have the same sid. Maybe that's the reason why you sometimes get an error when refkey is used together with the same sid?
5) Items with [0], [1], etc. these [0] or [] are not indexes but map keys or variable names. I mean that you can give them clear names and work with them as with fields, getting the possibility to inherit them. Inheritance via refkey of structures that have [0] or [] leads to errors, so it's better to use clear words.
6) The ItemGenerator field will be overwritten, not expanded, with either method. The best way I have found is to extend the generator in the original file by adding your generator as a subgenerator. This is the best way to easily resolve mod conflicts afterward. 2 mods that overwrite the same generator, each in their own file, is bad. It's hard to resolve the conflict because it's hard to figure out who added what and who should be referencing who.
7) if you add a subgenerator with a non-existing sid to a generator, it will just be ignored! No crash. This means that we can add all the subgenerators we need to the original file in one mod, and add implementations of these generators in other mods, and in an optional order. And it will work! And it's better if different modders have their own calls in the generators, rather than trying to override the same file.

</details>

## Zonekit

The official SDK called Stalker 2 Zonekit has been released in Jun 2025. Now you can run the game in the UE5 editor. Probably could help with re-capturing the high resolution map without pixelated areas and fog of war using an orthographic camera.

* https://www.reddit.com/r/stalker/comments/1lk3hoi/stalker_2_zonekit_modding_sdk_getting_started/
* https://youtu.be/lPlO4XekUKs
* https://store.epicgames.com/en-US/p/stalker-2-zone-kit
* https://support.stalker2.com/hc/en-us/sections/36534422256017-The-Modder-s-Zone

## Links

### Modding

* https://rentry.org/TravesS2moddingBible Stalker 2 Modding Bible
* https://github.com/Dmgvol/UE_Modding UE4/5 modding guides
* https://www.nexusmods.com/stalker2heartofchornobyl/mods/262 A Monolith's Guide to Replacing Virtual Textures
* https://github.com/CnRJay/Stalker-2-Dump-Files all cfg files from all patches
* [S2GUITools Items Creator](https://discord.com/channels/912320241713958912/1309182885756145685/13200940259691724900) ([invite](https://discord.gg/8qg377vE54)) ([image](https://github.com/user-attachments/assets/98487841-c0ee-45e8-86ea-da63a14477d1)) a new tool for creating consumables (in progress)
* https://www.nexusmods.com/stalker2heartofchornobyl/mods/1179 Stalker 2 Desolation Mod
* https://www.nexusmods.com/stalker2heartofchornobyl/mods/559 Stalker 2 World Map

### Community Maps

* https://mapgenie.io/stalker-2-heart-of-chornobyl/maps/the-zone/
* https://gamevlg.com/stalker-2/maps
* https://www.gamerguides.com/stalker-2-heart-of-chornobyl/maps/the-zone-map
* https://stalker-map.online/map/hoc (super cool!) [GitHub](https://github.com/thexii/stalker-map) [Reddit](https://www.reddit.com/r/stalker/comments/1eggrsn/interactive_maps_for_the_stalker_series/)
* https://map.stalker.wiki - a high-effort community map (I am not involved, I don't work for communities)
* https://lootmap.gg/stalker-2/the-zone/ something new and interesting, updated to 2.0 [Reddit](https://www.reddit.com/r/stalker/comments/1vxqs1v/stalker_2_interactive_map_updated_for_patch_20/)
* https://steamcommunity.com/sharedfiles/filedetails/?id=3790900903 Cartographic Atlas of the Zone by totktonada
* https://www.reddit.com/r/stalker/comments/1ncs6nj/topographic_map_stalker_2_v04/ topographic
* https://www.reddit.com/r/stalker/comments/1hjk56o/the_map_in_voronins_room_duty_base_shows_an_older/ diegetic
* https://orisha77.github.io/stalker2-topo/ height map, source code https://github.com/orisha77/stalker2-topo/
* https://www.nexusmods.com/stalker2heartofchornobyl/mods/2906 zone open map (cost of hope) with terrain

### Maptalks Issues

<details>
<summary>Currently submitted maptalks issues (click to expand)</summary><br>

* https://github.com/maptalks/maptalks.js/issues/2488 Markers depth
* https://github.com/maptalks/maptalks.js/issues/2493 Vertical lines
* https://github.com/maptalks/maptalks.js/issues/2495 Blurry popups (closed)
* https://github.com/maptalks/maptalks.js/issues/2506 Mobile issues
* https://github.com/maptalks/maptalks.js/issues/2509 Wrong marker
* https://github.com/maptalks/maptalks.js/issues/2510 Altitude option
* https://github.com/maptalks/maptalks.js/issues/2916 Popup drifting

</details>

### References

* https://steamcommunity.com/app/1643320/discussions/
* https://github.com/joric/maps/wiki

