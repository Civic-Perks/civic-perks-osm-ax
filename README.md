# Åland Islands — OpenStreetMap places and cities

The named places and the cities of **Åland Islands** (AX), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 1,193 places in 1 part(s) of this repository
- 331 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **0 cities**, **16 towns** and 315 smaller settlements, 331 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Brändö | town | 60.4136 | 21.0440 |
| Eckerö | town | 60.2136 | 19.6131 |
| Föglö | town | 60.0107 | 20.4247 |
| Geta | town | 60.3740 | 19.8498 |
| Godby | town | 60.2299 | 19.9881 |
| Hammarland | town | 60.2197 | 19.7379 |
| Jomala | town | 60.1523 | 19.9489 |
| Kumlinge | town | 60.2588 | 20.7782 |
| Kökar | town | 59.9216 | 20.9112 |
| Lemland | town | 60.0690 | 20.0860 |
| Lumparland | town | 60.1179 | 20.2607 |
| Mariehamn | town | 60.1024 | 19.9413 |
| Saltvik | town | 60.2739 | 20.0641 |
| Sottunga | town | 60.1286 | 20.6685 |
| Sund | town | 60.2530 | 20.1199 |
| Vårdö | town | 60.2422 | 20.3744 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
