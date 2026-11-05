## How do I run the harvester validation script on my own machine?

> **Check the README first.** These steps can fall out of date as the harvester changes. Always confirm them against the script's README in the harvester repo: [scripts/validate_catalog/README.md](https://github.com/GSA/datagov-harvester/blob/main/scripts/validate_catalog/README.md).

The harvester repo includes a script that runs the same validation code as harvest.data.gov, with no file size limit. Use it for catalogs too large for the [online validator](https://harvest.data.gov/validate/), or to check many catalogs in a row.

### What you need

- Git
- Python 3.14
- [Poetry](https://python-poetry.org/docs/#installation), the Python dependency manager

### One-time setup

```bash
git clone --recurse-submodules https://github.com/GSA/datagov-harvester.git
cd datagov-harvester
poetry install
```

`--recurse-submodules` downloads the DCAT-US 3.0 schemas. If you already cloned without it, run:

```bash
git submodule update --init _external/dcat-us
```

### Validate a catalog

```bash
poetry run python scripts/validate_catalog/validate_catalog.py <catalog URL>
```

This validates against DCAT-US 3.0 by default. For DCAT-US 1.1, add `--schema "dcatus1.1: federal dataset"` or `--schema "dcatus1.1: non-federal dataset"`.

### Reading the results

The script prints the number of datasets and errors, then one line per error:

```
dataset count: 531
total validation errors: 21
<dataset identifier> :: <error message>
```

Each message points to the field that failed, for example `$.dataset[0], 'contactPoint' is a required property`. The script exits with `0` when there are no errors and `1` when there are, which is useful in scripts.

To save the error list to a file instead of printing it, add `-o errors.txt`. The counts still print, and the file is overwritten on each run.

### Validating a file on your computer

The script only accepts URLs. To check a local file, serve its folder in a second terminal:

```bash
cd /path/to/folder/with/your/catalog
python3 -m http.server 8000
```

Then validate it from the `datagov-harvester` folder:

```bash
poetry run python scripts/validate_catalog/validate_catalog.py http://localhost:8000/catalog.json
```

Press `Ctrl+C` in the second terminal when you're done.

### Keeping it current

The validation rules change over time. Before validating, update to the latest version:

```bash
git pull
git submodule update --init _external/dcat-us
poetry install
```

*DA, last edited 2026-11-05*
