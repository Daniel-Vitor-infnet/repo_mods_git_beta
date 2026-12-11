# Ping It!

A pinging mod for **R.E.P.O.** that lets you highlight valuables, items, enemies, C.A.R.T.s, Cosmetic Boxes, scooters and locations for you & your team. Will run client side but other players will also need it to see your pings.

![ping](https://i.imgur.com/r1AwMtC.gif)

![cosm](https://i.imgur.com/d1Mzzgv.gif)

## Features

- Press **Middle Mouse Button** (Configurable) to ping whatever you're looking at within range. Redo it on the same ping to cancel it.
- Highlights **Valuables**, **Items**, **C.A.R.T.s**, **Cosmetic Boxes**, **Scooters** and **Enemies** using R.E.P.O. style ping graphics.
- **Multiplayer support** - pings are broadcast to all clients as long as they also have the mod
- Pings are labeled with the name of the person who pinged it. (Configurable)
- **Map Marker** - Location and Enemy pings spawn a marker on the map. (Configurable)
- **Location pings** - ping empty surfaces to drop a custom ping graphic visible through walls. Limited to 3 location pings per player. Requires the **Ping Anywhere** upgrade. (Configurable)
- **Ping info** - Shows info about the ping. Requires **Ping Info** upgrade (Configurable)

| Ping | Info |
|---|---|
| Valuables | Size and value |
| Items | Name and battery percentage |
| Enemy | Name and health |
| C.A.R.T. | Item amount and total value |
| Cosmetic Box | Rarity and health |
| Scooter | Name, Item amount/value, and battery percentage |
| Location | Distance |

- **Color Coded**

| Color | Target |
|---|---|
| Green | Valuable |
| Blue | Item |
| Red | Enemy |
| Cyan | C.A.R.T.s |
| Pink | Cosmetic Box |
| Beige | Scooter |
| White | Location |

## Upgrades

<details>
  <summary>Click to expand for the image</summary>
  
  ![upgrades](https://i.imgur.com/zLDL2C1.png)

</details>

| Upgrade | Effect |
|---|---|
| **Ping Anywhere** | Unlocks location pings on empty surfaces |
![pinganywh](https://i.imgur.com/qoGFES9.gif)
| **Ping Info** | Shows various different info on pings |
![pinginfo](https://i.imgur.com/ypvDjDA.gif)



## Configuration

Config file located at `BepInEx/config/eberk30.pingit.cfg` after first launch or in Mod menu if [REPOConfig](https://thunderstore.io/c/repo/p/nickklmao/REPOConfig/) is installed.

| Section | Key | Default | Description |
|---|---|---|---|
| Ping | `Ping Key` | `Middle Mouse` | Key or mouse button to ping with |
| Ping | `Range` | `20` | Max detection distance |
| Ping | `Cooldown` | `0.5` | Seconds between pings |
| Ping | `Cancel Pings` | `On` | Ping your own ping again to remove it |
| Ping | `Max Location Pings` | `3` | Location pings each player can have up at once |
| Ping Info | `Show Sender` | `On` | Show who sent the ping under its name |
| Ping Info | `Text Size` | `0.85` | Scale multiplier for ping info text |
| Ping Info | `Value` | `On` | Dollar value on valuables |
| Ping Info | `Size` | `On` | Valuable size class |
| Ping Info | `Damage Color` | `On` | Color valuables by how much value they've lost |
| Ping Info | `Enemy Health` | `On` | HP on enemies |
| Ping Info | `Battery` | `On` | Battery % on items |
| Ping Info | `Contents` | `On` | Cart / scooter box contents |
| Ping Info | `Vehicle Status` | `On` | Scooter seats or TUMBLED |
| Ping Info | `Cosmetic Condition` | `On` | Condition % on cosmetic boxes |
| Ping Info | `Genesis Pets` | `On` | Pets left on Genesis valuables |
| Ping Info | `Distance` | `On` | Distance to location pings |
| Ping Info | `Extraction Items` | `On` | Item count on extraction points |
| Duration | `Valuable` | `15` | Seconds a valuable or dead head stays pinged |
| Duration | `Item` | `15` | Seconds an item or cart stays pinged |
| Duration | `Enemy` | `15` | Seconds an enemy stays pinged |
| Duration | `Location` | `15` | Seconds a location ping stays up |
| Duration | `Cosmetic` | `15` | Seconds a cosmetic box stays pinged |
| Map | `Location Marker` | `On` | Toggle Location Map Marker |
| Map | `Enemy Marker` | `On` | Toggle Enemy Map Marker |
| Upgrades | `Ping Anywhere Upgrade` | `On` | Require upgrade or not (host's setting is used) |
| Upgrades | `Ping Info Upgrade` | `On` | Require upgrade or not (host's setting is used) |
| Debug | `Debug Logging` | `Off` | Only used for debugging |


