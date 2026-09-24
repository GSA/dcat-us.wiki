## If I remove a record from my agency's DCAT source, will it be removed from data.gov automatically?

Yes. The harvester performs a complete synchronization against each agency's DCAT source on every harvest run. data.gov's catalog is meant to mirror the source, not accumulate records independently of it. If a record is removed from the source `data.json`/DCAT-US feed, it will be removed from the catalog on the next harvest.

This means there's no separate "delete from production" step needed or available on the data.gov side; the source of truth is always the agency's published feed.

*DA, last edited 2026-09-24*
