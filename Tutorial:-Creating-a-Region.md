# Tutorial: Creating a Region

This quick guide walks you through using the selection wand and creating a region.

## 1) Get the wand
- Run `/orbis wand`.
- The wand's lore explains how to add points: Left Click to add a point, Right Click to remove the previous point.

## 2) Choose a selection type
- Run `/orbis sel <type>` where `<type>` is one of: `cuboid`, `polygon`, `polyhedral`, `sphere`.

## 3) Mark your selection
- Use the wand to add points according to the type:
  - Cuboid: set two opposite corners.
  - Polygon/Polyhedral: add multiple points.
  - Sphere: set center (single point).

## 4) Create the region
- `/rg create <name>` uses your active selection automatically.
- Options:
  - Provide `[area_type]` to specify a different area type.
  - `--ignore-selection` to skip the current selection and use default cuboid (unless `[area_type]` provided).
  - `--global` to create a global region (no area).

## 5) Add it to a world (if needed)
- `/rg world add <region> <world>`

## 6) Configure flags
- `/rg flag set <region> <flag> <value>`
  - Example: `/rg flag set spawn orbis:can_break false`

## 7) Adjust priority
- `/rg setpriority <region> <priority>` (higher wins in overlaps)

## 8) Inspect
- `/rg info <region>` for a clickable overview (priority, parents, area bounds, volume, points, members).

Handy:
- `/orbis where` shows your world id and all regions at your position.
- `/rg points list <region>` shows points with teleport actions.