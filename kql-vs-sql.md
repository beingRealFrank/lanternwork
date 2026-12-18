# KQL vs SQL: a translation cheat sheet

Source of truth: the Microsoft [SQL to Kusto cheat sheet](https://learn.microsoft.com/kusto/query/sql-cheat-sheet) and the [KQL documentation](https://learn.microsoft.com/kusto/query/). Table and column names are examples; substitute your own. See also [KQL recipes](kql-recipes) and [KQL operators](kql-operators).

The main difference: SQL is declarative with a fixed clause order (`SELECT ... FROM ... WHERE ...`). KQL reads top to bottom as a pipeline: start with a table, then pipe it through operators with `|`.

| Task | SQL | KQL |
|---|---|---|
| Pick rows | `SELECT * FROM Events WHERE Level = 'Error'` | `Events \| where Level == "Error"` |
| Pick columns | `SELECT Name, Level FROM Events` | `Events \| project Name, Level` |
| Add a column | `SELECT *, Duration/1000 AS Secs FROM Events` | `Events \| extend Secs = Duration / 1000` |
| Limit rows | `SELECT TOP 10 * FROM Events` | `Events \| take 10` |
| Sort | `ORDER BY Timestamp DESC` | `\| sort by Timestamp desc` |
| Count | `SELECT COUNT(*) FROM Events` | `Events \| count` |
| Distinct | `SELECT DISTINCT Level FROM Events` | `Events \| distinct Level` |
| Group | `SELECT Level, COUNT(*) FROM Events GROUP BY Level` | `Events \| summarize count() by Level` |
| Having | `... GROUP BY Level HAVING COUNT(*) > 5` | `\| summarize n = count() by Level \| where n > 5` |
| Join | `FROM A JOIN B ON A.Id = B.Id` | `A \| join kind=inner B on Id` |
| Union | `SELECT ... UNION ALL SELECT ...` | `union A, B` |
| Contains text | `WHERE Msg LIKE '%timeout%'` | `\| where Msg contains "timeout"` |
| Time window | `WHERE Ts > NOW() - INTERVAL '1 day'` | `\| where Ts > ago(1d)` |
| Time buckets | `GROUP BY DATE_TRUNC('hour', Ts)` | `\| summarize count() by bin(Ts, 1h)` |

## Things that trip people up

- Equality is `==`, and strings usually use double quotes.
- `where` goes anywhere in the pipeline, and filtering early is cheaper.
- `summarize` replaces both aggregate functions and `GROUP BY`; the `by` part is optional.
- `join` defaults to `innerunique`, which de-duplicates the left side first. Use `kind=inner` for SQL-style behaviour.
- Comparison with `contains` is case-insensitive; `contains_cs` is case-sensitive.

---

Editing KQL in a JetBrains IDE? [Tabular Pipes](https://plugins.jetbrains.com/plugin/36123-tabular-pipes) adds highlighting, completion with short documentation, and a formatter that puts each pipe stage on its own line, all offline.
