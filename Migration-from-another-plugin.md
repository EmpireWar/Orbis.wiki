This page details how you can migrate from certain plugins.

Don't see support for the plugin you want to migrate from? [Open an issue.](https://github.com/EmpireWar/Orbis/issues/new/choose)

## Migration from WorldGuard

Orbis includes a migration tool when running alongside WorldGuard.

- Run `/orbis migrate` to migrate WorldGuard regions to Orbis (as best as possible).

Key differences:
- Not “protected by default.” Add the flags you want.
- No `passthrough` flag (concept does not exist).
- Flags affect all “members” by default.
- More granular flags (e.g., `damageable_entities` instead of broad “damage-animals”).
- Uses a custom wand (not WorldEdit's).
- Global regions: one per world and one for all worlds.
- Default region priority is 2; world-global is 1; all-worlds global is 0.
- WorldGuard API is not supported; use Orbis' API.