# Testing Prometheus alert rules with promtool

Source of truth: the Prometheus docs on [unit testing for rules](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/) and [recording rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/). Metric and alert names below are examples. See also [PromQL recipes](promql-recipes) and [PromQL vs LogQL](promql-vs-logql).

`promtool` ships with Prometheus. Two commands cover most rule work.

## 1. Check syntax

```sh
promtool check rules alerts.yml
```

This parses the file, validates every `expr`, and prints the number of rules found. Run it in CI so a typo never reaches production.

## 2. Unit test the rules

Given `alerts.yml`:

```yaml
groups:
  - name: example
    rules:
      - alert: HighErrorRate
        expr: sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m])) > 0.05
        for: 10m
        labels:
          severity: page
        annotations:
          summary: "More than 5% of requests are failing"
```

write `alerts_test.yml`:

```yaml
rule_files:
  - alerts.yml
evaluation_interval: 1m
tests:
  - interval: 1m
    input_series:
      - series: 'http_requests_total{status="200"}'
        values: '0+100x30'
      - series: 'http_requests_total{status="500"}'
        values: '0+20x30'
    alert_rule_test:
      - eval_time: 5m
        alertname: HighErrorRate
        exp_alerts: []
      - eval_time: 20m
        alertname: HighErrorRate
        exp_alerts:
          - exp_labels:
              severity: page
            exp_annotations:
              summary: "More than 5% of requests are failing"
```

Run it:

```sh
promtool test rules alerts_test.yml
```

## Reading the series notation

- `0+100x30` starts at 0, adds 100 each interval, for 30 steps after the first sample.
- `1 1 1 _ _ 1` lists values; `_` is a missing sample (a gap) and `stale` marks staleness.
- `a+bxn` and `a-bxn` give rising and falling counters; a plain `5x10` repeats a constant.

## Tips

- Test the `for:` clause by evaluating before and after the duration has passed, as above (5m: not yet firing, 20m: firing).
- `exp_labels` must match the full label set the alert ends up with, including labels from the expression's result.
- You can test recording rules with `promql_expr_test` entries (`expr`, `eval_time`, `exp_samples`).

---

Writing Prometheus rule files in a JetBrains IDE? [Ruleglass](https://plugins.jetbrains.com/plugin/36121-ruleglass) adds highlighting, completion and function documentation, including inside rule files, all offline.
