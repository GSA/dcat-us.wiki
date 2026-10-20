## Does the dataseries @id need to resolve to a live webpage?

No. The dataseries `@id` is required to be a full IRI, but an IRI's only job is to uniquely identify the thing it names, not to be clickable or resolve to anything. "Resolvable" and "unique" are separate properties, and only uniqueness is required.

A resolvable URL happens to satisfy that uniqueness requirement, which is why it's a common choice, but it isn't the only one. Identifier schemes like [DOIs](https://www.usgs.gov/data-management/digital-object-identifiers) (Digital Object Identifiers, not to be confused with the Department of the Interior) are unique without being URLs at all.

So agencies don't need to stand up a dedicated webpage for every dataseries. An `@id` formatted as an HTTPS IRI that doesn't actually resolve is valid; SSA has shipped dataseries `@id`s that don't resolve, with no issues.

*DA, last edited 2026-10-20*
