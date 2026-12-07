# Treasure Map Overlay Lab

**One Clue Short of a Treasure / Research Tools**

Interactive research tool that overlays a treasure map on a real hiking map so you can align landmarks, trails, and terrain. Built for investigating clues against the Appalachian Trail and surrounding topography.

## Live demo

**https://diegorod.github.io/at-map-lab/**

If the page is blank or outdated, enable GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**, and make sure `index.html` is the latest build from this project.

## Features

### Base map
- **Topo + AT** — OpenTopoMap (strong Appalachian Trail and long-distance trail rendering; contour labels in meters)
- **USGS (ft)** — USGS National Map topo (contour labels typically in feet in the US)
- **Outdoors** — CyclOSM (paths and trail detail)
- Live **zoom level** and map center coordinates readout
- Pan and zoom the real map freely

### Treasure map overlay
- Full treasure map image overlaid on the base map
- **Opacity** control (see terrain through the parchment)
- **Rotation** (−180° to +180°)
- **Scale** control
- **Drag** to position the overlay
- Overlay is **anchored to the map** (moves and scales with pan/zoom — fixed to geography, not the screen)
- **Lock overlay** — prevent accidental dragging so you can pan/zoom the base map through the overlay
- **Show Faded/Erased Dashes** — toggle between the normal map and a version with faded/erased trail dashes
- **Download PNG** — export the currently selected treasure map image (normal or faded) at full resolution
- Reset overlay to defaults
- Show / hide overlay

### Points of interest
- **Little Rock Pond, VT** — one-click fly-to near the Appalachian Trail (Rutland County, Vermont)

### Saved settings
- **Save new view** — name and store the current state (map type, center, zoom, overlay position/opacity/rotation/scale/visibility, lock, faded-dashes mode, and geographic anchor)
- **Dropdown + Load** — restore a saved view
- **Save** — overwrite the currently selected saved view with the current state
- **Delete** — remove a saved view
- **Export JSON** — download a backup of all saves
- **Import JSON** — restore saves from a backup (merge or replace)
- Defaults seeded on first visit: **LRP Start Leg** and **LRP End Leg**
- Saves stored in browser `localStorage`

## Typical workflow

1. Choose a base map (Topo + AT recommended for trail visibility).
2. Jump to an area (e.g. Little Rock Pond) or pan/zoom manually.
3. Drag, rotate, and scale the treasure map until landmarks line up.
4. Adjust opacity to compare parchment features with real terrain and trails.
5. Use **Lock overlay** when you want to pan the base map without moving the treasure map.
6. Toggle **Show Faded/Erased Dashes** if you are studying trail-mark variants.
7. Save named views as you refine alignments; export JSON for backup or sharing.

## Source file

The app is a self-contained `index.html` (map images embedded). Open it directly in a modern browser; an internet connection is required for base-map tiles.

## Notes

- OpenTopoMap contour labels are in meters; USGS tiles are the better choice when you need feet.
- Geographic anchoring uses the overlay center and an approximate ground width so size stays consistent across zoom levels.
- Clearing site data for this origin will remove local saves; use Export JSON to keep a backup.
