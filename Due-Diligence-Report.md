# Due Diligence Report

**Date**: 2026-02-22 | **Version**: 3.4.0 | **Tool**: code-analyzer MCP (parse + temporal + risk + due diligence pipeline)

---

## Executive Summary

| Dimension | Score | Level | Key Finding |
|-----------|-------|-------|-------------|
| Technology | 0.80 | CRITICAL | 63 uncategorized dependencies |
| Architecture | 0.67 | HIGH | High instability in leaf nodes |
| Complexity | 0.47 | MEDIUM | High cyclomatic complexity in Yaspin class |
| Knowledge | 0.68 | HIGH | High churn combined with high complexity |
| Operational | 0.50 | MEDIUM | Exception handling anti-pattern |
| **Overall** | **0.624** | **HIGH** | **See calibration notes below** |

> **Important**: The raw scores are misleading for a 5-file utility library. See the [Architectural Assessment](Architectural-Assessment) page for calibrated interpretation. The adjusted overall risk is **MEDIUM**.

---

## Codebase Metrics

| Metric | Value |
|--------|-------|
| Source files (production) | 5 |
| Total Python files | 37 (5 source, 12 tests, 19 examples, 1 infra) |
| Total entities parsed | 1,073 |
| Total relationships | 1,466 |
| Graph density | 0.0013 |
| Dependency cycles (production) | 0 |
| Classes | 5 |
| Functions | 172 |
| Methods | 81 |
| Tests passing | 3,036 |

---

## Top Risks

### 1. High Cyclomatic Complexity — `Yaspin` class (CC=112)

The `Yaspin` class in `core.py` aggregates 51 methods across 581 lines. Its cyclomatic complexity of 112 is the sum across all methods — the highest individual method is `__getattr__` at CC=7.

**Context**: The class manages 10+ tightly coupled concerns (lifecycle, threading, colors, signals, visibility, output composition, cursor control, timer, truncation, fluent interface) that share a single lock, thread, stream, and set of events. Breaking them apart would be academic refactoring given the comprehensive test suite (3,036 tests).

**Remediation**: Consider extracting if scope expands (async support, rich terminal). Not urgent for maintenance mode.

### 2. High Churn + Complexity — `core.py`

- Churn rate: 1.225 commits/day (lifetime average over 125 commits in ~102 days of active work)
- Recent activity: ~8 commits/year — stable, not churning
- 14 contributors total, bus_factor=2

**Context**: The churn rate is a historical artifact from initial development. The module is in low-activity maintenance.

### 3. Bus Factor — 49 of 53 modules have bus_factor=1

Pavlo Dmytrenko is the primary contributor to virtually all modules. The `.openspec/` traceability structure (6 specs, 6 ADRs, 34 requirements, 45 scenarios) mitigates handover risk.

---

## Dimension Details

### Technology (0.80 — CRITICAL)

**Inflated by false positives.** The tool classified 63 Python built-in exceptions (`ValueError`, `RuntimeError`, `AssertionError`) as "uncategorized external dependencies". These are stdlib symbols, not packages.

**Actual dependencies:**
- 1 runtime: `termcolor ^3.2`
- 0 transitive (termcolor is pure Python with no deps)

**Adjusted level: LOW**

### Architecture (0.67 — HIGH)

**Inflated by leaf-node instability.** All `examples/` files and the `Makefile` score instability=1.0 because they have fan_out > 0 but fan_in=0. This is expected — leaf nodes are supposed to be unstable.

**Production architecture** is clean:
- `core.py`: fan_in=7, instability=0.0 (maximally stable foundation)
- Zero circular dependencies in production code
- One self-referential cycle in `examples/inject_spinner.py` (not production)

**Adjusted level: LOW**

### Complexity (0.47 — MEDIUM)

**Accurate.** The `Yaspin` class is genuinely large:
- 581 LOC, 51 methods, CC=112 (aggregate)
- Top methods: `__getattr__` (CC=7), `_set_frames` (CC=7)

**Mitigating factors:**
- Comprehensive test coverage (3,036 tests)
- No individual method exceeds CC=7
- Well-documented via `.openspec/` specs

### Knowledge (0.68 — HIGH)

**Accurate.** This is the genuine risk:
- Bus factor=1 for 49/53 modules
- Primary contributor: Pavlo Dmytrenko
- Gini coefficient: 0.56 (moderately concentrated)

**Mitigating factors:**
- `.openspec/` documentation provides architectural handover
- Stable API (8 years of backwards compatibility)
- Comprehensive tests enable confident forks

### Operational (0.50 — MEDIUM)

- One swallowed exception in `tests/test_in_out.py` (test code, not production)
- CI/CD pipeline healthy (GitHub Actions for lint, test, coverage, PyPI publish)

---

## Remediation Roadmap

### Quick Wins (< 1 day each)

| # | Priority | Action | Module |
|---|----------|--------|--------|
| 1 | CRITICAL | Audit and categorize external dependencies | Technology — false positive, no action needed |
| 2 | MEDIUM | Use specific exception types | `tests/test_in_out.py` — swallowed exception |

### Short-term (1–5 days each)

| # | Priority | Action | Module |
|---|----------|--------|--------|
| 3 | CRITICAL | Reduce instability | `Makefile`, `examples/` — leaf nodes, expected behavior |
| 4 | CRITICAL | Extract sub-functions | `yaspin/core.py` — Yaspin class CC=112 |
| 5 | HIGH | Break circular dependency | `examples/inject_spinner.py` — self-referential example |
| 6 | HIGH | Split oversized entity | `yaspin/core.py` — 581 LOC |
| 7 | HIGH | Create specs for undocumented modules | 41 modules (mostly `examples/` and `tests/`) |

### Medium-term (1–2 weeks each)

| # | Priority | Action | Module |
|---|----------|--------|--------|
| 8 | MEDIUM | Limit transitive impact | `tests/test_inject_spinner.py` |
| 9 | MEDIUM | Add implementation refs to requirements | `spec#001-spinner-engine` Req 1 |
| 10 | LOW | Review potentially dead code | `examples/signals.py` handler function |

### Strategic (> 2 weeks)

| # | Priority | Action | Module |
|---|----------|--------|--------|
| 11 | CRITICAL | Refactor high-churn complex code | `yaspin/core.py` |
| 12 | CRITICAL | Review stale critical modules | `yaspin/__init__.py` (3,038 days) |
| 13 | CRITICAL | Cross-train team members | Bus factor=1 modules |
| 14 | MEDIUM | Balance contributor workload | Project-wide (Gini: 0.56) |

**Total actions**: 14 (2 quick wins, 5 short-term, 3 medium-term, 4 strategic)

> **Note**: Items 1, 3, 5, 7, 12 are false positives or expected behavior for a utility library. The actionable items are: #4/#6 (Yaspin class complexity), #13/#14 (bus factor), and #11 (consider async strategy). See the [Architectural Assessment](Architectural-Assessment) for calibrated recommendations.

---

## Graph Analysis

### Module Fan-In (dependency centrality)

| Module | Fan-In | Fan-Out | Instability | Category |
|--------|--------|---------|-------------|----------|
| `yaspin/core.py` | 7 | 0 | 0.00 | Stable |
| All other modules | 0 | 0–1 | 0.0–1.0 | Leaf |

### Top Complex Functions (CC > 3)

| Function | File | CC |
|----------|------|----|
| `__getattr__` | `yaspin/core.py` | 7 |
| `_set_frames` | `yaspin/core.py` | 7 |
| `color_craziness` | `examples/demo.py` | 5 |
| `test_compose_out_with_color` | `tests/test_in_out.py` | 5 |
| `test_sigmap_signals_get_registered` | `tests/test_signals.py` | 5 |

### Temporal Hotspots (top 5 by churn)

| Module | Commits | Churn Rate | Contributors | Bus Factor |
|--------|---------|------------|--------------|------------|
| `README.md` | 26 | 2.60 | 2 | 1 |
| `yaspin/core.py` | 125 | 1.23 | 14 | 2 |
| `pyproject.toml` | 74 | 0.95 | 5 | 1 |
| `Makefile` | 57 | 0.73 | 4 | 1 |
| `lint_test_coverage.yml` | 34 | 0.44 | 2 | 1 |

---

## OpenSpec Traceability

The codebase has full `.openspec/` coverage:

| Spec | Domain | Requirements | Scenarios |
|------|--------|-------------|-----------|
| [001-spinner-engine](https://github.com/iheitlager/yaspin/blob/master/.openspec/specs/001-spinner-engine/spec.md) | Core lifecycle, threading, visibility | 10 | 20 |
| [002-public-api](https://github.com/iheitlager/yaspin/blob/master/.openspec/specs/002-public-api/spec.md) | Factory functions, decorators | 4 | 5 |
| [003-color-system](https://github.com/iheitlager/yaspin/blob/master/.openspec/specs/003-color-system/spec.md) | ANSI colors, attributes | 5 | 9 |
| [004-stream-handling](https://github.com/iheitlager/yaspin/blob/master/.openspec/specs/004-stream-handling/spec.md) | SafeStreamWrapper, TTY | 5 | 6 |
| [005-signal-handling](https://github.com/iheitlager/yaspin/blob/master/.openspec/specs/005-signal-handling/spec.md) | POSIX signals, cleanup | 5 | 5 |
| [006-spinner-collection](https://github.com/iheitlager/yaspin/blob/master/.openspec/specs/006-spinner-collection/spec.md) | Built-in spinners, JSON data | 5 | 5 |
| **Total** | | **34** | **46** |

6 ADRs document key architectural decisions:
- [ADR-0001](https://github.com/iheitlager/yaspin/blob/master/.openspec/adr/0001-fluent-interface-via-getattr.md) — Fluent interface via `__getattr__`
- [ADR-0002](https://github.com/iheitlager/yaspin/blob/master/.openspec/adr/0002-background-thread-animation.md) — Background thread animation model
- [ADR-0003](https://github.com/iheitlager/yaspin/blob/master/.openspec/adr/0003-context-manager-and-decorator-dual-use.md) — Context manager and decorator dual-use
- [ADR-0004](https://github.com/iheitlager/yaspin/blob/master/.openspec/adr/0004-safe-stream-wrapper.md) — SafeStreamWrapper for closed-stream resilience
- [ADR-0005](https://github.com/iheitlager/yaspin/blob/master/.openspec/adr/0005-spinner-data-as-json.md) — Spinner definitions as bundled JSON
- [ADR-0006](https://github.com/iheitlager/yaspin/blob/master/.openspec/adr/0006-protocol-based-signal-handlers.md) — Protocol-based signal handler type system

---

*Analysis performed 2026-02-22 using code-analyzer MCP full pipeline: parse_directory, get_summary, list_entities, get_graph_metrics, get_entity, get_relationships, run_temporal_analysis, run_risk_assessment, run_due_diligence, cypher_query.*

*🤖 Analysis by Claude*
