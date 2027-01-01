# InsightAI

an Platform that can analyse huge number of data and give a summary report and dashboard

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
