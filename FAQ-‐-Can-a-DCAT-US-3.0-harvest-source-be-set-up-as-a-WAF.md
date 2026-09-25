## Can a DCAT-US 3.0 harvest source be set up as a WAF, or does the URL need to point directly at the .json file?

No, and it needs to point directly at the .json file, full path included.

Web Accessible Folder (WAF) is a source type for harvesting a folder of individual records, like a directory of ISO XML files, where the harvester crawls the folder and picks up each file. DCAT-US 3.0 doesn't work that way: every DCAT-US 3.0 JSON file is already a self-contained catalog containing all of that agency's datasets, so there's no folder for a WAF-style crawl to pick through, and no partial listing to resolve. The harvest source URL has to resolve directly to that one JSON file.

Set up a DCAT-US 3.0 harvest source as a **Document** source instead, with the source URL pointing at the file itself.

One thing that doesn't change: where the file is physically hosted doesn't matter. If your DCAT-US 3.0 JSON file happens to live inside a folder that's otherwise set up as a WAF for other formats (say, alongside your ISO XML files), that's fine, the harvester doesn't care how the file is made publicly accessible, only that it is. What matters is that the harvest source itself is configured as Document, pointing at that specific file, not as WAF pointing at the folder.

If you have several DCAT-US 3.0 JSON files (say, one per program area), you have two options:

- Combine them into a single catalog JSON file and harvest that one file, or
- Set each one up as its own separate harvest source, each pointing at its own file.

Both are easy to do; which one makes sense depends on how your agency organizes its data internally.

If you're switching an existing source from WAF to Document (for example, migrating from an ISO-based WAF harvest to a DCAT-US 3.0 JSON file), test the change carefully. Changing both the source type and the URL at the same time can have unexpected effects on the existing harvest source record, so it's worth confirming with the harvester team before flipping the switch on a production source.

*DA, last edited 2026-09-26*
