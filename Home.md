# InvSpy Wiki

Lets OP-level-4 admins open any player's inventory and enderchest — online or offline — like a
chest, with full activity logging. No Cobblemon dependency, works in any NeoForge 1.21.1 modpack.

See the [README](https://github.com/siralusian/InvSpy#readme) for the full feature overview.

## Getting started

- `/invspy inventory <player>` or `/invspy enderchest <player>` opens the target's inventory or
  enderchest — works for both online and offline players automatically.
- `/invspy checkitem|checkplayer|checkinventory ...` queries the admin activity log.

## Pages

- [Commands](Commands) — full command reference.
- [Activity Log](Activity-Log) — what gets logged, retention, and configuration.

## Requirements

- Minecraft 1.21.1, NeoForge 21.1.233+.
- No required dependencies. Optional: CobbleCompanion (adds a Professor-tab button + gamemode
  switching in the inventory editor).

## Safety note

Editing an **offline** player's inventory while they're about to log back in is guarded against
data loss (their edits are discarded rather than silently overwriting the live session), but this
is still an admin power tool — use it responsibly and be aware every edit is logged.
