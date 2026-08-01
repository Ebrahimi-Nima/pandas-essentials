# Pandas Essentials — A Practical, Categorized Reference

15 Jupyter notebooks covering pandas from the ground up: `Series`/`DataFrame` fundamentals, indexing, multi-indexing, relational-style operations (merge/join/concat), function application, string/date/categorical data, duplicates, missing values, reshaping, and grouping/aggregation.

This isn't a beginner tutorial — it's a categorized, code-first reference for people who already know pandas basics and want a quick, hands-on refresher on the practical commands, plus the gotchas around them (deprecated APIs, dtype pitfalls, operator precedence, etc.).

Every notebook runs top to bottom without errors on a current pandas version (2.x), and includes its outputs so you can read through without re-running anything.

## Notebooks

| # | Notebook | Covers |
|---|----------|--------|
| 00 | [Pandas Series](00-Pandas-Series.ipynb) | Creating, indexing, arithmetic, sorting, dtype conversion, missing values, string/apply methods |
| 01 | [Pandas DataFrames](01-Pandas-DataFrames.ipynb) | Construction from many data shapes, attributes, `.loc`/`.iloc`, aggregation, missing values, groupby, merge/concat |
| 02 | [Basic Indexing](02-Basic-Indexing.ipynb) | Label/position/boolean indexing, modifying values, negative indexing, sampling |
| 03 | [More on Indexing](03-More-On-Indexing.ipynb) | `isin`, `query()`, `where`/`mask`, lambda indexing, `select_dtypes`, `filter()`, `between()` |
| 04 | [Multi-Indexing](04-Multi-Indexing.ipynb) | MultiIndex construction, `.xs()`, `IndexSlice`, sorting, `stack`/`unstack`, level renaming, `pivot_table` |
| 05 | [Database Fundamentals](05-Database-Fundamentals.ipynb) | Treating tables relationally: keys, all join types, `.join()`, `concat`, set-style differences |
| 05 | [Database Practice](05-Database-Practice.ipynb) | A larger practice dataset: filtering, sorting, ranking, groupby, multi-table joins, self-joins |
| 06 | [Applying Functions](06-Applying-Functions-to-Series-and-DataFrames.ipynb) | `apply`, `map`, `transform`, `agg`, `pipe`, and vectorized alternatives with performance comparisons |
| 07 | [String Manipulation](07-String-Manipulation.ipynb) | The full `.str` accessor: case, search, split, regex extraction, padding, encoding |
| 08 | [Date and Time](08-Date-Time.ipynb) | `Timestamp`, parsing, `date_range`, `.dt` accessor, time zones, resampling, rolling windows, `Period`, `Timedelta` |
| 09 | [Categorical Data](09-Categorical-Data.ipynb) | `category` dtype, ordering, memory savings, binning (`cut`/`qcut`), one-hot/target encoding |
| 10 | [Handling Duplicates](10-Handling-Duplicates.ipynb) | Detecting/removing duplicate rows and index labels, conflict resolution strategies |
| 11 | [Handling Missing Values](11-Handling-Missing-Values.ipynb) | Detection, `dropna`/`fillna`, interpolation, group-wise filling, `missingno`, scikit-learn imputers |
| 12 | [Reshaping Data](12-Reshaping-Data.ipynb) | `pivot`, `pivot_table`, `melt`, `stack`/`unstack`, `crosstab`, `wide_to_long` |
| 13 | [Grouping and Aggregating](13-Grouping-Aggregating.ipynb) | GroupBy fundamentals, `agg`/`transform`/`filter`/`apply`, multi-level grouping, time-based grouping |

## Coverage — how complete is this?

Strong, practically-complete coverage of **core pandas mechanics**: both data structures, every major indexing style, relational-style combining, the four big "accessor" domains (string/datetime/categorical/apply), and the two most common data-cleaning tasks (duplicates, missing values), plus reshaping and grouping.

**Not covered here** (worth knowing exist, but out of scope for this set):
- File I/O beyond a couple of inline CSV snippets — no dedicated notebook for `read_excel`, `read_sql`, `read_json`, `read_parquet`, chunked reading, etc.
- Visualization (`.plot()` / pandas-matplotlib integration)
- `.ewm()` (exponentially weighted windows) — only `rolling`/`expanding` are covered
- Sparse data structures, `pandas.options` / global configuration, method-chaining style guides
- Performance/memory internals beyond the scattered tips already included (e.g. `category` dtype, vectorization)

If you want this to read as a complete pandas reference rather than "core mechanics," an I/O notebook and a visualization notebook would be the two highest-value additions.

## Requirements

```bash
pip install -r requirements.txt
```

## How to use this repo

Each notebook can be run top to bottom, or used as a reference — jump to a section header for the topic you need. Cell outputs are included so you can read through without re-running anything.
