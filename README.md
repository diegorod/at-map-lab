# Treasure Map Overlay Lab

**One Clue Short of a Treasure / Research Tools**

Interactive tool that overlays the treasure map on a real hiking map so you can align landmarks, trails, and terrain.

## Live demo

**https://diegorod.github.io/at-map-lab/**

(Enable GitHub Pages if it is not already active: Settings → Pages → Deploy from branch `main` / root.)

## Features

- **Treasure map overlay** with:
  - Opacity control
  - Rotation (−180° to +180°)
  - Scale
  - Drag to position
- **Base maps**:
  - **Topo + AT** — OpenTopoMap (best Appalachian Trail visibility; contours in meters)
  - **USGS (ft)** — official US topo (contours usually in feet)
  - **Outdoors** — CyclOSM paths & trails
- Reset / show-hide overlay

## Usage

1. Pan & zoom the real map to your area of interest.
2. Drag the treasure map into place.
3. Adjust rotation, scale, and opacity until features line up.
4. Switch base layers as needed.

## Source

Self-contained `index.html` (treasure map embedded). Open it directly in a browser (internet required for map tiles).
