# Librarian Trade Finder

A [Fabric](https://fabricmc.net/) mod that automates the tedious process of rolling a Librarian Villager's trades until you get the enchanted book you want. Cage a villager next to a lectern, tell the mod which enchantments (and at which price/level) you're after, and it will repeatedly break and place the lectern until a matching trade shows up.

![Minecraft](https://img.shields.io/badge/Minecraft-1.21.3-brightgreen)
![Loader](https://img.shields.io/badge/loader-Fabric-blue)
![Java](https://img.shields.io/badge/Java-21%2B-orange)
![License](https://img.shields.io/badge/license-GPL--3.0-lightgrey)
[![Modrinth](https://img.shields.io/badge/download-Modrinth-00AF5C)](https://modrinth.com/mod/librarian-trade-finder)

> **Client-side only.** The mod runs entirely on your client and works on both single-player and multiplayer worlds. It does not need to be installed on the server.

## Demo

https://user-images.githubusercontent.com/81023792/215837935-cf4967b6-59c7-4fef-88cf-0eba47f0b69f.mp4

<details>
<summary>Usage demo video</summary>

https://youtu.be/yM-0zCL1qAw

</details>

## Features

- **Automatic trade rolling** — breaks and re-places the lectern to re-roll the librarian's enchantment trade until it matches your criteria.
- **Search a whole list of enchantments** — select any number of enchantments and stop as soon as *any* of them appears.
- **Search a single enchantment** — target one enchantment with a specific level and maximum price via a command.
- **Per-enchantment filters** — set the desired **level** and **maximum emerald price** for each enchantment individually.
- **In-game config GUI** — pick enchantments and tweak options from a dedicated screen (also reachable through [Mod Menu](https://modrinth.com/mod/modmenu)).
- **Configurable keybindings** — select, start/stop, and open config all bound to keys.
- **Quality-of-life safeguards:**
  - *Prevent axe breaking* — automatically stops before your axe would break.
  - *Legit Mode* — auto-looks at the lectern/villager to avoid tripping some anti-cheats.
  - *Slow Mode* — throttles the process to make it look more legitimate.
  - *Teleport to villager* — helps recover lecterns that dropped out of reach.
- **Multi-language support** — English, German, Russian and Simplified Chinese.

## Installation

### Download (recommended)

Download the latest jar from **[Modrinth](https://modrinth.com/mod/librarian-trade-finder)** and drop it into your `mods/` folder.

[![Download on Modrinth](https://github.com/Prospector/badges/blob/master/modrinth-badge-72h-padded.png?raw=true)](https://modrinth.com/mod/librarian-trade-finder)

**Requirements:**

| Dependency | Version |
| --- | --- |
| Minecraft | 1.21.3 |
| Fabric Loader | ≥ 0.15.11 |
| [Fabric API](https://modrinth.com/mod/fabric-api) | any recent build |
| Java | 21+ |

> Playing on a server that runs an older Minecraft version? Use [ViaFabric](https://modrinth.com/mod/viafabric) so you can join with the latest client and still use this mod.

### Build from source

```bash
git clone https://github.com/Greeenman999/LibrarianTradeFinder.git
cd LibrarianTradeFinder
./gradlew build
```

The compiled jar will be in `build/libs/`.

## Usage

1. **Trap the villager.** Encase the librarian in a 1×1 area so it cannot move.
2. **Place a lectern** directly in front of the villager (so the trapped villager becomes/stays a librarian).
3. *(Optional)* **Set your keybindings** — defaults: open config `C`, start/stop search `O`, select lectern `I`.
4. **Select the setup.** Look at the lectern and press the *Select* keybinding (`I`) or run `/tradefinder select`. The mod saves both the lectern and the nearest librarian.
5. **Prepare your inventory.** Put enough **lecterns in your off-hand** and an **axe in your main-hand**. A faster axe breaks the lectern quicker, so the mod searches faster.
6. **Open the config screen** with the keybinding (`C`) or `/tradefinder config`.
7. **Pick your enchantments** on the left by clicking them, then set the maximum **price** and **level** you want.
8. **Tune the options** on the right (Legit Mode, Slow Mode, etc.) to your liking.
9. **Start the search** — click **Start Search**, or exit the screen and press the toggle keybinding (`O`), or run `/tradefinder start`.
10. **Stop early** at any time with the toggle keybinding (`O`) or `/tradefinder stop`. The mod also stops automatically once a matching trade is found and messages you.

### Commands

| Command | Description |
| --- | --- |
| `/tradefinder select` | Save the lectern you're looking at and the nearest librarian. |
| `/tradefinder search` | Start searching for the list of enchantments selected in the config. |
| `/tradefinder search <enchantment> [level] [maxPrice]` | Search for a single enchantment. `level` is 1–5, `maxPrice` is 1–64 emeralds (defaults: level 1, price 64). |
| `/tradefinder config` | Open the configuration screen. |
| `/tradefinder stop` | Stop the current search. |

### Keybindings

| Action | Default key |
| --- | --- |
| Select Lectern & Librarian | `I` |
| Start / Stop Search | `O` |
| Open Config Screen | `C` |

All keybindings can be reassigned under **Options → Controls → Key Binds** (category *Librarian Trade Finder*).

## Configuration

Options are edited through the in-game config screen and persisted to `config/librarian-trade-finder.json` in your Minecraft directory.

| Option | Default | Description |
| --- | --- | --- |
| **Prevent axe breaking** | on | Stops the search process before your axe would break. |
| **Teleport to villager** | off | Teleports you to the villager when the lectern breaks, to help pick up dropped lecterns. |
| **Legit Mode** | on | Automatically looks at the lectern/villager so some anti-cheats don't flag the interactions. |
| **Slow Mode** | off | Slows the process down to make it fairer and look more legitimate. |
| **Per enchantment** | — | For each enchantment: enabled/disabled, target level, and maximum emerald price. |

Enchantment price ranges by level (vanilla enchanted-book trades):

| Level | Emerald price range |
| --- | --- |
| 1 | 5 – 19 |
| 2 | 8 – 32 |
| 3 | 11 – 45 |
| 4 | 14 – 58 |
| 5 | 17 – 64 |

## How it works

The mod repeatedly cycles through a small state machine per lectern roll:

1. **Check** — read the librarian's current enchanted-book trade and test it against your selected enchantments, levels and max prices.
2. **Break** — break the lectern (turning the librarian back into a nitwit and clearing its trades).
3. **Place** — place a fresh lectern, giving the librarian a brand-new random trade.

This loops until a matching trade is found or you stop the search. See [`concept.txt`](concept.txt) for the original design notes.

## Common issues

- **"You are not looking at a lectern."** — Make sure your crosshair is on the lectern, not the villager.
- **The lectern doesn't get broken.** — Some anti-cheats block breaking the lectern or interacting with the villager when you're not looking at it. Try enabling **Legit Mode**.
- **My lecterns are disappearing.** — Dropped lecterns can end up behind the lectern or out of reach. Stop the mod, break the lectern, collect the items, then restart the search. Enabling **Teleport to villager** can help.

## Contributing

Issues and pull requests are welcome. Bug reports and feature requests can be filed via the [issue templates](.github/ISSUE_TEMPLATE). The project builds with `./gradlew build` and CI validates every push and PR against Java 21.

## License

Licensed under the [GNU General Public License v3.0](LICENSE).

## Support

If you run into problems, open an issue on [GitHub](https://github.com/Greeenman999/LibrarianTradeFinder/issues) or reach out on Discord: `@greenman999`.
