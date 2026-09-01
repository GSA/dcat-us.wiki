## Can a harvest source mix ISO 8601, ISO 19115, and Dublin Core vocabulary values in accrualPeriodicity?

Yes, mixing is fine. `accrualPeriodicity` accepts three vocabularies, chosen per dataset, not per feed:

- **ISO 8601 repeating interval**: `R/P1Y`, `R/P3M`, `R/P1W`
- **ISO 19115 code**: `annually`, `quarterly`, `weekly`
- **Dublin Core term**: `semiannual`, `bimonthly`, `irregular`

For frequencies like 8x/year, you likely don't need to switch vocabularies at all — ISO 8601 allows decimals: `R/P1.5M` means every 1.5 months, which is 8 times a year.

References:
- [Dataset schema (accrualPeriodicity)](https://resources.data.gov/standards/catalog/dcat-us-3/dataset/)
- [ISO 19115](https://www.iso.org/obp/ui/#iso:std:iso:19115:-1:ed-1:v1:en)
- [Dublin Core frequency vocabulary](https://www.dublincore.org/specifications/dublin-core/collection-description/frequency/#vocabulary-terms)

*DA, last edited 2026-09-01*
