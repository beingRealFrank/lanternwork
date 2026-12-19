# Lanternwork

Small, focused plugins for JetBrains IDEs, for languages and tools the IDEs don't cover yet.

| Plugin | What it does | Issues |
|---|---|---|
| [Taintline](https://plugins.jetbrains.com/plugin/36120-taintline) | Editing support for CodeQL query files (`.ql`, `.qll`, `.dbscheme`) | [taintline-issues](https://github.com/beingRealFrank/taintline-issues/issues) |
| [Ruleglass](https://plugins.jetbrains.com/plugin/36121-ruleglass) | PromQL editing and Prometheus rule-file support | [ruleglass-issues](https://github.com/beingRealFrank/ruleglass-issues/issues) |
| [Loopfile](https://plugins.jetbrains.com/plugin/36122-loopfile) | Tiltfile editing: highlighting, structure, completion, navigation | [loopfile-issues](https://github.com/beingRealFrank/loopfile-issues/issues) |
| [Tabular Pipes](https://plugins.jetbrains.com/plugin/36123-tabular-pipes) | KQL (Kusto) query editing, offline | [tabularpipes-issues](https://github.com/beingRealFrank/tabularpipes-issues/issues) |

## Reference

Short, practical cheat sheets for the languages these plugins support:

- [PromQL functions](promql-functions)
- [PromQL recipes and alert patterns](promql-recipes)
- [PromQL vs LogQL](promql-vs-logql)
- [Testing Prometheus alert rules with promtool](promtool-test-rules)
- [KQL operators](kql-operators)
- [KQL recipes and common patterns](kql-recipes)
- [KQL vs SQL cheat sheet](kql-vs-sql)
- [Tiltfile built-ins](tiltfile-api)
- [Tiltfile recipes and common patterns](tilt-recipes)
- [Tilt live_update explained](tilt-live-update)
- [Writing CodeQL queries in a JetBrains IDE](codeql-in-jetbrains)
- [CodeQL query basics](codeql-query-basics)
- [CodeQL taint tracking: sources, sinks, path queries](codeql-taint-tracking)

## Install

Install from your IDE (Settings | Plugins | Marketplace) or from JetBrains Marketplace:

- [Taintline on JetBrains Marketplace](https://plugins.jetbrains.com/plugin/36120)
- [Ruleglass on JetBrains Marketplace](https://plugins.jetbrains.com/plugin/36121)
- [Loopfile on JetBrains Marketplace](https://plugins.jetbrains.com/plugin/36122)
- [Tabular Pipes on JetBrains Marketplace](https://plugins.jetbrains.com/plugin/36123)

All plugins work offline: they make no network calls and collect no data. See the [EULA](eula), [privacy policy](privacy) and [support](support) pages.

Lanternwork is not affiliated with or endorsed by JetBrains, GitHub, Microsoft, Tilt, the Prometheus project, or the authors of any tool these plugins support. Product names are trademarks of their owners.
