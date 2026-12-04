## [1.1.2]

### Added
- Chests can hold maps that lead to Atlantis, the Atlantis Tribune, the Sea Temple, the sea dragon and dragon skeletons, the sea-floor treasure, the Sunken Galleon, the Underwater Shrine, the Conduit Arch, the Stone Hound and the rare travel ship
- The ocean temple, moved over from Moog's Temples Reimagined
- Added a Moog's Ocean Structures advancement tab for finding shipwrecks, the Rare Travel Ship, Atlantis, ocean temples, dragon skeletons and the Stone Hound, with a challenge for finding them all

### Fixed
- Sea-floor structures no longer stick out of shallow water
- Treasure maps found aboard ships and wrecks now lead to buried treasure instead of being blank
- Buried treasure maps from ships and wrecks are now called Buried Treasure Map, like the vanilla ones
- The Atlantis Tribune and the small ocean temple no longer have gaps where their spawners and lights should be on Minecraft 1.20.3 to 1.20.6
- The empty chest at the top of the Atlantis Tribune now holds treasure
- Fixed the mod not loading on NeoForge 1.20.5
- Brushing the gravel in the dragon skeletons and the ruined wall now finds loot
- The Atlantis Tribune, the small ocean temple and the sunken birch and spruce ships no longer have air pockets underwater from buttons and pressure plates
- Chests that couldn't be opened because of a block above them now open; the small ocean temple's trapped reward chests are now barrels

### Changed
- Half the treasure maps in shipwrecks, sunken cabins and travel ship quarters now lead to treasure on the sea floor instead of a beach
- Now requires Moog's Structure Lib 4.1.0 or newer

## [1.1.0] - 2026-09-02

### Added

- Preview buttons for every structure in the Moog's Structure Library config screen.

### Fixed

- Barrels aboard the long ships, wanderer rafts, wrecks and the small ocean temple now hold loot instead of being empty.
- The small ocean temple's dry lower section no longer floods with water.

### Changed

- The unfinished docked spruce ship no longer generates. It was a work in progress that shipped by mistake.
- Only one acacia long ship generates now. The second was an unfinished build template and has been removed; acacia still turns up as often as the other woods.
- Wandering trader rafts no longer favour oak. Oak was turning up twice as often as every other wood; all nine now appear equally.
- Every structure has been rebuilt for each Minecraft version it supports, fixing a range of small visual and loading problems.

## [1.0.0] - 2026-08-09

### Added

Ships and wrecks:

- `mos:long_ship` (weighted pool of 4 woods: acacia with 2 full variants, dark_oak, oak, cherry)
- `mos:sunken_ship` (weighted pool of 2 multi-piece wood variants: spruce and birch)
- `mos:rare_travel_ship`
- `mos:docked_spruce_ship`
- `mos:hauling_ship_1`
- `mos:ship_small`
- `mos:ship_wreck_oak`
- `mos:ship_wreck_spruce`
- `mos:ship_wreck_dark_oak`
- `mos:wanderer_raft` (weighted pool of 10 wood variants: oak, spruce, birch, jungle, acacia, dark_oak, cherry, mangrove, snow, pale_forest)

Ruins and landmarks:

- `mos:ruins_atlantis` (weighted pool of 28 deep-ocean Atlantis ruin variants: `ruins_atlantis_1` through `ruins_atlantis_28`)
- `mos:ruined_house` (weighted pool of 20 sea-floor ruin variants: `ruined_house_1` through `ruined_house_20`)
- `mos:atlantis_tribune`
- `mos:small_ocean_temple`
- `mos:ruined_castle`
- `mos:ruined_church`
- `mos:ruined_archway`
- `mos:nether_portal_archway`

Oddities and decor:

- `mos:sea_dragon_skeleton`
- `mos:dragon_skeleton`
- `mos:conduit_arch`
- `mos:underwater_shrine`
- `mos:underwater_garden`
- `mos:magma_block_ravine`
- `mos:prismarine_dog_statue`
- `mos:buried_treasure`
- `mos:ocean_decor` (weighted pool of 5 small ocean-floor pieces: `pufferfish_dome`, `clam_shell`, `chest_stone`, `ruined_wall_1`, `axolotl`)
