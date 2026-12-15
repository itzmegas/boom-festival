# Boomland geography: evidence for v0.2

Use the [2025 festival plan](518283753_1166407895530941_8803438525549838839_n.jpg)
for venue relationships and Portugal's Direção-Geral do Território (DGT)
for physical geography. **The two have not yet been aligned.** No venue
coordinates, walking distances or local elevations are verified here.
Research notes as of 2026-12-15 for the [roadmap](../ROADMAP.md).

## What the festival plan tells us

North is up. The lake lies west of the main venue corridor. Sacred Fire is
north of Dance Temple; The Gardens is southwest of it and Alchemy Circle
farther south. Camping extends south and inland, with parking to the east.
Preserve these relationships before refining individual structures.

On the original 2000 × 1400 image, the 300 m scale bar spans about 195 px.
That gives roughly 1.54 m per pixel and 100 m per grid square. These are
straight-line estimates between printed symbols, not surveyed centers.

| From | To | Approximate separation |
| --- | --- | ---: |
| Sacred Fire | Dance Temple | 190 m |
| Dance Temple | The Gardens | 275 m |
| Dance Temple | Alchemy Circle | 320 m |
| Alchemy Circle | Cultural Plaza | 320 m |
| Dance Temple | Main Gate | 1,140 m |

The illustrated grounds span roughly 2.7 km east–west and 1.85 km
north–south. Treat these as framing estimates, not property boundaries.
The [existing geographic view](geographic-map.md) supplies a starting
area, not a control point for aligning the plan.

## Resume here: check Main Gate

The 2025 attendee selected these approximate centers in Google Maps.
Preserve the supplied digits for reproducibility, not as a claim of accuracy.
Offsets are local WGS84 approximations from Dance Temple, not scene units.

| Landmark | Latitude | Longitude | East (m) | North (m) |
| --- | ---: | ---: | ---: | ---: |
| Dance Temple | 39.97472703303413 | -7.183763804649239 | 0 | 0 |
| Alchemy Circle | 39.971929977574064 | -7.183854505122655 | -7.7 | -310.6 |
| The Gardens | 39.973099554625634 | -7.18615074731 | -203.9 | -180.7 |

Alchemy Circle's point is slightly off center. Straight-line distances from
Dance Temple are 310.7 m to Alchemy Circle and 272.5 m to The Gardens,
about 2.9% and 0.9% below the printed estimates. The Gardens to Alchemy
Circle is about 235.3 m. These checks support local scale only.

**Next session:** Ask the attendee for the 2025 Main Gate pin, not Walking
Gate. Compare its distance and bearing from Dance Temple with the plan
(roughly 1.14 km, slightly north of east). Keep it independent of the
initial fit. If uncertain, use a recognizable junction instead. No scene
positions have changed; field checks, terrain and artwork are separate work.

## DGT orthophotos: use the corrected framing

The attendee recognized the stages in the [corrected overview](https://geo.dgterritorio.gov.pt/wms/ortos2025?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&LAYERS=Ortos2025-RGB&STYLES=&CRS=EPSG:4326&BBOX=39.968,-7.190,39.981,-7.173&WIDTH=1400&HEIGHT=1400&FORMAT=image/png).
The Dance Temple pin falls near pixel (514, 676) from the upper left.
The [400 m Dance Temple crop](https://geo.dgterritorio.gov.pt/wms/ortos2025?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&LAYERS=Ortos2025-RGB&STYLES=&CRS=EPSG:4326&BBOX=39.972927,-7.186106,39.976527,-7.181422&WIDTH=1600&HEIGHT=1600&FORMAT=image/png)
shows a roughly circular cluster near the center. Its apparent 100–110 m
span is a visual estimate from a resized screenshot, not a canopy measurement.
The chat screenshots are not bundled; use these links to reproduce the views.

### Earlier reservoir view (not for alignment)

[Open the Boomland preview (DGT, PNG)](https://geo.dgterritorio.gov.pt/wms/ortos2025?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&LAYERS=Ortos2025-RGB&STYLES=&CRS=EPSG:4326&BBOX=39.950,-7.210,39.975,-7.174&WIDTH=900&HEIGHT=810&FORMAT=image/png)

The [WMS catalogue](https://geo.dgterritorio.gov.pt/wms/ortos2025?service=wms&version=1.3.0&request=GetCapabilities)
lists `Ortos2025-RGB` and `Ortos2025-IRG`. The RGB request above returned
HTTP 200 and a 900 × 810 PNG (792,148 bytes). The viewer could not display
it during research. Verify the visible extent before tracing anything.
The preview covers 39.950–39.975° N, 7.210–7.174° W at roughly 3.4 m
per pixel, not the source resolution.

- [DGT release, 25 August 2026](https://www.dgterritorio.gov.pt/novo-catalogo-de-ortofotos-de-portugal-continental-no-centro-de-dados-da-dgt):
  25 cm ground sampling, RGB and near infrared, mainland Portugal.
- [Acquisition metadata](https://snig.dgterritorio.gov.pt/rndg/srv/api/records/96d83932-f957-40d6-a2ea-3a25751c4b2d/formatters/xml):
  flight windows differ by lot between 29 March and 26 July 2025.
  The local flight date is unknown. Do not assume festival structures
  were present or that the reservoir level matched the event.
- [Download catalogue](https://cdd.dgterritorio.gov.pt/dgt-fe/catalogos/colecoes?filter=Ortofotos):
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit
  Direção-Geral do Território, identify the dataset, link the license and
  describe changes when reusing the imagery. This does not cover festival
  maps or photographs. No raster is bundled with the project.

## DGT LiDAR: national data confirmed, local files pending

The [national LiDAR record](https://snig.dgterritorio.gov.pt/rndg/srv/api/records/077a8c94-8b46-4a8a-8796-0d7fc4662f0c)
lists 0.5 m and 2 m terrain (MDT) and surface (MDS) models under CC BY 4.0.
Start with the 2 m MDT in the [DGT relief catalogue](https://cdd.dgterritorio.gov.pt/dgt-fe/catalogos/colecoes?filter=LiDAR+-+Modelos+Digitais+do+Relevo)
to check slopes between camping, parking and the shore. The MDS includes
objects above ground and is not a substitute for bare terrain. Local tile
IDs, coverage, height reference and elevation range remain unverified.

## Cross-edition evidence

The contributor attended in 2025 and reports broadly stable locations.
Use that edition as the baseline, not a guarantee: the organizer's
[2025 letter](https://boomfestival.org/news/letter-to-the-boomers-2025)
reports a new location for Chi Temple. The [2023 map post](https://reddit.com/r/boomfestival/comments/152jg9g/boom_festival_map_boomfestivalhq_2023)
and [program](https://ns2.boomfestival.org/boom2023/program) are leads,
not a completed spatial comparison. Maps for 2018 and 2022 remain open.
Compare the [festival gallery](https://boomfestival.org/gallery/2025)
with [winter views](https://boomfestival.org/gallery/2025/winter-at-boomland)
to distinguish permanent features from temporary structures.

## Follow-up alignment checks

Identify at least three widely separated, non-collinear road junctions
visible on both sources. Check the fit against a fourth independent feature.
Record discrepancies in meters before placing venues. Use the shoreline as
a secondary check, not a fixed anchor. Compare the result with the current
schematic and ask the 2025 attendee to review uncertain relationships.
