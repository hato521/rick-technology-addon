# Rick Technology Addon

[简体中文](README.zh-CN.md) · [Downloads](../../releases)

![The Citadel of Ricks, rendered from the in-game map](citadel.png)

Open a portal to a friend, escape in free fall, or take your upgraded Portal Gun to the Citadel of Ricks.

Rick Technology Addon is an unofficial expansion for [Rick Technology by zzydd](https://github.com/zzydd/Rick-Technology-Mod), inspired by *Rick and Morty*.

## Features

- **Portal to bound mobs and players.** Sneak-right-click to bind a target. Select it in Portal Gun Control to aim your next shot at its current location.
- **Recover the cost of unused portals.** Eligible energy or Portal Fluid charges are refunded when a portal closes without anything passing through.
- **Adjust exits in obstructed terrain.** Coordinate-based shots can try higher exit positions when terrain blocks the original destination.
- **Keep an emergency escape ready.** Pin a waypoint and open an emergency portal with a hotkey. During a qualifying free fall, aim straight down to place the entrance in your path.
- **Turn a ping into a portal destination.** With the optional Ping Wheel integration installed, ping a block or entity and fire to target it.
- **Customize your Portal Gun.** Equip modules for automatic refills, Void Phase, or parallel-universe travel with the Interdimensional Anchor Upgrade.
- **Visit the Citadel of Ricks.** Take Rick's green Portal Gun or Evil Morty's yellow Portal Gun to a dedicated dimension, explore the domes, and trade with resident Ricks.

## Installation

The current No Voice pre-releases are [1.20.1 Forge sync.3](../../releases/tag/v1.5.1beta5-forge-sync.3-no-voice) and [1.21.1 NeoForge sync.3](../../releases/tag/v1.5.1beta5-neoforge-sync.3-no-voice). Both fix expedition returns with Traveler's Backpack and large stacks. The Citadel resident and Rick Prime voice events use silence while subtitles, dialogue timing, and other sound effects are preserved.

| Minecraft and loader | Java | Required Rick Technology build |
| --- | --- | --- |
| 1.20.1 Forge 47.4.x | 17 | 1.0.1 from [zzydd/9c12dcf](https://github.com/zzydd/Rick-Technology-Mod/tree/9c12dcfff1c464c642ffe82d54052690bcc4aee2) |
| 1.21.1 NeoForge 21.1.244 | 21 | 1.0.1 from [zzydd/30ecbf2](https://github.com/zzydd/Rick-Technology-Mod/tree/30ecbf2e8fcc22bee507cc1114581128c84c7f67) |

Choose the matching [pre-release](../../releases) and follow its links to the original author's build instructions. Install the same base mod and add-on release on the client and dedicated server. Beyond the Curve 0.0.1 is optional.

### Optional Ping Wheel integration

- [Minecraft 1.20.1 Forge – Ping Wheel 1.12.1](https://modrinth.com/mod/ping-wheel/version/OIvI752z) uses **Ping-Wheel-1.12.1-forge-1.20.1.jar**.
- [Minecraft 1.21.1 NeoForge – Ping Wheel 1.12.1](https://modrinth.com/mod/ping-wheel/version/Ayj3A9qT) uses **Ping-Wheel-1.12.1-neoforge-1.21.1.jar**.

For multiplayer, install the matching file on the client and server. Ping a target and fire a normal portal within three seconds by default.

## Credits and license

Original Rick Technology mod by **zzydd**. Add-on by **ハト**, with OpenAI Codex assistance.

The add-on follows the [Rick Technology Noncommercial Source-Available License 1.0](LICENSE). Third-party assets retain their applicable terms. See the [third-party notices](THIRD_PARTY_NOTICES.txt).

## Bug reports

Report bugs by [email at yufeif765@gmail.com](mailto:yufeif765@gmail.com) or by [direct message on Bilibili (mainland China)](https://bili2233.cn/B6XkjNz).

Please include either of the following:

1. **A reproduction video, a detailed written description, and your mod list with versions.** If you use a modpack, include its name and version if available.
2. **A complete startup log and a written description.** Attach the full log from the same run (usually `logs/latest.log`), from startup through the issue. Include the crash report if one was generated. For multiplayer issues, client and server logs can both help.

Describe the steps, the expected and actual results, and how often it happens. Include the Minecraft, Forge or NeoForge, base mod, and add-on versions. Say whether you were in single-player, on a LAN world, or on a dedicated server. You can redact tokens and private server addresses while keeping error messages and stack traces intact.
