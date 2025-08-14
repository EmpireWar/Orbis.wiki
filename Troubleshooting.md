# Troubleshooting

- Selection required
  - Ensure you have an active selection (`/orbis sel <type>`) and have placed the necessary points with the wand.
- Selection type mismatch
  - Your active selection type must match the region's area type when setting area or creating without `--ignore-selection`.
- Global region limitations
  - Global regions don't have areas and cannot have parents.
- Confirmation required
  - Some destructive operations require `/orbis confirm` within ~30s.
- What regions am I in?
  - Use `/orbis where` to see your world id and all regions at your position.

If you believe there's a bug, create an [issue](https://github.com/EmpireWar/Orbis/issues/new/choose).