## <strong> 📜 Version History </strong>

v1.2.3
- **Smart Dropbox:**
  - Added support for custom chests introduced by other mods as item distribution destinations.
  - Expanded storage compatibility while keeping private chests, wardrobes, carts, ships, obliterators, tombstones, naturally generated containers and other Smart Dropboxes excluded.

v1.2.2
- **Smart Dropbox:**
  - Added support for Grausten Chests as item distribution destinations.

v1.2.1
- **Stone Pocket Portal:**
  - Updated destruction to use custom stone fragments instead of wooden portal fragments.
  - Added resistance to Ashlands cinder rain, preventing the portal from catching fire.
  - Changed the placement sound to match the vanilla Ashlands Stone Portal.

v1.2.0
- **Stone Pocket Portal:**
  - Added an Ashlands-tier portable stone portal that can transport metals and other normally restricted items.
  - Added the craftable Stone Portal Core, made at a level 1 Black Forge using 1 Portal Core, 2 Molten Cores, 2 Flametal and 10 Grausten.
  - The Stone Pocket Portal costs 1 Stone Portal Core to build and requires no nearby workstations.
  - Pocket Portal and Stone Pocket Portal share a limit of one placed portable portal per player per world.
  - Added custom visuals, glowing red runes, fiery portal effects and unique icons.
  - Added an independent configuration toggle for the Stone Pocket Portal.
- **Pocket Portal:**
  - Added a custom blue Pocket Portal build-menu icon.

v1.1.2
- **Mystical Light Ward:**
  - Reworked into four configurable modes: Off, Lights Only, Lights & Fires, and Lights, Fires, Stoves & Hot Tubs.
  - Added permanent fuel support for Campfires, Hearths, Bonfires, Stone Ovens and Hot Tubs, depending on the selected mode.
  - Default mode is Lights & Fires.
  - Updated compatibility with MarsarahTweaks' new Permanent Lights configuration, keeping both features mutually exclusive.

v1.1.1
- **Smart Dropbox:**
  - Replaced the inherited reinforced-chest appearance with a custom chest visual.
  - Added a custom Smart Dropbox build-menu icon.
  - Updated the build cost to 5 Fine Wood, 2 Copper, 2 Iron and 1 Thunderstone.

v1.1.0
- **General:** 
  - Reorganized configuration entries to remove numbered setting names and use Configuration Manager ordering instead.
- **Smart Dropbox:**
  - Added a new functional storage piece that distributes deposited items to nearby supported storage containing the same item type.
- **Small Sign:**
  - Added a smaller version of the vanilla wooden sign.
- **Mystical Light Ward:**
  - Recolored the Mystical Light Ward icon.

v1.0.0
- **Initial standalone release.**

- **Standalone Build Pieces Mod:**
  - Moved the custom build-piece system previously included in Marsarah Tweaks into the standalone MarsarahBuildPieces mod.
  - Added Jotunn integration for custom prefabs, pieces and recipes.
  - Added ServerSync configuration support.
  - Added MarsarahTweaks as an optional soft dependency for cross-mod compatibility.

- **Pocket Portal:**
  - Added the Pocket Portal and craftable Portal Core.
  - Portal Core is crafted at a level 4 Workbench using 5 Surtling Cores, 20 Fine Wood, 5 Freeze Glands and 20 Obsidian.
  - Portal Core has a maximum stack size of 1 and weighs 10.
  - Pocket Portal costs 1 Portal Core to build.
  - Limited Pocket Portals to one placed portal per player.
  - Added a custom Raven tutorial when obtaining the Portal Core.
  - Updated Pocket Portal ownership / max-build handling.

- **Glacial Stone Portal:**
  - Added the unused vanilla stone portal as a buildable Mountain-tier portal.
  - Requires a Stonecutter.
  - Build cost: 6 Stone, 2 Freeze Glands, 2 Surtling Cores.
  - Added MarsarahTweaks Max Portals Per Player integration.

- **Mystical Light Ward:**
  - Added a local, immersive permanent-light mechanic.
  - Refuels fueled light sources inside its radius to maximum fuel.
  - Default radius is 32m and can be configured from 5m to 50m.
  - Added a placement radius indicator.
  - Removed the normal Ward protection/ownership behavior.
  - Removed the inherited vanilla Ward Raven tutorial.
  - Existing Wards become dormant and their magical glow/effects are disabled when the feature is turned off.

- **Extra Lights:**
  - Added Green Standing Brazier using Guck as fuel.
  - Added Silver Sconce variants using Resin, Greydwarf Eyes or Guck.
  - Added Silver Hanging Brazier variants using Coal, Greydwarf Eyes or Guck.
  - Added blue and green Dvergr Wall Lanterns.
  - Added blue and green Dvergr Pole Lanterns.
  - Added recolored icons, flames, emissive materials and lighting for the new variants.

- **MarsarahTweaks Compatibility:**
  - Cheaper Build Pieces Amounts adjusts relevant custom light material costs.
  - Permanent Lights adjusts custom fueled-light build costs to include maximum fuel amounts.
  - Permanent Lights and Mystical Light Ward are mutually exclusive.
  - Brighter Lanterns applies matching brighter settings to colored Dvergr Lanterns.
  - Max Portals Per Player recognizes the Glacial Stone Portal.
