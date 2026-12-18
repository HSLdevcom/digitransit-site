---
title: Map API
description:
  info: Map API provides raster and vector tiles in various formats.
  architecture: https://raw.githubusercontent.com/HSLdevcom/digitransit-site/master/src/pages/en/developers/architecture/x-apis/4-map-api/architecture.xml
assets:
  - title: "Source for background maps"
    url: https://github.com/HSLdevcom/hsl-map-tileserver-gl
  - title: "Source for points of interest vector maps"
    url: https://github.com/HSLdevcom/opentripplanner
  - title: "HSL-map-tileserver-gl DockerHub"
    url: https://hub.docker.com/r/hsldevcom/hsl-map-tileserver-gl/
  - title: "HSL-map-tileserver-gl Dockerfile"
    url: https://github.com/HSLdevcom/hsl-map-tileserver-gl/blob/main/Dockerfile
  - title: "OpenTripPlanner DockerHub"
    url: https://hub.docker.com/r/hsldevcom/opentripplanner/
  - title: "HSL map style"
    url: https://github.com/HSLdevcom/hsl-map-style.git
  - title: "HSL OpenMapTiles fork"
    url: https://github.com/HSLdevcom/openmaptiles.git
  - title: "TileServer GL"
    url: https://github.com/maptiler/tileserver-gl
  - title: "HSL-map-generator-ui"
    url: https://github.com/HSLdevcom/hsl-map-generator-ui
docker:
  dockerfile: https://github.com/HSLdevcom/hsl-map-tileserver-gl/blob/main/Dockerfile
  imageName: hsldevcom/hsl-map-tileserver-gl:prod
  buildScript: https://github.com/HSLdevcom/hsl-map-tileserver-gl/blob/main/.github/workflows/buildAndPublishProd.yml
  runContainer: docker run -d -p 8080:8080 --name hsl-map-tileserver-gl hsldevcom/hsl-map-tileserver-gl:prod
  accessContainer: http://localhost:8080/styles/hsl-map/16/37313/18958.png
---

## Exploring HSL map style

HSL map style is available at https://github.com/HSLdevcom/hsl-map-style.git

[Readme file](https://github.com/HSLdevcom/hsl-map-style/blob/master/README.md) contains information of how to run map style on local machine.

HSL map style example:

`https://cdn.digitransit.fi/map/v3/hsl-map/16/37311/18963@2x.png?digitransit-subscription-key=<your subscription key>`

## Running the map server locally

The background map server is [TileServer GL](https://github.com/maptiler/tileserver-gl) packaged with the HSL map styles and Finland map data. The image is large (about 4.6 GB) because the map data is included.

```bash
docker run -d -p 8080:8080 --name hsl-map-tileserver-gl hsldevcom/hsl-map-tileserver-gl:prod
```

Raster tiles are served from `http://localhost:8080/styles/<style>/<z>/<x>/<y>.png` (add `@2x` for retina tiles, or `/512/` after the style name for 512px tiles). The image contains the styles `hsl-map`, `hsl-map-sv`, `hsl-map-en`, `hsl-map-fi-sv` and `hsl-map-grayscale`. The Digitransit API serves only `hsl-map`, `hsl-map-sv` and `hsl-map-en`. A style definition is available at `http://localhost:8080/styles/<style>/style.json`. The server has no API key checks. See the [repository README](https://github.com/HSLdevcom/hsl-map-tileserver-gl) for details.

On Apple Silicon computers, add `--platform linux/amd64` to the command.

## APIs

APIs are documented [here](../../../apis/4-map-api/). There are instructions for how to run OpenTripPlanner locally in [routing-api architecture page](../1-routing-api/).

## Related links

| URL                                                          | Project description                                                                                       |
| ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| https://github.com/mapbox/tilejson-spec                      | JSON format for describing map tilesets                                                                   |
| https://github.com/mapbox/vector-tile-spec                   | Mapbox Vector Tile specification                                                                          |
| https://github.com/mapbox/mbtiles-spec                       | MBTiles specification for storing tiled map data in SQLite databases for immediate usage and for transfer |
| https://github.com/CI-CMG/mapbox-vector-tile                 | Java library for generating MapBox vector tiles |
| https://wiki.osgeo.org/wiki/Tile_Map_Service_Specification | Tile Map Service Specification                                                                            |
| https://geojson.org/                                         | GeoJSON format for encoding a variety of geographic data structures                                       |
| https://github.com/maptiler/tileserver-gl                    | TileServer GL, the map server used for the HSL map tiles                                                  |
| https://openmaptiles.org/                                    | OpenMapTiles Project                                                                                      |
| https://github.com/openmaptiles/openmaptiles                 | OpenMapTiles development on GitHub                                                                        |
| https://github.com/HSLdevcom/OpenTripPlanner/blob/v2/doc/user/sandbox/MapboxVectorTilesApi.md | OpenTripPlanner vector tile layer documentation                                                                        |
