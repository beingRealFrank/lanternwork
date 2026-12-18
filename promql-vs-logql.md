# PromQL vs LogQL: how the two query languages map

Sources: the [Prometheus querying docs](https://prometheus.io/docs/prometheus/latest/querying/basics/) and the [Grafana Loki LogQL docs](https://grafana.com/docs/loki/latest/query/). Metric and label names are examples. See also [PromQL recipes](promql-recipes) and [PromQL functions](promql-functions).

LogQL was designed to feel like PromQL: label selectors in braces, range vectors in brackets, and the same aggregation operators. The difference is where the data comes from. PromQL queries numeric time series. LogQL queries log lines, and can turn them into numbers.

| Idea | PromQL | LogQL |
|---|---|---|
| Select by labels | `http_requests_total{job="api"}` | `{job="api"}` (returns log lines) |
| Regex label match | `{job=~"api.*"}` | `{job=~"api.*"}` |
| Filter content | n/a (values only) | `{job="api"} \|= "timeout"` (contains), `!=` (not), `\|~` (regex) |
| Per-second rate | `rate(http_requests_total[5m])` | `rate({job="api"}[5m])` (lines per second) |
| Count over time | `increase(http_requests_total[1h])` | `count_over_time({job="api"}[1h])` |
| Sum by label | `sum by (status) (rate(m[5m]))` | `sum by (status) (rate({job="api"} \| json [5m]))` |
| Extract fields | n/a | `\| json`, `\| logfmt`, `\| pattern "<ip> <path>"` |
| Filter on field | label matcher | `\| status >= 500` after a parser stage |
| Numeric from logs | the sample value | `unwrap duration` with `avg_over_time`, `quantile_over_time` |

## Practical differences

- In LogQL a selector alone returns lines; wrap it in a range function to get metrics you can graph or alert on.
- Line filters (`|=`, `|~`) run before parsers, so put them first; they are the cheapest way to narrow a query.
- Alerting rules in Loki's ruler use the same YAML group format as Prometheus rules, with LogQL in `expr`.

---

Writing Prometheus rule files in a JetBrains IDE? [Ruleglass](https://plugins.jetbrains.com/plugin/36121-ruleglass) adds highlighting, completion and function documentation, including inside rule files, all offline.
