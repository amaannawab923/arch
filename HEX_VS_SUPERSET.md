# Is Hex's Source Code Related to Apache Superset?

> Analysis performed by inspecting the `hex-source/` directory
> (a reverse-engineered dump of Hex.tech's client-side bundle)
> and comparing it against the public Apache Superset codebase.

---

## TL;DR

**No.** Hex's source code is **not** related to or based on Apache Superset.
They are independent products in adjacent categories (collaborative data
notebooks vs. BI dashboards). There is no code lineage, no shared framework,
and no architectural inheritance between them.

---

## Evidence

### 1. No Superset code references in Hex's source

A codebase-wide search for the strings `superset` and `apache` across
`hex-source/` (excluding the manually-added `superset-6/` folder, which is
not part of Hex) returned only the following matches:

| Match | What it actually is |
|-------|---------------------|
| `isOrgRoleSuperset()` / `isSharedAssetRoleSuperset()` | Set-theory RBAC helper functions — "does role A contain role B's permissions?" Standard computer science usage. Nothing to do with Apache Superset. |
| `apache-arrow` (in `arrow/arrowTableChartUtils.ts`) | The Apache Arrow columnar data format npm package. Arrow is a separate Apache project. Both Hex and Superset happen to use it, but neither depends on the other for it. |
| Apache License 2.0 notice in `sql-autocomplete-parser/lib/genericAutocompleteParser.js` | The parser is explicitly derived from **Cloudera Hue**, not Superset. |

Zero references in Hex's source to Apache Superset.

### 2. Fundamentally different architectures

| Aspect | Hex | Apache Superset |
|---|---|---|
| **Frontend** | React + Redux + Apollo **GraphQL** (bundled with Rspack) | React + Redux + **REST** |
| **Backend** | GraphQL server + Jupyter / Minerva kernels | Flask-AppBuilder + Celery |
| **Primary data model** | **Notebook cells** with a dependency DAG | **Charts and dashboards** over datasets |
| **Real-time collaboration** | Custom "Atomic Operations" protocol over GraphQL WebSockets | None built-in |
| **Execution engine** | Python / R / SQL kernels, streaming cell outputs | SQL Lab + chart rendering; no notebook execution |
| **Core abstractions** | `Hex`, `HexVersion`, `Cell`, `AppSession`, `Kernel`, `Output` | `Dataset`, `Slice` (chart), `Dashboard`, `Query` |

Hex is organized around:
- 18 cell types (`components/cell/renderers/`)
- A cell dependency graph (`redux/slices/cellGraphSlice.ts`, `graph/`)
- Kernels and app sessions
- A multiplayer protocol across three layers (project / version / session)

**None** of these concepts exist in Superset.

### 3. The `SUPERSET_*.md` files in Hex's repo confirm independence

Two documents found at the root of `hex-source/`:

- **`SUPERSET_KILLER_FEATURES.md`** — An *outside-in* proposal listing
  features to add to Apache Superset to make it more competitive vs.
  Tableau, Power BI, Metabase, Looker, Sigma, Domo, and Hex itself.

- **`SUPERSET_NOTEBOOK_FEASIBILITY.md`** — A feasibility analysis for
  adding Hex-like notebooks *into* Superset. It states directly:

  > "There is zero existing notebook/Jupyter/kernel code in Superset today.
  > This is a net-new feature, not an extension of something half-built."

These are comparative analysis documents treating Hex and Superset as
separate products being contrasted. That is the opposite of what you would
find if Hex were a Superset fork or derivative.

### 4. `ARCHITECTURE.md` origin

Hex's own architecture document opens with:

> "Reverse-engineered from source maps extracted from `app.hex.tech`
> (April 2026)."

That is, the `hex-source/` directory is a reconstruction of Hex's
proprietary SaaS client via source maps. Hex is a closed-source commercial
product with an independently-built codebase, not a fork of any open-source
project.

---

## Conclusion

Hex and Apache Superset are **independent products**. The only "Apache"
ties present in Hex's source code are:

1. **Apache Arrow** — a columnar in-memory data format library (unrelated
   to Superset).
2. **Apache License 2.0** — applied to a SQL autocomplete parser adapted
   from **Cloudera Hue**, again unrelated to Superset.

There is no sense — technical, legal, or historical — in which Hex's
source code is "based on" or "related to" Apache Superset.
