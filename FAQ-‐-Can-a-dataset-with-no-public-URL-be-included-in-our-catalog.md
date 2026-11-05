## Can a dataset with no public URL be included in our catalog?

Yes. Your catalog should cover your agency's data assets, not only the ones that can be downloaded. Records without a public link are harvested and shown on Data.gov like any other record.

For these records:

- Use `accessRights` to say the data is restricted or not public, and why. See [the difference between accessRestriction, useRestriction, and accessRights](FAQ-‐-Difference-between-accessRestriction,-useRestriction,-and-accessRights) for the structured options.
- Leave out `distribution` if there's no way to get the data. It's optional.
- If people can request access, add a distribution with `accessURL` pointing to the request form or instructions.
- Don't link to internal systems.
- Keep `contactPoint` current and monitored. It may be the only way someone can ask about the data.

*DA, last edited 2026-11-05*
