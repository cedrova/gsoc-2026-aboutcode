# GSoC 2026 Proposal — PopularCode: Package Popularity Ranking for PURLdb

**Organization:** [AboutCode](https://github.com/aboutcode-org)
**Program:** Google Summer of Code 2026
**Project Size:** Large (350 hours)
**Priority:** High
**Repo:** [PURLdb](https://github.com/aboutcode-org/purldb)

---

## About Me

- **Name:** [Your Full Name]
- **GitHub:** [github.com/cedrova](https://github.com/cedrova)
- **Email:** [your@email.com]
- **Timezone:** IST (UTC+5:30) — New Delhi, India
- **Element/Gitter:** [your matrix handle]
- **Academic Background:** [e.g. B.Tech Computer Science, 3rd Year, XYZ University]
- **Skills:** Python, Django, PostgreSQL, Graph Algorithms, NLP/ML, REST APIs

---

## Abstract

The open source ecosystem has between 100 and 200 million packages. Not all of them matter equally — the Linux kernel matters more than an abandoned student project from 2014. PURLdb today indexes packages without any signal of how much the world actually depends on them.

This proposal designs and implements **PopularCode**: a graph-based package popularity ranking system built on top of PURLdb. It computes a freshness-aware, dependency-weighted popularity score for every indexed package and exposes it via the PURLdb REST API. The system starts with PyPI as a proof of concept and expands to all major ecosystems.

---

## Why This Is Innovative

Most popularity signals are shallow. GitHub stars are gameable. Download counts are dominated by bots. Neither captures structural importance. A package depended on by 500 actively maintained packages is categorically more critical than one downloaded by automation.

**PopularCode treats popularity as a graph property, not a vanity metric.** This changes how the entire AboutCode toolchain prioritises scanning, indexing, and security alerting — focusing resources on what the world actually builds on.

---

## Technical Design

### Data Structures

Two new tables are introduced in PostgreSQL:

**PackageDependencyEdge**
| Field | Type | Description |
|---|---|---|
| `source_purl` | CharField | Depending package PURL |
| `target_purl` | CharField | Dependency package PURL |
| `dependency_type` | CharField | `runtime`, `dev`, `optional` |
| `edge_weight` | FloatField | Computed from type + source score |

**PackagePopularityScore**
| Field | Type | Description |
|---|---|---|
| `package` | FK → Package | The scored package |
| `structural_score` | FloatField | Raw PageRank score |
| `freshness_decay` | FloatField | Time-decay multiplier |
| `final_score` | FloatField | Composite popularity score |
| `computed_at` | DateTimeField | Timestamp of last computation |

---

### Scoring Algorithm

**1. Structural Score (PageRank)**

A modified PageRank over the dependency graph with damping factor d = 0.85. Edges from actively maintained packages carry higher weight.

**2. Freshness Decay**

An exponential decay multiplier based on months since last release:
```
decay(t) = e^(-λ * t)
```

where λ is tuned per ecosystem (e.g. λ_PyPI = 0.04, λ_C_libs = 0.01).

**3. Composite Score**
```
final_score = α * structural_score + (1 - α) * decay(t)
```

Default α = 0.7. Structurally important but stale packages get flagged, not silently boosted.

---

### Processing Flow
```
PURLdb package data
        |
        v
DependencyGraphBuilder
  - Queries existing package relationships
  - Constructs edge list per ecosystem
  - Writes to PackageDependencyEdge table
        |
        v
PageRankComputer
  - Builds sparse adjacency matrix (scipy.sparse)
  - Runs power iteration until convergence (tol=1e-6)
  - Writes structural_score
        |
        v
FreshnessDecayApplier
  - Reads latest_release_date per package
  - Applies exponential decay
  - Updates freshness_decay column
        |
        v
CompositeScoreWriter
  - Computes final_score
  - Commits to PackagePopularityScore
        |
        v
PURLdb REST API
  GET /api/packages/?sort_by=popularity
  GET /api/packages/{purl}/popularity/
```

---

## Timeline

| Phase | Weeks | Deliverables |
|---|---|---|
| Phase 1: Foundation | 1–3 | New DB models, migrations, tests — merged PR |
| Phase 2: Graph Builder | 4–6 | Dependency graph construction for PyPI, PageRank computation, unit tests |
| Phase 3: Scoring and Decay | 7–9 | Freshness decay, composite scoring, extended to npm + Maven |
| Phase 4: API Integration | 10–11 | Popularity exposed via REST API, docs written |
| Phase 5: Polish and Handoff | 12 | All feedback addressed, developer docs, demo-ready |

> Week 12 is intentionally light to absorb mentor review cycles and documentation polish.

---

## Anticipated Challenges

**Scale of the graph** — PURLdb indexes tens of millions of packages. I will use scipy sparse matrices initially, with the schema explicitly designed to support a PostgreSQL-native recursive CTE implementation later without changing the API surface.

**Missing dependency data** — Many packages may have incomplete edge data. I will implement a confidence score per package so API consumers know how complete the data is.

**Ecosystem differences** — PyPI, npm, and Maven have different dependency semantics. The graph builder will sit behind a per-ecosystem plugin interface from day one, making new ecosystems easy to add.

---

## References

- [PURLdb repository](https://github.com/aboutcode-org/purldb)
- [Original project idea](https://github.com/aboutcode-org/aboutcode/wiki/GSOC-2026-Project-Ideas)
- Brin & Page, *The Anatomy of a Large-Scale Hypertextual Web Search Engine*, 1998
- [deps.dev](https://deps.dev) — Google's open dependency graph
- [Libraries.io open data](https://libraries.io/data) — dependency graph across 32 package managers
- [scipy sparse](https://docs.scipy.org/doc/scipy/reference/sparse.html)

---

## Contributions

> I am actively working on my first contribution to PURLdb as part of proposal preparation. I have explored the codebase, understand the existing `Package` model and `PackageSet` relationships, and have identified an issue to work on as an entry point.

---

*Proposal submitted to [AboutCode — GSoC 2026](https://summerofcode.withgoogle.com/programs/2026/organizations/aboutcode)*
