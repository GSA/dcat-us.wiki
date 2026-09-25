## For an optional field with no value, does the harvester require null, or is an empty string/array fine too?

Empty string, empty array, `null`, and omitting the field entirely are all treated the same. There's no requirement to use `null` specifically.

For optional fields, the DCAT-US 3.0 schema types them as null-inclusive, for example `"type": ["null", "string"]` or `"type": ["null", "array"]`, with no `minLength`/`minItems` on the field itself. The harvester validates the raw JSON you submit with no preprocessing step that rewrites `""` or `[]` into `null` (or the other way around), so whichever one you emit for a field with no value, the validation result is the same.

One caveat: this is about the field itself being empty, not what's inside an array. A field like `keyword` accepts an empty array `[]` just fine, but an empty string *inside* that array, like `["", "climate"]`, will fail, since individual keywords can't be blank. So the rule is "the field can be empty," not "everything inside it can be empty too."

*DA, last edited 2026-09-26*
