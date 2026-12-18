# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

TBZombieEvents is a **DayZ (Standalone) server mod** written in Enfusion "Enforce Script" (`.c` files, DayZ's C-like scripting language). It periodically spawns timed "zombie events" at configured map locations: it builds a location out of spawned buildings/objects and zombie AI (`ZombieBase`), optionally restricts start times and minimum online-player count, requires players to carry specific items to avoid taking zone damage, and broadcasts an on-screen announcement/message to players when an event starts or ends.

Unlike other TB mods in this developer's portfolio (e.g. TBDailyReward, TBWarParty), this repository has **no dependency on TBLib** — `TBZombieEvents/config.cpp`'s `CfgPatches` only requires `DZ_Data`/`DZ_Scripts`, and no script file references any `TBLib*` type. It is also a **single combined addon** rather than split client/server PBOs (see below).

## Repository layout

- `TBZombieEvents/` — the only PBO/addon source root. `config.cpp` declares `CfgPatches`/`CfgMods` with a single `TBZombieEvents` mod (`dependencies[] = {"Game","World","Mission"}`); note the `worldScriptModule` def sets `obfuscated = 1`.
- `TBZombieEvents/scripts/3_Game/const.c` — the mod's constants: the server config file path (`$profile:TBZZombieEventConfig.json`) and a single custom RPC id (`TB_ZOMBIE_EVENT_RECEIVE_MESSAGE`), used in place of a full RPC enum since this mod only sends one kind of message.
- `TBZombieEvents/scripts/4_World/` — `Builder/` (`TBZCreator` spawns creatures/items via `GetGame().CreateObject`, `TBZLocationBuilder` assembles a full event location), `Config/` (`TBZZombieEventConfig`, `TBZEventLocationConfig`, `TBZItem`, `TBZNeededItem`), `Models/` (`TBZEventLocation`, `TBZEventObject`, `TBZRememberedBuildings`/`Objects`/`Zombies` — objects the builder spawned and must clean up later), `Entities/ManBase/` (`modded class PlayerBase`, `TBZPlayerBaseHelper`), `Menu/` (the announcement popup), and `ZombieBase.c`/`TBZHelper.c`.
- `TBZombieEvents/scripts/5_Mission/` — `modded class MissionServer` (starts the `TBZEventService` timer loop), `modded class MissionGameplay` (installs the RPC listener), `EventListener/TBMPlayerEventListener.c`, and `Service/TBZEventService.c` (the main scheduling loop).
- `TBZombieEvents/layout/TBZ_Message.layout`, `TBZombieEvents/Data/sound/`, `TBZombieEvents/stringtable.csv`, `TBZombieEvents/pbo/TBZombieEvents.pbo` (prebuilt packaging output, not a source).
- There is no README, feature-list doc, or `OtherModContent/Templates/` stub folder in this repository (both are present in sibling TB mods but not here).

## Build, packaging, and "testing"

There is **no local build/lint/test tooling** in this repo (no npm/make/CI scripts) — Enforce Script is compiled by the DayZ engine itself:

- Correctness is verified by loading the mod in a DayZ server/client (BI's DayZ Tools/Workbench, or a running dev server), not by a CLI command.
- `.pbo` packaging under `pbo/` is a prior build artifact, not something to hand-edit; there is no `.gitignore` in this repo, so unlike sibling TB mods the `.pbo` currently is tracked as-is.
- If asked to validate a change, check Enforce Script syntax/consistency by reading the code (matching brace/paren structure, correct `modded class` usage and override signatures against the base DayZ API) rather than assuming a compiler is available.

## Architecture notes

### Event scheduling
`TBZEventService` (`scripts/5_Mission/Service/TBZEventService.c`), created once from `modded class MissionServer`, is a self-rescheduling `Timer` loop (`gameTimer.Run(..., this, "StartEvent")`). On each tick it checks `TBZombieEventConfig` gates (`playerControlled`/`minCountPlayer`, `timeControlled`/`startTimeHour`..`endTimeMinute`) and whether any configured `TBZEventLocation` is already active; if eligible, it randomly picks a location (avoiding immediate repeats), calls `TBZLocationBuilder.Create(...)`, and reschedules itself after `location.durationInMinutes + random(min,max)` minutes. It also announces the event to all online players via a custom RPC message rather than the config/menu system used elsewhere.

### RPC: a single message type, not an enum
There is only one RPC id, `TB_ZOMBIE_EVENT_RECEIVE_MESSAGE` (`scripts/3_Game/const.c`), sent with `SendMessageToPlayerZombieEvent(...)`. `TBZPlayerEventListener` (`scripts/5_Mission/EventListener/TBMPlayerEventListener.c`) is a plain class (not a TBLib listener base) that hooks `GetDayZGame().Event_OnRPC.Insert(HandleEventsTBZ)` in its constructor and removes it in its destructor; `modded class MissionGameplay.OnInit()` instantiates it. `HandleEventsTBZ` reads a `Param1<string>` and forwards the text to `PlayerBase.TBZDisplayMessage(...)`.

### Modded vanilla classes
`modded class PlayerBase` (`Entities/ManBase/PlayerBase.c`) adds `TBZDisplayMessage`/`TBZGetMessageMenu` and overrides `CanBeTargetedByAI` to consult the (also modded) `ZombieBase.CanAttackPlayer(vector)` — zombies spawned for an event only aggro within a configured `attackPosition`/`maxRadius`, so wandering zombies elsewhere behave normally. `modded class MissionServer`/`MissionGameplay` wire up the service and listener as described above.

### Config & persistence
`TBZombieEventConfig` (`Config/TBZZombieEventConfig.c`) is a plain class (no TBLib base) that self-initializes with defaults and calls `JsonFileLoader<T>.JsonLoadFile`/`JsonSaveFile` directly against `$profile:TBZZombieEventConfig.json`, server-side only (`GetGame().IsServer()`). It carries a `version` field but, unlike TBDailyReward/TBWarParty, does **not** currently implement the sequential `if(version == "N")` migration pattern — the field exists but is unused for migration; treat adding new persisted fields cautiously (existing profile JSON files won't have them) if introducing that pattern here.

### World building & cleanup
`TBZCreator` spawns creatures/items directly via `GetGame().CreateObject` + pathgraph updates; `TBZLocationBuilder` composes a full event out of buildings, decorative objects, spawned zombies and required items, tracking everything it created in `TBZRememberedBuildings`/`TBZRememberedObjects`/`TBZRememberedZombies` so the location can be torn down again after `durationInMinutes`.

### UI & localization
`TBZMessageMenu` (`Menu/TBMMessageMenu.c`) is a minimal, non-TBLib popup: it loads `TBZombieEvents/layout/TBZ_Message.layout` via `TBZUIItemCreator`, sets a `MultilineTextWidget`, and auto-hides itself after 10 seconds via a `Timer`. Messages combine literal text with stringtable keys resolved client-side (e.g. `"#new_event_start "`, `"#need_item "`) — add new keys to `stringtable.csv` (all language columns) rather than hardcoding display text.
