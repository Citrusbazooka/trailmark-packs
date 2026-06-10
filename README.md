# trailmark-packs

Prebuilt offline map packs for [Trailmark](https://github.com/Citrusbazooka/TrailTrack) —
downloadable PMTiles archives of topographic basemap tiles covering corridors around
the Appalachian Trail, Pacific Crest Trail, and Continental Divide Trail.

Each pack is a single `.pmtiles` file (PMTiles v3) attached to a release here. The
app fetches `releases/latest/download/manifest.json` to discover available packs,
then downloads the sections the user picks.

## Data source & license

All tiles are from the **USGS National Map (USGSTopo)** —
`https://basemap.nationalmap.gov` — a work of the United States government in the
**public domain**. Credit: U.S. Geological Survey, National Geospatial Program.

Packs are built with throttled, cached requests (see `scripts/build-pmtiles.mjs` in
the main repo) to respect the service's fair-use expectations.
