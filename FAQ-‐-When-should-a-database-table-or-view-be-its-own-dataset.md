## When should a database table or view be its own dataset?

There's no single federal rule for this. Your agency decides how to group its data assets. A useful test is to list data at the level a user would look for it and use it.

A table or view is a good candidate for its own `Dataset` when it:

- Covers a distinct subject, program, or purpose
- Has its own audience, update schedule, owner, or access level
- Is useful on its own, without needing other tables to make sense

### Join lookup tables before you publish

Database and system owners should join lookup and reference tables into the data when they export it, so users get the information in one place. A record that says `status_cd = 3` or `office_id = 1147` isn't useful to someone who doesn't also have the lookup table and knows how to join it.

Splitting data across tables makes sense inside a database, where it saves storage and keeps values consistent. It doesn't help an end user. Publish the joined result, with readable values, as the dataset. If you also offer other formats or views of the same data, list each one as its own `Distribution`.

If you publish the same kind of table on a schedule (for example, one per year), a `DatasetSeries` may fit better than separate unrelated datasets.

Don't list every internal table separately. It makes your catalog harder to search and harder to keep current.

*DA, last edited 2026-11-05*
