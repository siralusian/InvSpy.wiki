# Activity Log

InvSpy keeps a compact, admin-facing log of inventory-related activity in a single SQLite
database (`invspy/invspy_activity.db` in the world save) — not a file per item, and not
NBT item-tagging (which would break vanilla stack-merging).

## What gets logged

- Player inventory/enderchest edits made through InvSpy itself.
- Container interactions (opening chests etc. — configurable, off by default for very
  high-volume categories where relevant).
- Creative-mode item grabs from the creative inventory.
- `/give` command usage.

Each category can be toggled independently via `/invspy config logging ...` or the config file
in the server's config folder (`FMLPaths.CONFIGDIR`, **not** the world save — this is
intentional, so the logging toggles survive across different worlds on the same server install).

## What is deliberately NOT logged

- Plain block mining — too high-volume to be forensically useful, and mining by itself isn't
  suspicious the way an item with no traceable origin is.
- Hopper/automated container transfers — only real player container interactions are recorded.

## Retention

Configurable from 1–365 days (default 90), stored in the database itself
(`/invspy config retention <days>`). Older entries are pruned automatically.

## Querying

Use `/invspy checkitem`, `/invspy checkplayer`, or `/invspy checkinventory` — each opens a
scrollable results screen with timestamp, actor, location, and item details.
