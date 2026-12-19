# Aurevain map

Map images and records for the Aurevain Map (perchance.org/twilight-map). Everything sits in this one folder; there are no subfolders.

- `surface-*.webp` and `under-*.webp`: the surface map and the Dark Caverns map, packed by zoom level (`<layer>-<zoom>-<col>-<row>.webp`, zoom 0 to 5). The full map is 8192 by 4096.
- `aurevain-map-data.json`: territories, factions, peoples, towns, labels and landmarks, built from Aurevain Loremap 0.00.09.
- `index.html`: the same viewer as the Perchance page (Aurevain Map Viewer v0.00.12), so this site also works on its own.

The overlays (Dark Caverns over the land, biome bands, meridians, true and magnetic poles) are drawn from the existing images and need no new files.

Turn on GitHub Pages for this repository (Settings, Pages, deploy from the main branch, root folder).
The Perchance page needs `MAP_BASE` set to the Pages address, ending in a slash.
