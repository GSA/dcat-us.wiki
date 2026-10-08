## Is accrualPeriodicity case-sensitive, and will other casings (e.g. "Monthly") be accepted?

Yes, it's case-sensitive, and that isn't expected to change. `monthly` validates, `Monthly` or `mONthly` do not.

This is intentional, not an oversight. DCAT-US 3.0 is owned by OMB, and `accrualPeriodicity` is an exact-match enum across all three of its supported vocabularies (ISO 19115, ISO 8601, Dublin Core — see [Can accrualPeriodicity mix ISO 8601, ISO 19115, and Dublin Core vocabularies?](FAQ-‐-Can-accrualPeriodicity-mix-ISO-8601,-ISO-19115,-and-Dublin-Core-vocabularies)). Keeping the vocabulary strict and exact-match is what keeps the standard usable by every tool that consumes it, not just data.gov's own harvester, so we don't accept any case variant here.

If your source emits Title Case or free text today (`Monthly`, `Annual`, `Semiannual`, `Triennial`), check both enum lists before reaching for the ISO 8601 interval form — several of these already have a valid lowercase Dublin Core term:

- `Monthly` → `monthly`
- `Annual` → `annual` (Dublin Core) or `annually` (ISO 19115)
- `Semiannual` → `semiannual` (Dublin Core)
- `Triennial` → `triennial` (Dublin Core)

Only fall back to an ISO 8601 interval (e.g. `R/P5Y` for a 5-year cadence) when there's no matching word in either enum.

References:
- [Dataset schema (accrualPeriodicity)](https://resources.data.gov/standards/catalog/dcat-us-3/dataset/)

*DA, last edited 2026-10-08*
