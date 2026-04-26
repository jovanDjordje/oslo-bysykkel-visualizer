# Oslo Bysykkel Flow Visualizer

Interactive browser visualization of Oslo City Bike trip patterns using open 2025 trip data.

The experiment started as a quick look at popular weekend leisure routes and turned into a map-based flow dashboard with:

- animated route direction
- workday/weekend view
- local hour slider
- hourly traffic distribution
- station label toggle
- draggable and zoomable Oslo map

## Run

Open `index.html` in a browser, or serve the folder with any static web server.

The visualization uses Leaflet from CDN and CARTO/OpenStreetMap tiles, so an internet connection is needed for the map layer.

## Data

Source: Oslo Bysykkel open data  
https://oslobysykkel.no/en/open-data/historical

The included `hourly_route_counts.js` file contains compact hourly counts derived from the local analysis export.
