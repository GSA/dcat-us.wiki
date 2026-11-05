## When should a database table or view be its own dataset?

There's no single federal rule for this. Your agency decides how to group its data assets. A useful test is to list data at the level a user would look for it and use it.

A table or view is a good candidate for its own `Dataset` when it:

- Covers a distinct subject, program, or purpose
- Has its own audience, update schedule, owner, or access level
- Is useful on its own, without needing other tables to make sense

Tables that only make sense together, such as lookup or join tables, usually belong to one dataset. Describe the dataset once and list each table, export, or view as its own `Distribution`. If you publish the same kind of table on a schedule (for example, one per year), a `DatasetSeries` may fit better than separate unrelated datasets.

Avoid listing every internal table separately. It makes your catalog harder to search and harder to keep current.

*DA, last edited 2026-11-05*
