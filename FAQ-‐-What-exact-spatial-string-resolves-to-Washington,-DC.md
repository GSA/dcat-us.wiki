## What exact spatial string resolves to Washington, DC?

Use `Washington, D.C.` (with periods after both D and C).

```
"spatial": {"prefLabel": "Washington, D.C."}
```

`Washington, DC` (no periods) does not match and will fail to resolve, producing a `SpatialTransformationException` warning like:

```
unable to spatially fix {'prefLabel': 'Washington, DC'}
```

The dataset still saves and displays normally, it's just not plottable on the map until the string matches.

### Why this happens

data.gov resolves a `prefLabel`-only spatial value by matching the string against an internal lookup table of place names, each mapped to a GeoJSON reference. The match has to be exact, so any variant, spelled-out or abbreviated, punctuated differently, extra whitespace, that isn't in the table won't resolve. `Washington, D.C.` happens to be the form in that table; `Washington, DC` isn't (confirmed by the harvester team, Sep 2026).

### Where the full lookup table lives

The full list of strings the lookup table recognizes isn't published anywhere yet. It exists as an internal CSV/data asset that the harvester team maintains (referenced from [the `database/` folder docs](https://github.com/GSA/datagov-harvester/tree/main/database)), but as of this writing it hasn't been published publicly. If you're hitting `SpatialTransformationException` for a place other than Washington, DC, the safest fix is to skip the lookup table entirely and provide an explicit geometry (a bounding box, centroid, or full shape) in GeoJSON or WKT instead of relying on a name string. See [What spatial metadata formats does data.gov support](FAQ-‐-What-spatial-metadata-formats-does-data.gov-support) for more on that.

*DA, last edited 2026-09-24*
