## Does the harvest source URL need to point directly at the .json file, or can it point to a folder?

It needs to point directly at the .json file. Include the full path, including the filename, in the harvest source URL.

This is different from a WAF source, where the URL points at a folder and the harvester crawls everything inside it. A DCAT-US 3.0 JSON file is a self-contained catalog on its own, not a directory listing, so there's no folder to crawl. The harvest source URL has to resolve directly to that one JSON file.

If you have several DCAT-US 3.0 JSON files (say, one per program area), you have two options:

- Combine them into a single catalog JSON file and harvest that one file, or
- Set each one up as its own separate harvest source, each pointing at its own file.

Both are easy to do; which one makes sense depends on how your agency organizes its data internally.

See also [Can a DCAT-US 3.0 harvest source be set up as a WAF?](FAQ-‐-Can-a-DCAT-US-3.0-harvest-source-be-set-up-as-a-WAF) for why WAF-style folder harvesting doesn't apply to DCAT-US 3.0.

*DA, last edited 2026-09-26*
