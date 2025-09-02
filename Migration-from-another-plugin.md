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
- Regions are not "protected by default". Instead, you need to add what flags you want to a region to make it protected.
- The "`passthrough`" flag: There isn't one, due to the above.
- Flags affect all "members" by default.
- Orbis tries to avoid making flags that don't let you (the user) fine-tune them. 
For example, the `damage-animals` on WorldGuard is instead `damageable_entities` on Orbis. 
It is a list of entity "keys" e.g. `["minecraft:zombie", "minecraft:husk"]`. 
Meaning, you can pick *only the entities you want to allow to take damage*. This will also work with modded entities.
- WorldEdit: Orbis does not use WorldEdit's wand. Instead, it has a custom wand.
- `__global__` region: In Orbis, there is a global region per world and a global region for all worlds.
- Region priorities: By default, a region has a priority of 2. A world's global region has a priority of 1. The global region encompassing all worlds has a priority of 0.
- Plugins that use WorldGuard's API: Orbis does not support WorldGuard's API. Plugin developers will have to add support for Orbis' API.

## Migration from RPGRegions

Orbis includes a migration tool when running alongside RPGRegions.

> [!NOTE]
> You must be using the default (built-in) RPGRegions integration.
> Other RPGRegions integrations such as WorldGuard should use the Orbis migrator for that plugin instead and then set the RPGRegions integration to `Orbis`.

- Run `/orbis migrate rpgregions` to migrate RPGRegions integration regions to Orbis.