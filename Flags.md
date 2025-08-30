# Flags

Flags define rules within a region. Some flags accept complex values (lists, strings, numbers). Flags can be "grouped" to apply to specific member groups.

Key format follows Mojang's key (identifier) format (e.g., `minecraft:zombie`).

> [!NOTE]
> The `time` flag only works on Paper.
> This is because it is currently the only platform providing an API for per-player time.

## Default Flags

| Key                         | Type      | Default | Description                                                                                                       |
|-----------------------------|-----------|---------|-------------------------------------------------------------------------------------------------------------------|
| can_break                   | boolean   | true    | Whether players can break blocks.                                                                                 |
| can_place                   | boolean   | true    | Whether players can place blocks.                                                                                 |
| can_pvp                     | boolean   | true    | Whether players can attack each other.                                                                            |
| can_take_mob_damage_sources | boolean   | true    | Whether players can take damage from mobs.                                                                        |
| damageable_entities         | list<Key> | []      | Entity keys that can be attacked (e.g., `["minecraft:zombie","minecraft:husk"]`).                                 |
| can_destroy_item_frame      | boolean   | true    | Whether item frames can be destroyed.                                                                             |
| can_destroy_painting        | boolean   | true    | Whether paintings can be destroyed.                                                                               |
| can_destroy_vehicle         | boolean   | true    | Whether vehicles can be destroyed.                                                                                |
| fall_damage                 | boolean   | true    | Whether players take fall damage.                                                                                 |
| can_drop_item               | boolean   | true    | Whether players can drop items.                                                                                   |
| can_pickup_item             | boolean   | true    | Whether players can pick up items.                                                                                |
| block_inventory_access      | boolean   | true    | Whether players can access block inventories (e.g., barrels).                                                     |
| trigger_redstone            | boolean   | true    | Whether players can trigger redstone.                                                                             |
| activate_pistons            | boolean   | true    | Whether pistons can push and pull when activated (also prevents blocks being pushed from/into outside the region) |
| coral_decay                 | boolean   | true    | Whether coral should bleach naturally.                                                                            |
| leaf_decay                  | boolean   | true    | Whether leaves should decay naturally.                                                                            |
| growable_blocks             | list<Key> | []      | Block keys that can grow with age (e.g., wheat, sugarcane).                                                       |
| block_trample               | boolean   | true    | Whether blocks like farmland can be trampled.                                                                     |
| item_frame_rotate           | boolean   | true    | Whether item frames can be rotated.                                                                               |
| item_frame_item_place       | boolean   | true    | Whether items can be placed into item frames.                                                                     |
| can_enter                   | boolean   | true    | Whether players can enter this region. Useful with flag groups.                                                   |
| drain_hunger                | boolean   | true    | Whether players should lose hunger (cancels plugin sources if false).                                             |
| fire_spread                 | boolean   | true    | Whether fire should spread naturally.                                                                             |
| time                        | long      | 12000   | Time of day in ticks inside the region.                                                                           |
| invulnerability             | boolean   | false   | Whether players should take damage from any source.                                                               |
| entry_message               | string    | ""      | Message displayed when entering a region (MiniMessage supported).                                                 |
| exit_message                | string    | ""      | Message displayed when leaving a region (MiniMessage supported).                                                  |

## Examples

- Prevent block breaking in a region:
  - `/rg flag set spawn orbis:can_break false`
- Permit damaging only zombies and husks:
  - `/rg flag set arena orbis:damageable_entities ["minecraft:zombie","minecraft:husk"]`
- Custom entry/exit messages:
  - `/rg flag set plaza orbis:entry_message "<green>Welcome to the Plaza!"`
  - `/rg flag set plaza orbis:exit_message "<gray>Leaving Plaza..."`
- Make players invulnerable in an area:
  - `/rg flag set lobby orbis:invulnerability true`
- Lock time to noon:
  - `/rg flag set museum orbis:time 6000`