# Permissions
There is one permission: `orbis.manage`. This gives you access to all administrative commands (selection, region management, help, etc.).

# Commands

> [!TIP]
> Some operations require confirmation; after running them, use `/orbis confirm`.
> The command framework provides value suggestions (known flags, worlds, groups).

## General
- `/orbis help [query]`
  - Shows command help. Filter with optional query.
- `/orbis confirm`
  - Confirms a pending action (e.g., destructive ops) within a short window.
- `/orbis wand`
  - Gives you the Orbis selection wand and prints usage lore in chat.
- `/orbis where`
  - Shows your current world id and all regions you are currently inside.

## Selection (`selection`, `select` or `sel`)
- `/orbis selection <type>`
  - Creates/sets your active selection to the given area type (see Area Types below).
- `/orbis selection clear`
  - Clears and deactivates your current selection.

Supported area types: cuboid, polygon, polyhedral, sphere.

## Regions (`/region` or `/rg`)
- Create/Define
  - `/rg create <name> [area_type] [--global] [--ignore-selection]`
  - `/rg define <name> [area_type] [--global] [--ignore-selection]`
  - Creates a new region.
    - Without `--global`, your active selection is used by default (if present).
    - `--global`: create a global region (no area).
    - `--ignore-selection`: ignore selection; uses default cuboid unless `[area_type]` is provided.
    - Selection type must match `[area_type]` if both are used.
- Set Area From Selection
  - `/rg area set <region>`
  - Replaces the region's area with your active selection (must match region's area type).
- Select Area
  - `/rg area select|sel <region>`
  - Replaces your active selection with the area a region spans.
- Set Radius Of Spherical Area
  - `/rg area radius <region> <radius>`
  - Sets the radius of a spherical area of a region.
- Remove/Delete (destructive; requires `/orbis confirm`)
  - `/rg remove <region>` or `/rg delete <region>`
  - Removes a region from all worlds and registries.
- Flags
  - Add:
    - `/rg flag add <region> <flag> [value] [--groups=<group1,group2,...>]`
  - List:
    - `/rg flag list <region>`
  - Remove:
    - `/rg flag remove <region> <flag>`
  - Set:
    - `/rg flag set <region> <flag> <value> [--groups=<group1,group2,...>]`
    - Adds the flag if it doesn't exist. With `--groups`, resets grouped state for that flag.
- Priority
  - `/rg setpriority <region> <priority>`
  - Sets region priority. Higher priority wins when overlapping regions differ.
- Parent/Inheritance
  - `/rg parent add <region> <parent>`
  - `/rg parent remove <region> <parent>`
  - Parents pass flags/members down; child overrides still take precedence.
  - Global regions cannot have parents.
- Worlds
  - `/rg world add <region> <world>`
  - `/rg world remove <region> <world>`
  - Adds/removes a region to/from a specific world's region set.
- Area Points
  - `/rg points add <region> <x> <y> <z>`
  - `/rg points list <region>`
  - Adds a point to the area; lists all points with teleport helpers.
- Members
  - Player members:
    - `/rg member add <region> player <uuid>`
    - `/rg member remove <region> player <uuid>`
  - Permission members:
    - `/rg member add <region> permission <permission>`
    - `/rg member remove <region> permission <permission>`
  - Members define who the region applies to; flags affect all “members” by default.
- Info
  - `/rg info <region>`
  - Clickable panel with priority, parents, area bounds, volume, points, members, and quick actions.
