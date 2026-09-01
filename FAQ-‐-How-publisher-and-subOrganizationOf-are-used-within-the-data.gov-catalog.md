- `subOrganizationOf` is **not** used to filter or group datasets by parent agency.
- Org filtering/faceting is driven by the harvest source's owning organization, not by parsing `publisher`/`subOrganizationOf` from the record.
- A separate Publisher facet exists, but it facets only on the flat `publisher.name` string — not `subOrganizationOf`.

*DA, last edited 2026-09-01*