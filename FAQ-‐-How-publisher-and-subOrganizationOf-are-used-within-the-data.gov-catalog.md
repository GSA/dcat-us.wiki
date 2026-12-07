## How are publisher and subOrganizationOf used within the data.gov catalog?

### The Publisher filter

The Publisher filter on catalog.data.gov uses the top-level `publisher.name` (or `publisher.prefLabel` if there's no `name`). `subOrganizationOf` isn't used to filter or group datasets.

For example, with this publisher:

```json
"publisher": {
  "name": "Transportation Security Administration (TSA)",
  "subOrganizationOf": [
    {
      "name": "Department of Homeland Security",
      "subOrganizationOf": []
    }
  ]
}
```

The Publisher filter shows **Transportation Security Administration (TSA)**, not Department of Homeland Security.

### The Organization filter

The Organization filter comes from the organization that owns the harvest source, not from `publisher` or `subOrganizationOf`. Every dataset from a DHS harvest source is listed under Department of Homeland Security, whatever its publisher is.

### Showing each component in the Publisher filter

- Put the component in `publisher.name` (for example FEMA, TSA or CBP). Each distinct name gets its own entry in the Publisher filter.
- Use exactly the same name every time. The filter lists each distinct string, so "TSA" and "Transportation Security Administration (TSA)" would show up as two separate entries.

### Is the parent in subOrganizationOf needed?

No. It's optional and doesn't change the filters. We still recommend keeping it, since it describes the hierarchy accurately for anyone reading the full metadata or using the API. It appears in the "Complete Metadata" section of the dataset page (see [How will subOrganizationOf be displayed on Data.gov?](FAQ-‐-How-subOrganizationOf-will-be-displayed-in-Data.gov)).

*DA, last edited 2026-12-07*
