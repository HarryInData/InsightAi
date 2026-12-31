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

## Suggested implementation sequence

1. Define supported file formats, size limits, and dataset schema.
2. Build deterministic profiling and data-quality checks.
3. Add a small, testable descriptive-statistics layer.
4. Build report and dashboard views on top of those results.
5. Add optional AI-generated narratives with source-grounded outputs and evaluation tests.

## Development

The repository is at an early stage. Contributions should include tests for data parsing, profiling, and calculations as those components are introduced. Document any assumptions or limitations alongside new features.
