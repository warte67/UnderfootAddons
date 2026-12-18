# UnderfootAddons

*The Underfoot Clan Marketing Department — where quality assurance begins after the imp leaves the keyboard.*

![Warte Underfoot attempts to write a guild recruitment advertisement while his imp improves the typing.](images/Recruitment-Imp.png)

**World of Warcraft addons from the Underfoot Clan.**

*Useful tools. Questionable methods. Surprisingly few explosions.*

UnderfootAddons is a growing collection of small World of Warcraft addons created to make everyday gameplay a little more convenient—and occasionally a little more entertaining.

Our first project, **MurlocRecruiter**, began as a recruitment tool for **<Full Metal Murloc>** and has since grown into a configurable addon that other guilds can use, too.

## Addon catalog

### MurlocRecruiter — v1.1.0

A lightweight, manually triggered guild recruitment addon for **World of Warcraft Forever**. Set your guild name and recruitment messages in `config.lua`, then post a randomized advertisement when you choose.

**Current features**

- Randomly combines a recruitment advertisement with a separate invitation ending.
- Avoids immediately repeating the previous advertisement or invitation when alternatives are available.
- Checks the full message against a configurable chat-length limit (255 bytes by default), choosing only combinations that fit.
- Supports Guild, Say, Yell, and joined numbered chat channels.
- Offers local previews without broadcasting or affecting posting history.
- Enforces a configurable cooldown between manual posts (300 seconds by default).
- Displays a local startup message and configured guild name when loaded.

**Commands**

| Command | Action |
| --- | --- |
| `/mrecruit` | Post to Guild chat (default) |
| `/mrecruit g` or `/mrecruit guild` | Post to Guild chat |
| `/mrecruit s` or `/mrecruit say` | Post to Say |
| `/mrecruit y` or `/mrecruit yell` | Post to Yell |
| `/mrecruit 1` | Post to joined channel 1 |
| `/mrecruit 2` | Post to joined channel 2 |
| `/mrecruit 3` | Post to joined channel 3 (or another valid channel number) |
| `/mrecruit preview` | Preview a randomly assembled message locally |
| `/mrecruit help` or `/mrecruit ?` | Show available commands |

**MurlocRecruiter 1.1.0 never posts automatically.** Each advertisement requires a player command. Please respect your server's chat and recruitment rules.

## Work in Progress — MurlocRecruiter 2.0

**From guild advertisements to a more personal guild recruitment assistant.**

Version 2.0 is being planned around configurable recruitment methods, giving players a choice between public advertisements, personal invitations to guildless party members, and one-at-a-time recruitment of eligible players discovered in the current zone.

### Core design rule — Player-Initiated Messaging Only

> **No automatic outgoing messages. Ever.** MurlocRecruiter will **never** send a public advertisement, channel message, or private whisper without an explicit player-initiated slash command or macro keypress. **One activation sends at most one message.** There will be no background sending timers, unattended broadcasts, or automatically queued whispers.
>
> The addon may automatically observe party changes, track candidates, and prepare **local-only** recruitment notifications. These notifications and prompts appear **outside combat only by default**; events detected during combat can be held for later presentation. A notification is not permission to send a message.

This is a permanent design rule for version 2.0, not an optional setting.

### Proposed configuration interface

![Proposed MurlocRecruiter 2.0 options window, showing guild settings, recruitment controls, notification preferences, and message libraries.](images/config-proposed.png)

*Early GUI concept — a design mockup, not a screenshot of a working version. Layout, controls, and defaults may change during development.*

**Proposed features include:**

- **In-game configuration GUI** to manage settings and recruitment messages without editing Lua files.
- **Automatic guild-name detection**, with a manual override when needed.
- **Party recruitment assistance** that identifies guildless party members on joining, leaving, or manual inspection.
- **Zone recruitment** that discovers potentially guildless players in the current zone, with a macro-driven, one-candidate-per-activation approach; `/who` compatibility remains to be verified.
- **Player-controlled recruitment**: candidate notifications, approval and selection tools, and explicit macro/slash commands for every outgoing message.
- **One message per activation**: each command can select one eligible recipient and one randomized message, but never initiate unattended follow-up sends.
- **Six editable message libraries** for public advertisements, invitation endings, party-join whispers, party-departure whispers, manual whispers, and zone recruitment whispers.
- **Candidate management and contact history**, including approval, exclusions, and duplicate-contact protection across recruitment methods.
- **Out-of-combat local notifications and prompts by default**, with deferred notices rechecked for relevance; no outgoing messages are queued for automatic sending.
- **Account-wide settings by default**, with optional per-character overrides.
- **Persistent user configuration** stored separately from the factory defaults in `config.lua`.

**Status: Planning / Work in Progress.** These features and the pictured interface are proposals and are **not included in the current v1.1.0 release**.

Read the complete plan, options, and implementation stages in the **[MurlocRecruiter 2.0 Feature & Configuration Specification](MurlocRecruiter/MurlocRecruiter-v2.0-Specification.md)**.

*Underfoot Clan Marketing Department: Now considering quality over quantity. Management is cautiously optimistic.*

## Download

**[Download UnderfootAddons (ZIP)](https://github.com/warte67/UnderfootAddons/archive/refs/heads/master.zip)**

Download the ZIP, extract it, and copy the desired addon folder (for example, `MurlocRecruiter`) into your WoW `Interface/AddOns/` directory.

You do not need Git or a GitHub account to download the addons.

## Installation

1. Download or clone this repository.
2. Find the `MurlocRecruiter` folder.
3. Copy that folder into your WoW installation's `Interface/AddOns/` directory.
4. Make sure `MurlocRecruiter.toc`, `config.lua`, and `MurlocRecruiter.lua` are directly inside `Interface/AddOns/MurlocRecruiter/`, not nested in an extra folder.
5. Edit `config.lua` to set your guild name and messages, if desired.
6. Launch WoW or type `/reload` if the game is running.
7. Enter `/mrecruit help` to get started, or `/mrecruit preview` to test a message locally.

Example installation layout:

```text
World of Warcraft/
└── Interface/
    └── AddOns/
        └── MurlocRecruiter/
            ├── MurlocRecruiter.toc
            ├── config.lua
            ├── MurlocRecruiter.lua
            ├── README.txt                         (optional)
            └── MurlocRecruiter-v2.0-Specification.md (optional)
```

> **Compatibility:** MurlocRecruiter was developed for the WoW Forever client (`## Interface: 16001`). Compatibility with other WoW clients or versions has not been verified.

## Configuration — v1.1.0

Open **`MurlocRecruiter/config.lua`** in a text editor. This is the configuration file for the current release; you should not need to edit `MurlocRecruiter.lua` for ordinary customization.

| Setting | Purpose | Current default |
| --- | --- | --- |
| `guildName` | Guild name automatically prefixed to each advertisement as `<Guild Name>` | `Downtime` |
| `cooldown` | Minimum number of seconds between manual posts | `300` (5 minutes) |
| `maxChatLength` | Maximum assembled message length in bytes | `255` |
| `ads` | Recruitment message bodies, without the guild-name prefix or invitation ending | 30 messages |
| `invitations` | Randomized invitation endings | 20 endings |

For example:

```lua
guildName = "Your Guild Name",
cooldown = 300,
maxChatLength = 255,
```

**Editing messages:** Add or modify quoted strings in the `ads` and `invitations` tables. Keep the commas separating entries. Advertisement bodies should not include the guild name; the addon adds `<Guild Name>` automatically. The final message is assembled as:

```text
<Guild Name> advertisement text invitation ending
```

The addon selects only advertisement/invitation combinations that fit within `maxChatLength`. If no combination fits, it displays a local error instead of posting.

After editing `config.lua`, type `/reload` in game, then use `/mrecruit preview` to check the resulting messages before posting.

> **Coming in 2.0:** An in-game editor and SavedVariables-based overrides are planned so users can keep personal changes without modifying the factory-default configuration file.

## Future addons

MurlocRecruiter is just the beginning. Additional Underfoot creations may join this repository as they're developed. Each addon will have its own folder and documentation.

## The Underfoot Clan Development Team

| Team member | Official responsibility |
| --- | --- |
| **Pox Underfoot** | Magical Engineering |
| **Warte Underfoot** | Experimental Testing |
| **Roach Underfoot** | Asset Acquisition |
| **Grace Underfoot** | Quality Assurance (and frequent objections) |

## Disclaimer

> Our code is guaranteed to probably work.  
> Our lawyers recommend no further guarantees.

Made for fun, friends, and adventures in Azeroth. **MRGLGLGL!**
