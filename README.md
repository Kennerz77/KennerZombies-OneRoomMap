# Dr K's SPZombies One Room Map

**One Room**, a challenge map for **Dr K's SPZombies**. A dingy dark room under Customs. There's only one way in and out: a single barricaded window, with the zombies pouring out of the dark maze behind it. Every perk machine stands in a row along one wall, Pack-a-Punch sits at the end, and there is one mystery box that never moves. Turn the power on, hold the window, and survive. From round 15 the jail door to the exfil room opens every 5th round, if you dare leave.

Version 0.1.0, for **SPT 4.1.6**. Made by **Kenner**.

## Requirements

| Mod | Version | Why |
|---|---|---|
| SPT | 4.1.x (made on 4.1.6) | |
| [Dr K's SPZombies](https://github.com/Kennerz77/KennerZombiesSPT) (and its requirements) | 0.3.0 or newer | The zombies mode this map is for |

## Installing

1. Close the game and the SPT server.
2. Extract the zip into your SPT folder (the one with the `SPT_Runtime` folder). You should end up with:
   - `BepInEx\plugins\SPZombies_Maps\ZM_OneRoom\` with `bundles` (the map itself), `server` (its server settings) and the zombies layout, sounds and pictures
3. Start the server, then the game. In zombies mode, One Room shows up on the map screen and in the lobby's map list.

**Fika headless:** copy `BepInEx\plugins\SPZombies_Maps\ZM_OneRoom` onto the headless install as well, or matches it hosts can't load the map.

## Compatibility

- Never changes another mod's files, settings or load order.
- Only shows up in zombies mode: the normal map screen doesn't list it.

## Uninstalling

Delete `BepInEx\plugins\SPZombies_Maps\ZM_OneRoom`.

## Credits

- Made by Kenner, with the SPZombies Map Kit.

## Changelog

- **0.1.0:** first release.
