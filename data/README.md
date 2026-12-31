# Solna walking demo data

The local map and route use [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright), made available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The derived GeoJSON datasets in this directory are available under that license. Keep a visible credit linked to OpenStreetMap on the map and in the simulated street view.

## Snapshot from 31 December 2026

- `route.json` contains a WGS84 GeoJSON LineString, longitude first. The [OSRM foot route](https://routing.openstreetmap.de/routed-foot/route/v1/foot/18.000181,59.365864;18.004509,59.368313?overview=full&steps=true&geometries=geojson) from Råsundavägen 77 to Pyramidvägen 9C covers 441.7 m in an estimated 353.4 s. The line starts on the pavement and ends inside [Dalparkeringen](https://www.openstreetmap.org/way/140118307). The target represents the address given for Solna – Mall of Scandinavia Utomhus in [KINTO's station list](https://www.kinto-mobility.se/kinto-share/boka-bil/). Check the booking for the exact bay.
- `area.json` contains selected ways, tagged points and assembled multipolygons from the [OpenStreetMap API](https://api.openstreetmap.org/api/0.6/map.json?bbox=17.9901,59.3625,18.0149,59.3718). Complete features may extend past the requested bounds. Each GeoJSON feature has a stable source ID such as `way/159184735` and selected OSM tags as string properties. The file includes 1,700 lines, 1,063 polygons and 615 points. Building height and vegetation data are incomplete.

## Updating

Run `python3 scripts/geodata.py` from the project root with Python 3, curl and internet access. This refreshes both files offline from the app's perspective. The page never needs to call the public routing or editing APIs. Use this command only for occasional manual updates. The script checks the walking profile, endpoints, step lengths and key OSM objects before writing. If those change, review the pedestrian route, update the corresponding guard and recheck all scene cues. Inspect the crossing, the path to Dalvägen and the final parking entrance in both views. [Construction around Dalvägen](https://nyatunnelbanan.se/arenastaden/arbeten/dalvagen-hagalund) can change pedestrian access.
