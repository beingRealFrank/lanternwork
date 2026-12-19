# CodeQL taint tracking: sources, sinks and a path query

Source of truth: the [CodeQL documentation on data flow](https://codeql.github.com/docs/writing-codeql-queries/about-data-flow-analysis/) and the [CodeQL language reference](https://codeql.github.com/docs/ql-language-reference/). The Java names below are an example; other languages have equivalent libraries. See also [CodeQL query basics](codeql-query-basics) and [CodeQL in JetBrains IDEs](codeql-in-jetbrains).

Taint tracking asks one question: can data from a **source** (for example, an HTTP parameter) reach a **sink** (for example, a command execution) without being made safe? You describe the sources and sinks; CodeQL finds the paths.

## A minimal path query (Java)

```ql
/**
 * @name Remote input reaches Runtime.exec
 * @kind path-problem
 * @id example/exec-taint
 * @problem.severity error
 */

import java
import semmle.code.java.dataflow.FlowSources
import semmle.code.java.dataflow.TaintTracking

module ExecConfig implements DataFlow::ConfigSig {
  predicate isSource(DataFlow::Node source) {
    source instanceof RemoteFlowSource
  }

  predicate isSink(DataFlow::Node sink) {
    exists(MethodCall call |
      call.getMethod().hasQualifiedName("java.lang", "Runtime", "exec") and
      sink.asExpr() = call.getArgument(0)
    )
  }
}

module ExecFlow = TaintTracking::Global<ExecConfig>;
import ExecFlow::PathGraph

from ExecFlow::PathNode source, ExecFlow::PathNode sink
where ExecFlow::flowPath(source, sink)
select sink.getNode(), source, sink, "Command depends on $@.", source.getNode(), "user input"
```

## The parts

- **Metadata comment.** `@kind path-problem` tells CodeQL to show the full flow path, not just the sink.
- **`isSource` / `isSink`.** The two predicates you write. Many languages ship ready-made source classes such as `RemoteFlowSource`.
- **`TaintTracking::Global<...>`.** Builds the analysis from your configuration. Taint tracking also follows steps like string concatenation; plain `DataFlow::Global` only follows values that are passed unchanged.
- **`PathGraph` and `flowPath`.** Give you path nodes to select, so results include each step.
- **Sanitizers.** Add `predicate isBarrier(DataFlow::Node node)` to the configuration to stop flow through validation you trust.

Older queries use a class that extends `TaintTracking::Configuration`; it still appears in many examples, but the module style above is the current one.

---

Writing `.ql` and `.qll` files in a JetBrains IDE? [Taintline](https://plugins.jetbrains.com/plugin/36120-taintline) adds highlighting, folding, a structure view and a run configuration, all offline.
