## What spatial metadata formats does data.gov support - place names, lat/long, GeoJSON?

Short answer: all of them are technically valid under DCAT-US, but they don't all work equally well for map search. If you want your dataset to actually show up correctly when someone draws a search area on the map, GeoJSON is the format to use.

### Why GeoJSON is the safe choice

The catalog's map search (the "draw a boundary and search within/intersects" feature on catalog.data.gov) needs the location in GeoJSON under the hood. Whatever format you provide, data.gov tries to convert it to GeoJSON before it's searchable on a map:

- If you already provide valid GeoJSON, it's used as-is. No conversion needed, and this is the most reliable path.
- If you provide something else, data.gov does its best to convert it, but that conversion isn't guaranteed to work.

### What happens with other formats

**Place names** (a word or phrase like "Arkansas" or "continental United States"): data.gov maintains a lookup table of points of interest across the United States, each with a matching GeoJSON reference. If your place name matches an entry in that table, it gets mapped to the right location automatically. If it doesn't match anything in the table, the dataset still saves and still displays normally on the website, it just won't be locatable on the map, since there's nothing to plot. The match has to be exact, including punctuation, for example [Washington, DC needs to be written as "Washington, D.C."](FAQ-‐-What-exact-spatial-string-resolves-to-Washington,-DC) with periods, or it won't resolve. The full lookup table isn't published yet, so if a string you're using isn't resolving, the safest fix is to skip the lookup entirely and provide an explicit geometry instead.

**Coordinate pairs** (two numbers, presumably latitude/longitude): data.gov assumes a lat/long pair and tries to figure out which number is which based on where in the world it plausibly falls. This works reasonably well for U.S. locations, which is the common case. It gets much harder for edge cases, for example locations near the antimeridian (the 180° line opposite the prime meridian, roughly through the Pacific), where guessing the right orientation is unreliable.

**Anything else** (WKT, GML, or unusual strings): WKT (well-known text) and GeoJSON are the two formats actually supported in practice. GML was mentioned as technically allowed but nobody appears to be using it.

### What changes in DCAT-US 3.0

DCAT-US 3.0 replaces the old free-form spatial string with a structured `location` object, still under the same `spatial` field, but no longer just a raw string you have to hope gets parsed correctly. That object can include:

- **prefLabel**: a human-readable name. If this is the only thing you provide, data.gov falls back to the same points-of-interest lookup table it uses for place-name strings today, so it's no more reliable on its own than a plain name string was under 1.1.
- **A bounding box**, **a full geometry**, or **a centroid** (a single representative point), each expected in GeoJSON or WKT.

The practical upshot: if getting accurate map placement matters to you, give data.gov an actual geometry (GeoJSON or WKT) rather than relying on a name alone, whether you're on DCAT-US 1.1 or 3.0.

*DA, last edited 2026-09-24*
