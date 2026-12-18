---
title: Deprecations
order: -11
---

## 9.12.2026 removed
- The bilingual Finnish / Swedish (`hsl-map-fi-sv`) and grayscale (`hsl-map-greyscale`) raster tile sources of the [background map](../apis/4-map-api/background-map/) have been removed. The remaining raster sources are `hsl-map`, `hsl-map-sv` and `hsl-map-en`, each also with a `-256` variant.
- TileJSON files (`index.json`) are no longer provided for the raster tile sources. TileJSON is still available for the vector tile source `hsl-vector-map`.

## 26.11.2024 announced and removed 3.4.2025
- Routing v1 API was replaced by Routing v2 API. The new API is documented in the [Routing API documentation](../apis/1-routing-api/).

- Routing data v2 API was replaced by Routing data v3 API. The new API is documented in the [Routing data API documentation](../apis/2-routing-data-api/).

- Map v3 API replaced the old Map v2 API (the remaining Map v2 paths were switched off together with the sources above on 9.12.2026). The new API is documented in the [Map API documentation](../apis/4-map-api/).


## 11.3.2022 announced and removed 4.4.2023
- https://hsldevcom.github.io/gtfs_rt/ replaces the following API endpoints:
  - https://api.digitransit.fi/realtime/trip-updates/v1/HSL
  - https://api.digitransit.fi/realtime/trip-updates/v2/hsl
  - https://api.digitransit.fi/realtime/service-alerts/v1/
  - https://api.digitransit.fi/realtime/service-alerts/v2/hsl
  - https://api.digitransit.fi/realtime/vehicle-positions/v1/
  - https://api.digitransit.fi/realtime/vehicle-positions/v2/hsl
  - https://api.digitransit.fi/realtime/raildigitraffic2gtfsrt/v1/hsl*

- https://api.digitransit.fi/map/v2 replaces all https://api.digitransit.fi/map/v1 endpoints. For more information, visit [map endpoints](../apis/4-map-api).

- https://api.digitransit.fi/realtime/raildigitraffic2gtfsrt/v1/national is replaced by https://rata.digitraffic.fi/api/v1/trains/gtfs-rt-updates
