This page details how you can migrate from certain plugins.

Don't see support for the plugin you want to migrate from? [Open an issue.](https://github.com/EmpireWar/Orbis/issues/new/choose)

> [!CAUTION]
> The migration system is nowhere near perfect.
> It is highly likely you will experience some form of data loss.
> If there is a bug, e.g. a flag that is not migrated properly, then open an issue.

## Migration from WorldGuard

Orbis includes a migration tool when running alongside WorldGuard.

- Run `/orbis migrate worldguard` to migrate WorldGuard regions to Orbis (as best as possible).

Key differences:
- Not “protected by default.” Add the flags you want.
- No `passthrough` flag (concept does not exist).
- Flags affect all “members” by default.
- More granular flags (e.g., `damageable_entities` instead of broad “damage-animals”).
- Uses a custom wand (not WorldEdit's).
- Global regions: one per world and one for all worlds.
- Default region priority is 2; world-global is 1; all-worlds global is 0.
- WorldGuard API is not supported; use Orbis' API.