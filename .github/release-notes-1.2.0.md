This integration has moved to https://github.com/jgogoes/syncenergy_ocpp
("OCPP for Sync Energy chargers (BG SyncEV)", domain `syncenergy_ocpp`).

1.2.0 is the last release here. It changes nothing else: your charger keeps
working. After updating, Settings > Repairs shows how to move.

Why move:

- Kept up to date: new fixes, features and upstream changes go there only.
- Recognises Sync Energy / BG SyncEV chargers by itself, including newer
  revisions, with no file edits.
- Sync controls appear only where your charger supports them.
- One-click diagnostics without your charger's id, serial or password.
- Submitted to the Home Assistant Marketplace.

Moving takes about 10 minutes and keeps your entity IDs, history and
statistics. See MIGRATION.md in the new repository. Do not use
"Delete and uninstall" on this integration before you move.

If you starred this repository, please star the new one too.
