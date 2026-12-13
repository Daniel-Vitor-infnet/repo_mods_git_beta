# Halo Ghost Hauler

The **Ghost Hauler** pairs Halo's purple hull and neon pink console with twin plasma guns and curved grey metal storage doors. The raised seat gives you a clear view over the nose. Mount it and load valuables using the usual Hauler controls.

## Firing the front guns

While seated, **hold E on keyboard or X on Xbox** to fire continuously. The guns alternate left and right until you release the button. Tap for one shot. The next shot comes from the opposite side, even if you let go and start again. The game's **Hold to Shoot** prompt follows your Interact binding. This replaces the horn on the Ghost only.

Each shot uses the game's pistol bullet with a bright blue plasma core. Electric arcs and sparks flicker around the tracer. The muzzle flash and impact lighting glow neon blue. The regular pistol keeps its original colors.

The guns turn with the handlebars. When an enemy comes into view ahead, both guns track it and the prompt adds **Locked** in pink. You still choose when to shoot. If the enemy moves behind cover or out of view, the guns follow the steering again.

The Ghost looks for enemies up to 24 metres away and 35° either side of straight ahead. It fires one shot every 0.15 seconds for 10 damage before enemy resistance. Solid cover blocks shots. Only enemies take damage. Shooting needs a working, charged Ghost and uses no extra battery.

## Free Ghost in the Elephant Truck

With [Halo Elephant Cart](https://thunderstore.io/c/repo/p/banersstuff/Halo_Elephant_Cart/) and [Elephant Truck](https://thunderstore.io/c/repo/p/banersstuff/ElephantTruck/) enabled, look behind the miniature Elephant on the lower deck. One fully charged Ghost parks there each mission, facing the rear ramp. Move the cart out first for a clear path.

The free Ghost lasts one mission. It leaves your purchases and their batteries alone, so you can still bring a Ghost you bought. The extra vehicle skips the lobby and shop. If the space is blocked, the mod checks nearby spots behind the cart for ten seconds and skips the extra vehicle if none are clear.

To turn off the free spawn, set `SpawnBehindElephantCart = false` in `BepInEx/config/baners.ghosthauler.cfg` and restart. The host controls this setting.

## Shop

You can buy a Ghost Hauler with or without the Elephant mods.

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

The Ghost uses the regular Hauler chair with its original shape and its renderer hidden. Both purchased and free Ghosts raise the seat and mounting point by 45 cm. A small invisible support under the rider keeps the vehicle steady. The handlebars and storage controls stay in their usual positions. The stock hinges drive the curved doors. The vehicle keeps the Ghost appearance through ordinary damage and switches to the game's original wreck when destroyed.

The cosmetic wings and nose extend beyond the stock collision shape. The game still uses its original storage trigger, which is larger than the visible opening. The value limit doubles while the maximum size of individual valuables stays the same. The stock box display and handle are hidden with the old body.

Tested in R.E.P.O. v0.5.4 in single-player with virtual keyboard and Xbox inputs. Checks covered steering, the game's control prompts, single taps, alternating fire, release, plasma effects, target tracking, cover, damage, the raised seat, both hatches, storage limits, pricing and the truck spawn with Elephant Truck 0.2.7 and Halo Elephant Cart 0.2.2. Live multiplayer and a physical controller remain untested.

## Credits

The [Ghost model](https://sketchfab.com/3d-models/vehiclescovenantgroundghost-1c580ca67a8f4055b7c8c61b115024b8) by [jameslucino117](https://sketchfab.com/jameslucino117) is credited under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes include reshaping and smoothing the body, retinting the paint, fitting the neon display, separating the front guns and adding the animated rear compartment. The plugin uses the Hauler, rider components and pistol effects from the player's own installation of R.E.P.O. by semiwork. The archive contains no game assemblies, extracted seat mesh or pistol assets.

This unofficial fan mod uses AI-assisted code and modeling. Halo belongs to Microsoft. Microsoft and semiwork have no affiliation with this mod.
