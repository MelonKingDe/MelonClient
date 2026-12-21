# MelonClient

A client-side Fabric mod for **Hypixel SkyBlock**, for **Minecraft 26.3 and 26.4**.

## Downloads

| | Newest version | Download |
|---|---|---|
| **MelonClient** (mod) | ![mod](https://img.shields.io/github/v/release/MelonKingDe/MelonClient?filter=v*&label=mod&color=2BD67B) | [Latest release](https://github.com/MelonKingDe/MelonClient/releases/latest) |
| **MelonClient Companion** (Android app) | ![app](https://img.shields.io/github/v/release/MelonKingDe/MelonClient?filter=app-v*&label=app&color=2BD67B) | [MelonClient-Companion.apk](https://github.com/MelonKingDe/MelonClient/releases/latest/download/MelonClient-Companion.apk) |

Every release has one jar per Minecraft version: take the one that ends with your version (`+26.3` or `+26.4`).
26.2 is no longer supported; the last version for it is 4.9.9.

## Install

1. Install [Fabric Loader](https://fabricmc.net/use/) for your Minecraft version and put
   [Fabric API](https://modrinth.com/mod/fabric-api) into your `mods` folder.
2. Put `MelonClient-<version>+<minecraft>.jar` into the `mods` folder (Java 25).
3. Start the game and press **H** (or type `/rke`) for the settings.

After that the mod updates itself: a new version is downloaded in the background and active at the next start.

## What it does

- **HUDs:** collection tracker with Elite ranks and items per hour, collection race, scoreboard, inventory, music with
  synced lyrics, minion time warp, Social XP, tracked players, stalking, Rift Weight, a Vampiric Melon counter and more. All movable and
  scalable in the GUI editor.
- **Menus:** inventory screen, storage overlay, wardrobe, profile viewer and every chest menu in the same style.
- **Visuals:** rift sky, main menu, Better F3, viewmodel, particle trails, glow borders, frame blending.
- **Chat:** split chat with tabs, chat heads, search, highlights, stacked duplicates and more.
- **Tools:** command keybinds, inventory buttons, auto updates, the Android companion app with push notifications.

## Privacy

Your Minecraft UUID is sent to the Elite API (api.eliteskyblock.com) for the lookups. For tracked players the name is
sent to Mojang (name -> UUID) and the UUID to the Elite API. Features that use the Hypixel API use your own API key.

## Credits

- Better F3 follows the BetterF3 mod by cominixo / TreyRuffy (MIT).
- Dye features are based on [DyeAddons](https://github.com/AlexanderMartens/DyeAddons) by Anlg (Apache License 2.0).
- Doomscroll is based on [Doomscroll](https://github.com/FlxmeMC/doomscroll) by xFlxme (MIT).
- Frame blending is based on [Blend Frames](https://github.com/BRUNOXUU/blend-frames) by Brunu (MIT).
- The music HUD is modeled after the SpotifyOverlay mod (CC0).
- The storage overlay is modeled after Skysoft, the scoreboard after CustomScoreboard by meowdding and the chat prefixes
  after SkyOcean; MelonClient uses its own code for these.

The license texts are included in the jar.
