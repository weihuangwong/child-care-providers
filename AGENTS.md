---
Title: Instructions for AI Coding Agents
Author: Weihuang Wong
Date: 2026-10-17
---

Read [README.md](README.md) first for the project's purpose, source data,
repository layout, and how the output is used.

# Task

Harmonize the child care provider CSVs in `data/raw/` into a single harmonized CSV.

Every record in every source file must appear in the harmonized CSV
exactly once. Do not filter, deduplicate, or drop records, including
closed or out-of-scope providers; represent their status in the
columns instead.

# Requirements

1. **One harmonized CSV** at `output/harmonized/providers_harmonized.csv`.
   Its columns are the provenance columns, then the core columns, then any
   extension columns, each group in schema order.

2. **Target schema.** The schema has two parts:
   - `docs/schema/target_schema_core.yaml` is provided and **read-only**. Do not edit,
     rename, reorder, or delete anything in it. Follow its `conventions:`
     block, which defines null semantics.
   - `output/schema/extension_schema.yaml` is yours to write, in the same
     format as the core. Add harmonized columns for concepts you find in the
     data that appear in more than one source and that an analyst would
     plausibly want. Do not duplicate or subdivide core columns. Give each
     extension column a `rationale:` field saying what you observed in the
     data. Creating this file is optional, but if you add no columns, say why
     in the log.

3. **Per-source mappings**, written by you directly after inspecting the
   data: `output/mappings/{source_id}_mapping.yaml`, one per source file,
   stating how every core and extension column is derived from that source.
   If a source doesn't carry a concept, mark it as not collected rather than
   omitting it.

   Write YAML for humans first: keep it flat, and explain your reasoning in
   `notes:` fields.

4. **Source-agnostic, YAML-driven code.** Programs in `code/` read the YAML
   and data and produce output. They must contain no source-specific column
   names, values, or file names; that knowledge belongs in YAML. Programs
   never write YAML. Be aware that humans will review and may edit YAML.

5. **One-command rebuild.** Provide `code/run_all.sh`, which regenerates all
   outputs from the YAML and raw data in one command. Editing any mapping or
   extension YAML file and re-running must propagate the change with no code
   changes.

# Environment

- Use R.
- Programs take inputs and outputs as command-line arguments. No hard-coded
  paths.
- Never modify files in `data/raw/` or `docs/schema/`.
- Keep a short session log in `logs/{YYYY-MM-DD}_{topic}.md`.
