# Commands

Base command `/invspy`, alias `/is`. All OP level 4.

| Command | Description |
|---|---|
| `/invspy inventory <player>` | Opens the target's inventory (online: live proxy container, offline: reads/writes their saved data). |
| `/invspy enderchest <player>` | Same, for the target's enderchest. |
| `/invspy checkitem <item> [player] [limit]` | Activity log: recent events involving a specific item. |
| `/invspy checkplayer <player> [limit]` | Activity log: recent events involving a specific player. |
| `/invspy checkinventory <player> [limit]` | Activity log: recent inventory/enderchest edits for a specific player. |
| `/invspy config retention <days>` | Sets activity-log retention (1–365 days, default 90). |
| `/invspy config logging playerinventory <true\|false>` | Toggles logging of inventory/enderchest edits. |
| `/invspy config logging containers <true\|false>` | Toggles logging of container interactions. |
| `/invspy config logging itemcreation <true\|false>` | Toggles logging of creative-mode item grabs and `/give`. |
