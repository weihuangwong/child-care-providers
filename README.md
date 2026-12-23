# child-care-providers

This project harmonizes state child care provider listings into a single CSV.
The harmonized file is a compiled listing of providers that will eventually
become a sampling frame for a survey of center-based and home-based providers.

AI coding agents working in this repo must also follow [AGENTS.md](AGENTS.md).

# Source data

Each file in `data/raw/` is one **source**. Its **source ID** is the filename
without extension. A state may have more than one source.

| Source ID | State |
|---|---|
| `providers-centers_CA` | California (centers) |
| `providers-FCCH_CA` | California (family child care homes) |
| `providers_ID` | Idaho |
| `providers_NH` | New Hampshire |
| `providers_VT` | Vermont |
| `providers_WA` | Washington |

# Repository layout

Paths under `code/`, `output/`, and `logs/` exist only once the pipeline has
been built.

| Path | Contents |
|---|---|
| `data/raw/` | Source CSVs. Read-only. |
| `docs/schema/target_schema_core.yaml` | Core target schema: column definitions, allowed values, and null conventions. Read-only. |
| `output/schema/extension_schema.yaml` | Optional additional harmonized columns, each with a rationale. |
| `output/mappings/{source_id}_mapping.yaml` | How each harmonized column is derived from one source. |
| `output/harmonized/providers_harmonized.csv` | The harmonized CSV. |
| `code/` | R programs that build the outputs from the YAML and raw data. |
| `logs/` | Short session logs, named `{YYYY-MM-DD}_{topic}.md`. |

# Using the harmonized CSV

- **It is not a ready-to-use sampling frame.** Every record in every source
  appears exactly once. Nothing is filtered or deduplicated, so the file
  includes closed and out-of-scope providers. Use columns such as
  `operating_status` and `provider_type` to select records.
- **Column order** is provenance columns, then core columns, then any extension
  columns.
- **Tracing a record.** `source_id` and `source_row_number` identify the raw
  file and row (1-based, excluding the header) that a record came from.
- **Missing values.** In categorical columns, `NA` means the source does not
  report the concept, while `unknown` means it does but the value is missing,
  blank, or ambiguous for that record. In character and integer columns, `NA`
  covers both cases; check the source's mapping YAML to tell them apart.
- **Text is as published**, apart from trimmed whitespace, unless a column's
  notes say otherwise. For example, phone numbers are not normalized.

The core schema is the authority on column definitions and conventions.

# Reproducing and changing the output

The pipeline requires R. To regenerate all outputs from the YAML and raw data:

```sh
bash code/run_all.sh
```

To change how a source is harmonized, edit its mapping YAML and re-run. To
change the extension columns, edit the extension schema and the affected
mappings, then re-run. Neither should require code changes. Do not edit the
harmonized CSV by hand, because re-running overwrites it.
