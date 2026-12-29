# Parkrun EV Route Map

Interactive route map of the 37-waypoint EV road trip across NSW, ACT, and Victoria (`2,259.3 km` across 36 driving legs), featuring:

- Real driving route polylines from OSRM with direction arrows and route progress colouring
- An interactive **orange moving car button** that drives along the route in the direction of travel
- **65 GPS media pins** covering all **112 files** (`111` optimised photos + `1` video) in `media/`
- Automatic **3-second slideshow** popup triggered as the car passes each location

## Live Site

Hosted via GitHub Pages: `https://coochiqigong-art.github.io/ParkrunEV/`

## Repository Layout

```text
.
├── .github/workflows/static.yml   # GitHub Pages deployment workflow
├── .nojekyll                      # Serves static files directly without Jekyll
├── index.html                     # Self-contained interactive map & slideshow
├── index.csv                      # Source waypoints (37 stops, WKT format)
├── GPS_Assignment_Report.csv      # Audit log for DST-corrected & estimated GPS tags
└── media/                         # 112 optimised photos & video (58.5 MB)
```
