# InsightAI

InsightAI is a planned data-analysis platform for exploring large datasets and producing concise summaries, reports, and dashboards.

> **Project status:** Early-stage repository. The capabilities below describe the intended MVP; they are not claims that the features are already implemented.

## Product goal

Help analysts move from raw tabular data to an understandable view of the data without losing sight of data quality, assumptions, or the evidence behind a summary.

## Proposed MVP

1. **Dataset intake** — accept common tabular formats such as CSV and XLSX, with clear file-size and row-count limits.
2. **Data profiling** — report column types, missing values, duplicate rows, and basic distributions.
3. **Exploration** — support filtering and descriptive statistics before generating conclusions.
4. **Narrative summary** — produce a concise, evidence-linked summary that distinguishes observed facts from possible explanations.
5. **Report and dashboard output** — present key metrics and visualizations with the selected date range, filters, and dataset context visible.

## Reliability and privacy principles

- Validate uploaded files and resource limits before processing.
- Never silently discard rows or coerce invalid values without reporting the transformation.
- Treat dataset contents as untrusted input; do not execute formulas, macros, or embedded code.
- Keep generated findings traceable to the columns, filters, and calculations that support them.
- Avoid sending user data to external services unless that behaviour is explicit and configurable.

## Data-profiling output contract

Every profiling run should produce a reproducible snapshot with:

- **Dataset identity:** original filename, detected format, byte size, and a stable import identifier.
- **Shape:** input row and column counts, plus any rows excluded during parsing and the reason for each exclusion.
- **Missingness:** per-column missing-value count and percentage, using the parsed row count as the denominator.
- **Duplicates:** exact duplicate-row count, with the comparison scope stated explicitly.
- **Type inference:** inferred type, non-null parse-failure count, and the inference rule used for each column.
- **Provenance:** the profiling timestamp, application version, and any user-selected parsing options.

Profiling must be read-only: preserve the imported values and report proposed cleaning separately. Percentages should be calculated from counts rather than rounded intermediate values. Empty datasets and columns containing only missing values must return explicit, documented results instead of raising avoidable errors.

## Suggested implementation sequence

1. Define supported file formats, size limits, and dataset schema.
2. Build deterministic profiling and data-quality checks.
3. Add a small, testable descriptive-statistics layer.
4. Build report and dashboard views on top of those results.
5. Add optional AI-generated narratives with source-grounded outputs and evaluation tests.

## Development

The repository is at an early stage. Contributions should include tests for data parsing, profiling, and calculations as those components are introduced. Document any assumptions or limitations alongside new features.

## MVP acceptance criteria

The first profiling release is ready for review only when all of the following are true:

- Importing the same file with the same parsing options produces the same profile values.
- Empty files, header-only files, and columns containing only missing values return explicit results without an unhandled exception.
- Missing-value percentages use the parsed row count as the denominator; a zero-row dataset reports the percentage as not applicable.
- Duplicate counts state whether comparison uses all columns and count each duplicate row after its first occurrence.
- Type inference reports parse failures rather than silently changing or dropping source values.
- Profiling does not modify the imported dataset.
- File-size and row-count limits are checked before expensive processing, with actionable error messages when a limit is exceeded.
- Reports include the selected parsing options and profiling timestamp so results can be interpreted later.

These criteria are intended to guide implementation and tests; they do not imply that the functionality is already present.
