# Mosques (static squares for «رمضان مكمّل»)

Mosque locations and names from **OpenStreetMap** © OpenStreetMap contributors, available under the Open Database License (ODbL 1.0): https://www.openstreetmap.org/copyright

This folder is a derived database: one JSON file per 0.1° square, rebuilt from a Geofabrik extract with `tool/mosques/build_tiles.py` in the app repo. It is offered under the same ODbL 1.0 licence.

## v2 (2026-12-23)

`v2/` joins the squares above with the mosques in **Overture Maps Foundation** places
(https://overturemaps.org, release 2026-12-16.0; CDLA-Permissive-2.0 and Apache-2.0 sources: Meta, Microsoft,
Foursquare), cleaned and de-duplicated by `tool/mosques/merge_overture.py` in the app repo. Same file format; rows from
Overture have ids beginning with `ov/`. Because it contains OpenStreetMap data, v2 as a whole is offered under the ODbL 1.0.
