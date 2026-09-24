## How do keywords, themes, and temporal metadata affect catalog search filtering?

### Keywords

Keywords are the tags you put on your dataset (in the `keyword` field), and they show up as one of the filters on catalog.data.gov's search page. There's no controlled vocabulary. You can put whatever you want on a dataset, and data.gov isn't planning to introduce a fixed list or required set of keyword values. The one hard limit is that a dataset can't have more than 1,000 keywords.

A few practical notes from office hours:

- Keywords are the main lever agencies have for grouping their own datasets in a way the catalog UI understands. If your agency has many sub-organizations, there's no separate "sub-org" filter, so one common workaround is to pick a keyword unique to your group (e.g. your program or sub-org name) and put it on all your datasets. That gives you a de facto filtered list on catalog, even though the catalog itself doesn't organize by sub-org.
- Good keywords are the terms someone searching would actually type, especially industry shorthand or acronyms that a specialist would know but a general user might not. That's what feeds the search auto-suggestions.
- Don't stuff a dataset with irrelevant keywords to try to make it show up in more searches. It doesn't help discovery and makes the keyword filter list noisier for everyone.
- Whether keywords are normalized to lowercase behind the scenes came up and wasn't fully resolved on the call. Don't assume case is normalized; treat keyword matching as case-sensitive until confirmed otherwise.

### Themes

Themes are a separate, more structured category field (distinct from free-text keywords). Theme filtering already works through the catalog's API, but there's no theme filter in the catalog search UI yet. It's planned but not live as of this writing, and the team is still deciding how many filters to expose in the UI overall so the search page doesn't get overwhelming.

### Temporal (date) filtering

Filtering by date range is currently limited on catalog.data.gov, and the underlying cause is how DCAT-US 1.1 represents "when is this dataset relevant for." That information is spread across several different fields, for example the date a record was first harvested, the date it was last updated, and the date(s) actually recorded in the dataset's own metadata, and it isn't captured consistently across agencies. That inconsistency makes it hard to build a reliable date-range filter on top of it today. Better temporal filtering is a feature people want (it came up unprompted from multiple attendees), but no delivery timeline has been committed.

*DA, last edited 2026-09-24*
