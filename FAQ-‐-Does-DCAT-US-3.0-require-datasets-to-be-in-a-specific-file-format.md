## Does DCAT-US 3.0 require datasets to be in a specific file format?

No. DCAT-US 3.0 is a metadata standard. It describes a dataset, it doesn't dictate what file type the dataset itself is distributed in. An agency's underlying data can stay in its current format (Excel, shapefile, PDF, whatever it already is) while only the metadata record is updated to comply with DCAT-US 3.0.

A few things this means in practice:

- Migrating to DCAT-US 3.0 is a metadata-mapping exercise, not a data-conversion project. The change is in how the dataset is described, not what the dataset is.
- There's no DCAT-US validator check on the distribution's underlying file type. Validation targets the metadata structure and values, not the resource itself.
- Open-format best practices (see the open-data-format FAQ below) still apply independently of DCAT-US 3.0 compliance. CSV/JSON over proprietary formats is encouraged, but that's a separate recommendation, not something DCAT-US 3.0 itself enforces.

*DA, last edited 2026-09-24*
