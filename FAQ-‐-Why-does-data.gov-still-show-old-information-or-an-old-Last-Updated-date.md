## Why does data.gov still show old information, or an old "Last Updated" date?

data.gov shows what's in your agency's harvest source, as of the last harvest. A change only appears after it reaches that source.

Records usually take this path:

1. You edit the record in your agency's system (for example, U.S. Fish and Wildlife Service records start in ServCat).
2. Your agency or department publishes those records to its harvest source, the DCAT-US JSON file at a public URL. Some agencies rebuild this file on a schedule, not right away.
3. data.gov harvests the source, usually daily, and updates the catalog to match. See [does data.gov fully sync with my agency's DCAT source](FAQ-‐-Does-data.gov-fully-sync-with-my-agency's-DCAT-source).

If a change isn't showing, check your harvest source file first. Then find your source at https://harvest.data.gov and check when its last job ran and whether the record had errors.

### Where does "Last Updated" come from?

It's the dataset's `modified` value from your metadata. data.gov doesn't calculate it, and it isn't the harvest date. A dataset can be harvested every day and still show an old date if `modified` never changes.

- For DCAT-US sources, it's `modified` exactly as published.
- For ISO 19115 sources, it's the latest date in the resource citation, or the metadata date if there isn't one.
- If `modified` is missing, the date isn't shown.

Update `modified` when the data itself changes, not just the metadata.

*DA, last edited 2026-11-05*
