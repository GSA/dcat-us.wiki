## Why doesn't my organization show up in the data.gov organization filter?

The organization filter and the organization list on catalog.data.gov only include organizations that have at least one dataset in the catalog. An organization with no datasets is left out of both. Its own page still loads, but it shows 0 datasets.

The usual causes are:

- Every record in the organization's harvest sources fails validation, so none of them are added to the catalog.
- The harvest source hasn't run yet, or its last run found no records.
- The source file is empty or can't be reached.

To check, find your organization's harvest sources at https://harvest.data.gov and open the most recent job for each one. If records are listed as errored, the job page shows each error and the field that caused it. See the [harvest error FAQ](https://resources.data.gov/resources/harvester-faq-overview/) for common fixes.

Once a harvest adds at least one dataset, the organization appears in the filter and the list. You can then find it by its name, its slug, or any of its aliases. Changes to aliases show up right away and don't need a new harvest.

*DA, last edited 2026-11-05*
