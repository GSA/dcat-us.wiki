## Can a file that's generated on demand be listed as a dataset?

Yes. A dataset is defined by the data it contains, not by whether a file already sits on a server. A report, export, or API response that your system builds when someone asks for it can be listed like any other dataset.

Describe how to get it with a `Distribution`:

- Use `accessURL` for the page, query tool, or form that produces the data. Save `downloadURL` for direct links to a file that already exists.
- If the data comes from an API, describe the API as a `DataService` (with its `endpointURL` and, ideally, an `endpointDescription` such as an OpenAPI document) and link it from the distribution's `accessService`.
- Set `mediaType` or `format` to what the user gets back, for example `text/csv`.

Set `modified` to when the underlying data last changed, not when a file was last generated. A file built on every request would otherwise look like it changes constantly.

*DA, last edited 2026-11-05*
