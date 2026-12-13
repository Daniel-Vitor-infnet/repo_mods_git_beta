# Halo Ghost Hauler

Look for the **Ghost Hauler** in the R.E.P.O. shop. It pairs the purple hull and neon pink console of Halo's Ghost with two curved storage doors that wrap around the tail. Mount it and load valuables using the usual Hauler controls.

| Vehicle | Storage limit | Standard shop price |
| --- | ---: | ---: |
| Hauler | $20,000 | $38,000–$48,000 |
| Ghost Hauler | $40,000 | $48,000–$58,000 |

Both can appear together and you can own one of each in the same save. Normal shop selection still applies, so you may see either, both or neither. When both appear, the Ghost's list price is exactly $10,000 above the Hauler's. The game can apply individual discounts afterward.

## Installation

1. Close R.E.P.O. and select your profile in Thunderstore Mod Manager.
2. Install **Halo Ghost Hauler** with its dependencies, BepInExPack 5.4.2305 and REPOLib 4.5.1. Disable any locally installed copy of Ghost Hauler before launching.
3. Launch the modded profile. For co-op, every player should install the same mod version and dependencies.

For manual installation, install both dependencies, then copy the archive's `BepInEx/plugins/Halo_Ghost_Hauler` directory into the same location in your profile. Keep the `Assets` folder beside `GhostHauler.dll`.

Haulers bought with the old cosmetic version remain standard Haulers. Buy the Ghost separately. Keep the mod enabled for saves that own a Ghost. Back up those saves before disabling or removing the mod, since the game needs its item registration to restore the vehicle.

## Gameplay and compatibility

The mod hides the original seat renderer while preserving the seat mesh, mount, rider and grab transforms, collision, steering, and storage logic. The stock hinges drive the curved doors. The vehicle keeps the Ghost appearance through ordinary damage and switches to the game's original wreck when destroyed.

The cosmetic wings and nose extend beyond the stock collision shape. The game still uses its original storage trigger, which is larger than the visible opening. The value limit doubles while the maximum size of individual valuables stays the same. The stock box display and handle are hidden with the old body.

Tested in R.E.P.O. v0.5.4 with inactive vehicle copies and an isolated in-memory shop. Checks covered both shop slots, price rolls in either spawn order, independent purchases, truck placement, storage limits, seat visibility, rider anchors, all 22 colliders, hatch motion, wreck and repair states, and exclusion of both stock vehicles. Driving, loading cargo during a run and live multiplayer have not been playtested.

## Credits

The [Ghost model](https://sketchfab.com/3d-models/vehiclescovenantgroundghost-1c580ca67a8f4055b7c8c61b115024b8) by [jameslucino117](https://sketchfab.com/jameslucino117) is credited under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes include reshaping and smoothing the body, retinting the paint, fitting the neon display and adding the animated rear compartment. The plugin uses the Hauler and rider components from the player's own installation of R.E.P.O. by semiwork. The archive contains no game assemblies or extracted seat mesh.

This unofficial fan mod uses AI-assisted code and modeling. Halo belongs to Microsoft. Microsoft and semiwork have no affiliation with this mod.
