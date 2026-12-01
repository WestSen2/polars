# Polars Data Processing

A standalone Kimi skill-only plugin for local CSV, Parquet, JSON, Arrow, eager and lazy DataFrame workflows, streaming execution, and pandas migration.

## Contents

- `skills/polars/SKILL.md`: task routing, workflows, validation guidance, and scientific caveats.
- `skills/polars/references/`: core concepts, operations, I/O, transformations, performance, pandas migration, and review evidence.
- `LICENSE`: the complete K-Dense MIT license for the ported skill content.
- `ATTRIBUTION.md`: exact source commit and the separate Polars license notice.

## Dependencies

- Python 3.10 or newer.
- The reviewed workflows target Polars 1.44.2.
- Optional integrations are needed only for their corresponding features: Excel, database connectors, fsspec/cloud storage, pandas, NumPy, PyArrow, or GPU support.

The plugin does not install packages or change the user's Python environment. Provision dependencies manually in the project environment and pin the full environment when reproducibility matters. Core local workflows need no network access; cloud, database, BigQuery, and GPU examples require explicit user configuration.

## Install the skill

Copy only the `skills/polars/` directory into one of these locations:

- Kimi Code user skills: `~/.kimi-code/skills/polars/` under `~/.kimi-code/skills/`.
- Portable user skills: `~/.agents/skills/polars/` under `~/.agents/skills/`.
- Project skills: `.kimi-code/skills/polars/` or `.agents/skills/polars/` in the project.

After installation, ask Kimi to process or migrate data in natural language, or invoke the skill explicitly with `/skill:polars`.

There are no bundled executable helpers. Load reference files relative to `skills/polars/SKILL.md`; no `${KIMI_SKILL_DIR}` setup is needed for the references.

## Usage boundaries

Prefer lazy scans and query inspection for large data, use streaming or sinks when appropriate, and compare results against the original workflow. The returned eager DataFrame must still fit in memory. Preserve identifiers, units, time zones, null semantics, and provenance. Optional remote services are never configured automatically.

See `ATTRIBUTION.md` for K-Dense and Polars licensing distinctions.
