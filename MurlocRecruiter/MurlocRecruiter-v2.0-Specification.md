# MurlocRecruiter 2.0 — Proposed Feature & Configuration Specification

**Project:** UnderfootAddons / MurlocRecruiter  
**Status:** Planning draft  
**Date:** December 18, 2026

## Project goal

Evolve MurlocRecruiter from a simple randomized guild advertisement addon into a configurable guild recruitment assistant that supports both public advertising and personal recruitment through party interactions.

The design should accommodate different recruitment styles, from entirely manual to selectively automated, without forcing any particular approach on the user.

### Guiding principles

- **Everything configurable:** Recruitment methods, message libraries, timers, notifications, and candidate approval.
- **Account-wide by default:** Optional per-character overrides.
- **Preserve factory defaults:** `config.lua` remains untouched by the GUI.
- **In-game message editing:** No Lua editing required for normal configuration.
- **Automatic guild detection:** With a persistent manual override.
- **Responsible recruitment:** Duplicate protection, configurable delays, exclusions, and recruiter control.

## 1. Feature overview

| Feature | Current 1.1.0 | Proposed 2.0 |
|---|---|---|
| Public guild advertisements | Yes | Retained and expanded |
| Randomized advertisement text | Yes | Editable in GUI |
| Random invitation endings | Yes | Editable in GUI |
| Public posting cooldown | Yes | GUI configurable |
| Automatic guild detection | No | Yes, default |
| Manual guild override | `config.lua` | GUI configurable |
| Guildless party detection | No | Yes |
| Party join recruitment | No | Notify or automatic |
| Party departure recruitment | No | Notify or automatic |
| Manual targeted whispers | No | Yes |
| Randomized whisper delays | No | Configurable min/max |
| Candidate approval and exclusion | No | Yes |
| Recruitment history | No | Yes |
| Duplicate whisper prevention | No | Yes |
| Saved configuration | No | Account + character |
| GUI message editor | No | Five separate libraries |
| Restore factory defaults | No | Yes |

## 2. Recruitment methods

### Public advertisements

Retain the existing `/mrecruit` functionality, including Guild, Say, Yell, and numbered chat channels.

The addon continues combining a randomly selected advertisement with a separately randomized invitation ending, while checking the combined message against the chat length limit and avoiding immediate repetitions when possible.

Public posting remains manually initiated, with a configurable cooldown. Automatic public advertising is **not currently part of the proposal**.

### Personal party recruitment

Three triggers are proposed:

1. **Party join:** Detect a new guildless player entering the group.
2. **Party departure:** Recognize when a previously observed guildless player leaves.
3. **Manual command:** Inspect or recruit a selected player through a slash command or macro.

For joining and departing, each trigger has independently configurable behavior.

| Mode | Behavior |
|---|---|
| Disabled | No recruitment action |
| Notify only | Inform the recruiter and offer manual action |
| Automatic — all eligible | Queue a delayed whisper for each eligible player |
| Automatic — approved only | Queue a delayed whisper only after recruiter approval |

Manual recruitment remains available independently of automatic event handling.

## 3. Randomized whisper timing

Automatic recruitment must use a randomized delay rather than a fixed interval. Each automatic trigger selects a new delay between its configured minimum and maximum, with separate ranges for joining and departing.

**Example:** With a 20–60-second range, three eligible players might independently receive delays of 37, 54, and 23 seconds. The specific values are illustrative, not fixed.

Pending recruitment actions should be independently tracked per candidate, with the ability to cancel them. Eligibility must be checked again before sending.

## 4. Candidate management

When multiple guildless players are present, the recruiter must be able to distinguish between them.

The proposed **Candidates** panel shows each player's name, current or last-known party status, guild eligibility, approval state, and whether a whisper has already been sent.

Candidate actions:

- **Approve:** Allow recruitment, including delayed automatic recruitment when configured.
- **Skip:** Dismiss the current opportunity.
- **Exclude:** Prevent future recruitment attempts for that player until the exclusion is removed.
- **Whisper:** Prepare or send a randomly selected personal message.
- **Cancel pending:** Stop a scheduled automatic whisper.

Approval could apply only to the current encounter by default, with an optional persistent approval list. Contact history and exclusions should survive sessions when enabled.

## 5. Editable recruitment message libraries

All factory message strings belong in `config.lua`, organized into five independent tables.

| Library | Purpose |
|---|---|
| `ads` | Public recruitment advertisement bodies |
| `invitations` | Randomized endings such as “Whisper us for an invite!” |
| `partyJoin` | Whispers for newly joined guildless party members |
| `partyLeave` | Follow-up whispers after shared group activity |
| `partyManual` | General-purpose targeted recruitment whispers |

Each library has its own editor in the GUI, with the ability to add, modify, delete, preview, and restore messages.

The editor should display byte counts, validate length limits, and preview the complete assembled message, including any guild-name substitution.

Message libraries can be overridden at the account or character level.

## 6. Guild identity

The default guild identity method is automatic detection:

```lua
local guildName = GetGuildInfo("player")
```

The GUI offers **Automatically detect my guild** (default) and **Use custom guild name** (manual override).

Guild identity should refresh when the character's guild changes. If detection is unavailable, the addon should not generate an advertisement with a blank or incorrect guild name.

A manual override persists until explicitly cleared, and the GUI shows both the detected and effective recruitment guild.

## 7. Configuration and persistence

Configuration precedence, highest to lowest:

1. **Character overrides** — optional, highest priority.
2. **Account settings** — default user customization scope.
3. **Factory defaults (`config.lua`)** — permanent fallback.

The GUI writes to WoW SavedVariables, not directly to `config.lua`. Character overrides take priority over account settings, which take priority over factory defaults.

Each message library can be replaced independently at either scope. Removing an override restores inheritance instead of copying the inherited value.

## 8. Proposed GUI organization

| Tab | Contents |
|---|---|
| General | Guild detection, manual override, configuration scope |
| Advertisements | Public advertisements, invitation endings, cooldown |
| Party Recruitment | Join/leave modes, approval, randomized delays |
| Whisper Messages | Join, departure, and manual message editors |
| Candidates | Guildless players, approval, exclusion, pending actions |
| History | Previous contacts, cooldowns, duplicate prevention |

The interface should use native WoW-compatible controls where possible and avoid unnecessary external addon dependencies.

## 9. Proposed slash commands

Existing commands should continue working unchanged.

| Command | Action |
|---|---|
| `/mrecruit` | Post public advertisement to Guild |
| `/mrecruit g` | Post to Guild |
| `/mrecruit s` | Post to Say |
| `/mrecruit y` | Post to Yell |
| `/mrecruit 1` | Post to numbered channel 1 |
| `/mrecruit preview` | Preview public advertisement |
| `/mrecruit help` | Show command help |
| `/mrecruit config` | Open configuration GUI |
| `/mrecruit party` | Show guildless party candidates |
| `/mrecruit candidates` | Open candidate management |
| `/mrecruit whisper` | Prepare a whisper for the current target |
| `/mrecruit whisper Name` | Prepare a whisper for a named candidate |

For macros, provide commands that can be placed on action bars, with the exact send behavior controlled by configuration.

## 10. Safeguards and technical requirements

- **Duplicate prevention:** Avoid contacting the same player repeatedly, even if they join and leave several groups.
- **Pending action cancellation:** Allow scheduled whispers to be canceled, especially if a player becomes ineligible.
- **Eligibility validation:** Distinguish confirmed guildless players from players whose guild information has not loaded.
- **Contact history:** Record recruitment attempts and their triggers.
- **Whisper cooldown:** Separate from the public advertisement cooldown.
- **Opt-in automation:** Automatic whispering is disabled by default.
- **Manual exclusions:** Respect a recruiter's decision not to contact someone.
- **Client compatibility:** Verify WoW Forever's support for group events, timers, guild information, SavedVariables, and event-driven whispers.
- **Server rules:** Automatic messaging must respect the server's chat and anti-spam policies.

## 11. Proposed addon file organization

```text
MurlocRecruiter/
├── MurlocRecruiter.toc
├── config.lua
├── MurlocRecruiter.lua
├── MurlocRecruiterGUI.lua
├── Recruitment.lua
├── Candidates.lua
├── Messages.lua
└── README.txt
```

User-maintained configuration would be stored separately by WoW:

```text
WTF/
└── Account/
    └── <Account>/
        ├── SavedVariables/
        │   └── MurlocRecruiterDB.lua
        └── <Realm>/
            └── <Character>/
                └── SavedVariables/
                    └── MurlocRecruiterCharDB.lua
```

The `.toc` declares both saved-variable tables and loads source files in dependency order.

## 12. Decisions still worth considering

The major architecture is established, but several details remain open.

| Question | Suggested initial default |
|---|---|
| Automatic whispering | Disabled |
| Party join behavior | Notify only |
| Party departure behavior | Notify only |
| Candidate approval | Required for automatic recruitment |
| Join delay | Random 20–60 seconds |
| Departure delay | Random 30–120 seconds |
| Repeat contact suppression | 24 hours |
| Candidate approval lifetime | Current encounter |
| Exclusion lifetime | Persistent |
| Configuration scope | Account-wide |
| Guild detection | Automatic |
| Character overrides | Disabled until configured |
| Message libraries | Factory defaults initially |
| History retention | Configurable |

These are **proposed defaults**, not all finalized decisions.

## 13. Suggested implementation sequence

1. **Configuration foundation:** SavedVariables, automatic guild detection, manual override, account-wide settings, character overrides, and factory-default restoration.
2. **GUI and message editors:** Main configuration window, all five editable message libraries, previews, validation, and persistence.
3. **Party detection and candidate management:** Detect guildless party members, maintain candidate records, and implement join/leave notifications.
4. **Manual recruitment:** Add targeted whispers, macro-friendly commands, message selection, and history.
5. **Optional automation:** Implement independently randomized delays, approval requirements, eligibility checks, duplicate suppression, and cancellation.
6. **Testing and documentation:** Test on WoW Forever, update both README files, and prepare the 2.0 release.

## 14. Zone Recruitment (proposed)

Zone Recruitment adds a third method alongside public advertisements and party recruitment: a manually initiated, one-to-one invitation to a guildless player discovered in the current zone.

### Intended workflow

1. On request, query available player information for the current zone (subject to WoW Forever client capabilities).
2. Build a temporary list of players whose guildless status can be confirmed; do not treat missing or delayed guild data as proof of being guildless.
3. Exclude previously contacted players still within the suppression window, manually excluded players, and other ineligible candidates.
4. Select **one** eligible candidate, optionally at random, or let the recruiter choose from a list.
5. Select a random message from the dedicated `zoneWhisper` library.
6. Preview or send according to the configured mode; record successful contact in shared recruitment history.

**One macro activation contacts at most one candidate.** Zone Recruitment is manually initiated by default: no periodic scans, automatic batches, or continuous whispering are proposed.

### Configurable behavior

| Option | Proposed choices or behavior |
|---|---|
| Recruitment action | Preview and confirm (suggested default); send one whisper immediately; show candidates for manual selection |
| Candidate discovery | On-demand scan of current zone; manual refresh |
| Zone restriction | Current zone only (default) |
| Candidate selection | Random eligible player or manual selection |
| Repeat-contact suppression | Reuse shared history; configurable interval (e.g., 24 hours, 7 days, or no automatic repeat) |
| Exclusions | Reuse account/character exclusion and approval rules where applicable |
| Message source | Dedicated editable `zoneWhisper` library, with account-wide defaults and optional character override |

### Message library

Add a **sixth** independent message table in `config.lua`:

```lua
messages = {
    ads         = {},
    invitations = {},
    partyJoin   = {},
    partyLeave  = {},
    partyManual = {},
    zoneWhisper = {}, -- NEW: one-to-one zone recruitment messages
}
```

Zone messages should be suitable for a stranger who has not necessarily grouped with the recruiter. The existing GUI message editor features—add, edit, delete, preview, restore defaults, length validation, and configuration inheritance—also apply to this library.

### Proposed commands

| Command | Action |
|---|---|
| `/mrecruit zone` | Act on one eligible zone candidate according to the selected mode |
| `/mrecruit zone scan` | Request or refresh candidate discovery |
| `/mrecruit zone list` | Display discovered eligible candidates |
| `/mrecruit zone preview` | Preview candidate and message without sending |
| `/mrecruit zone config` | Open Zone Recruitment settings |

These commands are proposed additions; the existing 1.1.0 commands remain unchanged. A macro containing `/mrecruit zone` should perform **no more than one** recruitment action per activation.

### Client feasibility and safeguards

The likely discovery mechanism is WoW's `/who` query/results interface. Before implementation, verify whether the WoW Forever Lua API permits addon-initiated zone-filtered queries, exposes guild information in results, and delivers results in a form the addon can process. `/who` may be capped, throttled, delayed, or incomplete; discovery must never be presented as an exhaustive census of the zone.

Zone Recruitment should share candidate history, exclusions, suppression periods, and eligibility checks with party recruitment. It should avoid duplicate invitations across recruitment methods and respect the server's chat and anti-spam rules. If reliable guildless discovery is unavailable, the mode should fail gracefully rather than guess.

**Planning status:** Proposed feature, subject to WoW Forever API verification. Suggested default is **preview and confirm**, with direct one-whisper mode available as an explicit option.

## Overall direction

**MurlocRecruiter 1.1** helps a guild advertise.

**MurlocRecruiter 2.0** helps a recruiter discover, evaluate, and personally approach potential guildmates, while retaining the original advertisement functionality.

It should be useful to someone who wants only public recruitment, someone who prefers personal invitations after enjoyable dungeon runs, or someone who wants carefully controlled automation.

And it should still have the Underfoot Clan's sense of humor. The Marketing Department hasn't been fired; we're simply giving it better equipment.

> **Status:** Comprehensive planning draft, not yet an implementation specification. Further design decisions are needed for multiple candidates, automatic whisper timing, and recruitment approval behavior.
