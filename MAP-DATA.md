# Kualoa map data — better-map pass (2026-12-31)

## Done
- **Terrain LOD chunks**: base 10 m DEM mesh (~810k tris, single draw) split into 72 chunks
  rendering 10 m near (<1100 m), 20 m mid, 40 m far; altitude forces coarser levels.
  Whole-map view terrain ≈51k tris. Original mesh retained hidden for designer raycast.
- **True 5 m near-field patch**: `assets/dem5.b64`, 1241x1309 grid over the same extent,
  block-mean (5x5 m) from USGS 3DEP 1 m lidar tiles, project HI_NOAAMauiOahu_2020_B20
  (EPSG:26904, public domain), sampled UTMx=619091+x, UTMy=2380088-1.0675z to preserve
  world alignment. A 700 m / 140-segment patch rebuilds around the camera (snapped 100 m,
  only below 900 m camera height), blended to the base mesh at its edge.
  Validation vs shipped 10 m DEM at coincident points: mean -0.03 m, RMS 1.38 m, p95 |diff| 2.7 m.
- **Spike/hole cleanup (hydrology-adjacent)**: isolated spikes >20 m from 3x3 median with
  good coverage replaced by median (7 cells); interior zero holes surrounded by high
  ground filled from median (1 cell). Boundary, pond cutout, makaha, ocean sinking and
  Mokoli'i teardrop warp preserved in rendering rules; patch fades out over Mokoli'i.
  Full hydrology conditioning (flow enforcement) was not applied: the DEM is bare-earth
  lidar and the pond/coast are hand-registered; reconditioning risks moving Andy's geography.

## Blocked / not used, precisely
- **DSM-DTM vegetation/building heights**: the 2020 project publishes bare-earth 1 m DEM
  tiles and classified LAZ/EPT point clouds, no ready DSM raster. Deriving DSM requires a
  PDAL/LAStools pipeline over the EPT cloud (usgs-lidar-public HI_NOAAMauiOahu_1_B20 /
  _2_B20) subset to Kualoa, max-Z gridding at 5-10 m, minus this DTM. State of Hawaii
  DSM rasters are 1999-2017 lidar, partial coverage, mismatched date/alignment vs the
  2023 collection. Not fabricated from landcover; canopy proxy remains existing foliage.
- **Orthophoto drape**: Hawaii Statewide GIS Vivid orthoimagery is licensed Maxar-DigitalGlobe
  data via USDA; service terms state commercial use prohibited and original data not
  downloadable via public access. Licensing does not clearly permit republishing tiles in a
  public GitHub Pages repo, so no imagery was used. NAIP Hawaii would need EarthExplorer
  account + verification of current terms/resolution before use.

## Sources
- USGS TNM API, Digital Elevation Model (DEM) 1 meter, tiles x61y238, x61y239, x62y238,
  x62y239, HI_NOAAMauiOahu_2020_B20. All 3DEP products are public domain.
- Hawaii GIS Vivid_2020/Vivid_2022 ImageServer service descriptions (license terms above).
