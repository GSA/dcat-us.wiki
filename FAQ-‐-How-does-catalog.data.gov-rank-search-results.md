## How does catalog.data.gov rank search results?

When you search catalog.data.gov and sort by relevance (the default), each dataset gets a relevance score for how well its metadata matches your search words, and results are listed from the highest score to the lowest.

### Which fields are searched

| Field | DCAT-US field | Weight |
|---|---|---|
| Title | `title` | 5 |
| Description | `description` | 3 |
| Publisher | `publisher` | 3 |
| Keywords | `keyword` | 2 |
| Distribution titles | `distribution[].title` | 2 |
| Theme | `theme` | 1 |
| Identifier | `identifier` | 1 |
| Access level | `accessLevel` | 1 |

### How the score works

- **Every search word has to match.** For a search like `baby names`, a field only counts if it contains both "baby" and "names".
- **Each matching field adds to the score.** A dataset that matches in its title, description and keywords scores higher than one that matches only in its title.
- **Shorter fields count more per match.** The same words in a short title are worth more than in a long one, because they make up more of the field.
- **Rare words count more than common ones.** A search word that appears in only a few datasets counts more than one that appears in thousands.
- **Quoted phrases must match exactly.** `"baby names"` in quotes only matches fields where those words appear next to each other, in that order. The same weights apply.
- **OR finds either term.** `births OR deaths` matches datasets that contain either word.
- **Popularity only breaks ties.** How often a dataset is viewed doesn't change its relevance score. It's only used to order datasets whose scores are exactly the same.

### Where this lives in the code

The ranking is defined in [`app/search/queries/registry.py`](https://github.com/GSA/datagov-catalog/blob/main/app/search/queries/registry.py) in the datagov-catalog repository. The field weights are in `build_multi_match_query` and `build_phrase_query`, and the tie-breaking order is in the default sort near the bottom of the file.

This is a permalink to the code as of when this FAQ was written: [registry.py, lines 158 to 211](https://github.com/GSA/datagov-catalog/blob/7552c052cd436cec1c66166c001e70aee253b677/app/search/queries/registry.py#L158-L211). The ranking may have changed since then, so check the [latest version of the file](https://github.com/GSA/datagov-catalog/blob/main/app/search/queries/registry.py) for current details.

### What publishers can do

- Put the words people would search for in the `title`, and keep it short.
- Repeat the main subject words in the `description`, in plain language.
- Use `keyword` values people actually search for. Long lists of years or codes make each keyword count for less.
- Give each distribution a `title`. Distribution titles are searched too, and untitled distributions add nothing.

### Example: searching for "baby names"

On December 4, 2026, a search for `baby names` listed California's "Most Popular Baby Names" (score 229.9) above the Social Security Administration's "Baby Names from Social Security Card Applications - National Data" (score 106.3). The SSA dataset is viewed far more often, but popularity only breaks ties, so it didn't change the order.

The difference came from which fields matched both "baby" and "names":

| Field (weight) | California | SSA National Data |
|---|---|---|
| Title (5) | Matches. Short title, 4 words. | Matches. Longer title, 10 words, so each match counts for less. |
| Description (3) | Matches: "top 25 baby names by sex" | No match. Mentions "name" but never "baby". |
| Keywords (2) | Matches: "baby names" among 12 keywords | Matches: "Baby Names" among 29 keywords, most of them years |
| Distribution titles (2) | Matches: "1960-2024 Top 25 Baby Names by Sex by Year", "Data Dictionary - Baby Names" | No match. Its distributions have no titles. |
| **Score** | **229.9** | **106.3** |

California matched in four fields, three of them short. SSA matched in two, with a long title and a long keyword list. Adding "baby names" to the SSA description and titling its distributions would add two more matching fields to its score.

Scores change as datasets are updated, so the same search today may show different numbers.

*DA, last edited 2026-12-04*
