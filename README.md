# Appalachian Footpath Box Map Overlay Lab

Interactive research tool that overlays a treasure map on a real hiking map so you can align landmarks, trails, and terrain along the Appalachian Trail.

Inspired by [@OneClueShortofaTreasure](https://www.youtube.com/@OneClueShortofaTreasure).

## Live demo

**https://diegorod.github.io/at-map-lab/**

If the page is blank or outdated, enable GitHub Pages (**Settings → Pages → Deploy from a branch → `main` / root**) and upload the latest `index.html` from this project.

## Features

### Base map
- **Topo + AT** — OpenTopoMap (strong Appalachian Trail rendering; contour labels in meters)
- **USGS (ft)** — USGS National Map topo (contour labels typically in feet in the US)
- **Outdoors** — CyclOSM (paths and trail detail)
- Live zoom level and map center coordinates readout
- Pan and zoom the real map freely
- **Right-click** anywhere on the map to **copy GPS coordinates** (`lat, lng`) to the clipboard, with a confirmation popup

### Treasure map overlay
- Full treasure map image overlaid on the base map
- **Opacity**, **rotation** (−180° to +180°), and **scale** controls
- **Drag** to position the overlay
- Overlay is **anchored to the map** (moves and scales with pan/zoom — fixed to geography, not the screen)
- **Lock overlay** — prevent accidental dragging so you can pan/zoom the base map through the overlay
- **Map version** dropdown:
  - **Published** (default) — the published book map
  - **Faded/Erased Trails** — annotated map with faded/highlighted trail dashes
  - **Covers Details** — includes details from the version of the map Jon provided to the designer of the book
- **Download PNG** — export the currently selected map version at full resolution
- Reset overlay to defaults
- Show / hide overlay (when hidden, the overlay does not block map clicks or right-click GPS copy)

### Points of interest
One-click fly-to landmarks (north to south):
1. Little Rock Pond, VT
2. Bear Mountain, NY
3. High Point, NJ
4. Blue Mountain, PA
5. Max Patch, NC
6. Bly Gap, NC

### Saved settings
- **Save new view** — name and store the current state (map type, center, zoom, overlay position/opacity/rotation/scale/visibility, lock, map version, and geographic anchor)
- **Dropdown + Load** — restore a saved view
- **Save** — overwrite the currently selected saved view
- **Delete** — remove a saved view
- **Export JSON** / **Import JSON** — backup or restore all saves
- Defaults seeded on first visit: **LRP Start Leg** and **LRP End Leg**
- Saves stored in browser `localStorage`

### UI
- **Hide options / Show options** — collapse the sidebar for a wider map view
- Responsive layout for narrower screens

## Typical workflow

1. Choose a base map (**Topo + AT** recommended for trail visibility).
2. Jump to an area via **Points of interest** or pan/zoom manually.
3. Drag, rotate, and scale the treasure map until landmarks line up.
4. Adjust opacity to compare parchment features with real terrain and trails.
5. Switch **Map version** (Published / Faded/Erased Trails / Covers Details) as needed.
6. Use **Lock overlay** (or hide the overlay) when you want to pan the base map or right-click for GPS without moving the treasure map.
7. **Right-click** the trail map to copy coordinates for notes or external tools.
8. Save named views as you refine alignments; export JSON for backup or sharing.
9. Use **Hide options** for a full-width map while presenting or comparing.

## Source file

The app is a self-contained HTML file (map images embedded). Open it in a modern browser; an internet connection is required for base-map tiles.

## Notes

- OpenTopoMap contour labels are in meters; USGS tiles are better when you need feet.
- Geographic anchoring uses the overlay center and an approximate ground width so size stays consistent across zoom levels.
- Clearing site data for this origin removes local saves; use **Export JSON** to keep a backup.
