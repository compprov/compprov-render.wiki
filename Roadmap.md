# Roadmap

## compprov-render

Current version provides two browser-based visualization pages for CPG data exported by [compprov-core](https://github.com/compprov/compprov-core):
- `graph.html` — interactive provenance graph
- `plot.html` — multi-dataset numeric plot with points, line, and table views

---

## Planned modules

### 1. compprov-core — Automatic parallelization

Analyze the CPG structure to detect independent branches (subgraphs with no data-flow dependency between them) and schedule their execution concurrently without requiring any code changes from the developer.

The CPG's DAG representation already captures all data dependencies, making it possible to determine which operations can safely run in parallel and generate an optimized execution plan automatically.

### 2. compprov-analytics — Comparison and backtrace tool

A new module focused on analysis across multiple CPG snapshots.

**Key features planned:**

- **Diff / comparison** — given two or more CPG JSON snapshots, detect and rank the most significant numerical and structural differences; highlight which variables and operations diverged and by how much
- **Backtrace** — for any output variable, walk the CPG backwards to identify which input variables and operations contributed most to a given result or anomaly
- **Multi-snapshot analysis** — compare a set of runs (e.g. across different parameter sets or time periods) to surface patterns and outliers

Repository will be: **compprov-analytics**
