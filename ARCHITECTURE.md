# Hex.tech Notebook Architecture

> Reverse-engineered from source maps extracted from `app.hex.tech` (April 2026).
> This document is speculative in places — inferred from client-side code only;
> the actual backend/kernel infrastructure is not visible.

---

## Table of Contents

1. [High-Level Overview](#1-high-level-overview)
2. [Module Diagram](#2-module-diagram)
3. [Cell System](#3-cell-system)
4. [Execution Engine](#4-execution-engine)
5. [State Management (Redux)](#5-state-management-redux)
6. [Multiplayer & Atomic Operations](#6-multiplayer--atomic-operations)
7. [GraphQL API Surface](#7-graphql-api-surface)
8. [Routing & Layout](#8-routing--layout)
9. [Visualization & Output Rendering](#9-visualization--output-rendering)
10. [Explore V2 (No-Code Data Exploration)](#10-explore-v2-no-code-data-exploration)
11. [Version Control](#11-version-control)
12. [Magic / AI Features](#12-magic--ai-features)
13. [Data Connections](#13-data-connections)
14. [MCP Apps SDK](#14-mcp-apps-sdk)
15. [Key File Index](#15-key-file-index)
16. [Skeptical Notes & Open Questions](#16-skeptical-notes--open-questions)

---

## 1. High-Level Overview

Hex is a collaborative data notebook that runs Python/R/SQL against remote
kernels, renders interactive outputs, and publishes them as shareable "apps."

The client is a **React + Redux + Apollo GraphQL** single-page app, bundled with
**Rspack** (webpack-compatible). Real-time collaboration uses a custom
**Atomic Operations** protocol over **GraphQL WebSockets** (graphql-ws).

```
                          +---------------------+
                          |   Browser (Client)   |
                          |                      |
  User ──────────────────>|  React + Redux SPA   |
                          |  Apollo GraphQL      |
                          |  Atomic Operations   |
                          +----------+-----------+
                                     |
                          GraphQL WS | HTTP
                                     |
                          +----------v-----------+
                          |   Hex Backend (API)   |
                          |   - GraphQL server    |
                          |   - AO broker         |
                          |   - Auth / RBAC       |
                          +----------+-----------+
                                     |
                     +---------------+---------------+
                     |               |               |
              +------v---+   +------v---+   +-------v------+
              |  Jupyter  |  |  Minerva |   |  Data        |
              |  Kernel   |  |  (Query  |   |  Connections |
              |  (Python/ |  |  Engine) |   |  (Snowflake, |
              |   R)      |  |          |   |   Postgres,  |
              +----------+   +----------+   |   BigQuery)  |
                                            +--------------+
```

### Core Concepts

| Concept | Description |
|---------|-------------|
| **Hex** | A "project" — the top-level entity. Has metadata, versions, comments, sharing. |
| **HexVersion** | A snapshot of the notebook — cells, layout, configuration. |
| **Cell** | A unit of content — code, SQL, markdown, chart, input widget, etc. |
| **AppSession** | A running instance of a HexVersion. Holds kernel state, cell outputs, parameters. |
| **AppSessionCell** | A cell's runtime instance within an AppSession. Has execution state & outputs. |
| **Kernel** | An execution environment (Jupyter or Minerva). Starts, runs code, returns results. |
| **Output** | A cell's execution result — MIME-typed content (HTML, images, tables, errors). |

### ID Type System

Hex uses **branded TypeScript types** for all IDs to prevent accidental mixing:

```typescript
HexId, HexVersionId, AppSessionId, CellId, StaticCellId,
AppSessionCellId, KernelId, OutputId, OutputContentId,
ComponentImportCellId, BlockCellId, MagicEventId, ...
```

---

## 2. Module Diagram

```
hex-source/
│
├── app.tsx                          # App entry point, provider tree
├── index.tsx                        # React DOM render
├── client.ts                        # Apollo client setup
├── orgs.ts                          # Org/workspace globals
├── ThemeWrapper.tsx                  # Theme provider (dark/light)
│
├── common/                          # @hex/common — shared types & utils
│   └── src/
│       ├── enums.ts                 # CellType, KernelState, ExecutorType, ...
│       ├── idTypeBrands.ts          # Branded ID types
│       ├── cell/                    # Cell type input/output types
│       ├── compute/                 # Execution profiler
│       ├── explore/                 # Explore route utils
│       ├── dialogs.ts              # Dialog type definitions
│       └── hex-version-operations/  # Cell mutation operation definitions
│           └── cell/               # Per-cell-type update operations
│
├── route/                           # Routing
│   ├── routes.ts                    # Route definitions
│   ├── HexRoutes.tsx               # Authenticated router
│   ├── AppRoute.tsx                # Project wrapper
│   └── AppRouteContent.tsx         # Layout content
│
├── views/                           # Page-level views
│   ├── LogicView.tsx               # Main notebook editor
│   └── org-admin/                  # Admin views
│
├── components/                      # UI Components (3,300+ files)
│   ├── cell/                       # CELL SYSTEM (core)
│   │   ├── Cell.tsx                # Main cell component
│   │   ├── cellRegistry.tsx        # Cell type registry
│   │   ├── useAddCell.ts           # Cell creation hook
│   │   ├── LogicViewContents.tsx   # Cell list renderer
│   │   ├── cell-container/         # Cell chrome (header, footer, actions)
│   │   └── renderers/              # Per-type renderers (18 cell types x 5 modes)
│   │       ├── code/               # Python/R code cell
│   │       ├── sql/                # SQL cell
│   │       ├── markdown/           # Markdown cell
│   │       ├── chart/              # Chart cell
│   │       ├── pivot/              # Pivot table cell
│   │       └── ...                 # (18 total)
│   │
│   ├── renderer/                   # OUTPUT RENDERERS
│   │   ├── table/                  # ag-grid data tables
│   │   ├── vega/                   # Vega-Lite charts
│   │   ├── plotly/                 # Plotly charts
│   │   ├── markdown/               # Markdown output
│   │   ├── html/                   # HTML/JS output
│   │   ├── image/                  # Image display
│   │   ├── traceback/             # Error tracebacks
│   │   ├── button/                # Button widget
│   │   ├── slider/                # Slider widget
│   │   ├── dropdown/              # Dropdown widget
│   │   └── ...                    # (15+ renderer types)
│   │
│   ├── sidebar/                    # Project sidebar panels
│   ├── global-sidebar/             # App navigation sidebar
│   ├── data/                       # Data connection UI
│   ├── versions/                   # Version control UI
│   ├── workbench/                  # Semantic/context workbench
│   ├── admin/                      # Workspace admin
│   ├── auth/                       # Authentication
│   ├── magic/                      # AI features UI
│   └── ...                         # 60+ more component dirs
│
├── redux/                           # STATE MANAGEMENT
│   ├── store.ts                    # Redux store (31 slices)
│   └── slices/
│       ├── appSessionMPSlice.ts    # App session state (kernels, outputs)
│       ├── hexVersionMPSlice.ts    # Notebook version state (cells, content)
│       ├── hexMPSlice.ts           # Project-level state
│       ├── logicViewSlice.ts       # Editor UI state
│       ├── cellGraphSlice.ts       # Cell dependency graph
│       ├── agentChatSlice.ts       # AI agent chat
│       ├── outputContentSlice.ts   # Output content cache
│       └── ...                     # (31 total)
│
├── atomic-operations/               # MULTIPLAYER PROTOCOL
│   ├── AtomicOperationController.ts      # Interface
│   ├── AtomicOperationControllerImpl.ts  # Implementation (40KB)
│   ├── AtomicNetworkAdapterImpl.ts       # WebSocket network layer
│   └── AtomicControllerContext.tsx        # React context
│
├── hex-version-multiplayer/         # Version-level MP
│   ├── handlers/                   # Cell/element operation handlers
│   │   ├── cell/                   # Cell CRUD handlers
│   │   └── magic-event/           # AI event handlers
│   └── state-hooks/               # Typed state accessors
│
├── appsession-multiplayer/          # Session-level MP
│   └── handlers/                   # Run/output/kernel handlers
│
├── hex-multiplayer/                 # Project-level MP
│
├── hooks/                           # React hooks
│   ├── cell/                       # useRunCell, useDeleteCells, ...
│   ├── me/                         # useCurrentUser
│   └── ...                         # useTerminology, useProjectLabels, ...
│
├── graph/                           # CELL DEPENDENCY GRAPH
│   ├── getCellReferences.ts        # V2 reference extraction
│   ├── getCellReferencesV3.ts      # V3 computed references
│   └── graphV3Hooks.ts            # Graph React hooks
│
├── explore-v2/                      # NO-CODE EXPLORE MODE
│   ├── ExploreWrapper.tsx          # Entry component
│   ├── ExploreStateProvider.tsx    # State context
│   ├── chart/                      # Chart configuration
│   ├── editor/                     # Field/dimension editor
│   ├── table/                      # Table view
│   └── atomic-operations/         # Explore-specific AOs
│
├── magic/                           # AI/MAGIC FEATURES
│   ├── MagicContext.tsx            # Magic state context
│   ├── useCreateSmartEdit.ts      # AI edit hook
│   └── ...                        # Onboarding, hotkeys, tooltips
│
├── chart/                           # CHART EDITOR
│   ├── editor/                     # 24 chart type editors
│   ├── header/                     # Chart title controls
│   └── legend/                     # Legend configuration
│
├── vega-spec/                       # Vega-Lite spec builders
├── sankey/                          # Sankey diagram generator
├── mutations/                       # GraphQL mutations
├── util/                            # Utility functions
├── mcp-apps-sdk/                    # MCP tool integration
├── static/                          # SVG icons & assets
└── hex-components/                  # Internal component library
```

---

## 3. Cell System

### 3.1 Cell Types (18 total)

Defined in `@hex/common` `CellType` enum, registered in `components/cell/cellRegistry.tsx`:

| Cell Type | Category | Description |
|-----------|----------|-------------|
| `CODE` | Logic | Python/R code execution |
| `SQL` | Logic | SQL query execution |
| `MARKDOWN` | Text | Markdown with variable interpolation |
| `TEXT` | Text | Rich text editor |
| `CHART` | Visualization | Interactive chart (new system) |
| `VEGA_CHART` | Visualization | Vega-Lite chart (legacy) |
| `METRIC` | Visualization | Single value / KPI display |
| `DISPLAY_TABLE` | Visualization | Formatted data table |
| `MAP` | Visualization | Geographic map with layers |
| `PIVOT` | Transform | Pivot table transformation |
| `FILTER` | Transform | Data filtering widget |
| `INPUT` | Input | Interactive parameter (Slider, Dropdown, Text, Number, File Upload, etc.) |
| `WRITEBACK` | Data | Database write operations |
| `DBT_METRIC` | Data | dbt Semantic Layer metric |
| `COMPONENT_IMPORT` | Logic | Reusable component import |
| `COLLAPSIBLE` | Logic | Collapsible container for grouping cells |
| `EXPLORE` | Visualization | Interactive exploration (legacy) |
| `BLOCK` | Layout | Internal layout block for grouping |

### 3.2 Cell Component Architecture

```
Cell.tsx
├── CellContextProvider (cellId, renderContext, depth)
├── ProjectContextProvider (hexId, versionId, language)
├── SessionContextProvider (appSessionId)
└── ResolvedCellRenderer
    ├── LogicCellRenderers[cellType]   ← Editing mode
    ├── OutlineCellRenderers[cellType] ← Outline/nav mode
    ├── AppCellRenderers[cellType]     ← Published app mode
    ├── GraphCellRenderers[cellType]   ← Graph view mode
    └── MiniOverviewRenderers[cellType] ← Thumbnail mode
```

Each cell type has **5 rendering variants** registered as lazy-loaded components.

### 3.3 Cell Container

**File:** `components/cell/cell-container/SourceCellContainer.tsx` (38KB)

The container wraps every cell with:
- Drag-and-drop handle for reordering
- Editable cell label/title
- Action menu (run, copy, delete, convert type, lock)
- Footer with runtime info, execution time, row count
- Collapse/expand toggle
- Cell lock indicator (who's editing)
- Magic/AI action bar (between cells)

### 3.4 Cell Data Model

**Metadata** (same for all types):
```typescript
type CellMP = {
  id: CellId
  staticId: StaticCellId
  cellType: CellType
  order: string                    // lexicographic ordering
  label: string | null
  revision: number
  sourceRevision: number
  parentBlockCellId: BlockCellId | null
  parentCellId: CellId | null
  componentImportCellId: ComponentImportCellId | null
  latestMagicEventId: MagicEventId | null
  deletedDate: DateTimeString | null
  createdDate: DateTimeString
  updatedDate: DateTimeString
}
```

**Contents** (discriminated union, one per cell type):
```typescript
type CellContentsMP =
  | { __typename: "CodeCell";    cellId; source: string; cellReferencesV2?; ... }
  | { __typename: "SqlCell";     cellId; source: string; connectionId?; ... }
  | { __typename: "MarkdownCell"; cellId; source: string; ... }
  | { __typename: "ChartCell";    cellId; chartSpec; ... }
  | { __typename: "MetricCell";   cellId; scopeItemId; ... }
  | { __typename: "InputCell";    cellId; inputType; defaultValue; ... }
  | { __typename: "FilterCell";   cellId; filterDimensions; ... }
  | { __typename: "PivotCell";    cellId; pivotConfig; ... }
  | ... // 18 variants total
```

**Storage:** Redux normalized entities — `cells: EntityState<CellMP>` and
`cellContents: EntityState<CellContentsMP>` keyed by `CellId`.

### 3.5 Cell Dependencies / Graph

**Files:** `graph/getCellReferencesV3.ts`, `graph/graphV3Hooks.ts`

The client parses each cell's source to extract references:

| Cell Type | Reference Extraction Method |
|-----------|---------------------------|
| Code / Markdown | Parse Python syntax for variable references |
| SQL | Parse SQL AST, detect Jinja2 `{{param}}` templates |
| Chart / Pivot / Table | Extract referenced dataframe IDs |
| Filter | Extract filter dimension references |
| Component Import | Track imported component cell references |

The result is a DAG (Directed Acyclic Graph) of cell dependencies used for:
- Determining execution order
- "Run from here to end" cascading execution
- Showing the graph view in the UI
- Stale detection (when upstream cells change)

### 3.6 Cell Lifecycle

```
Create                                  Execute
  │                                       │
  ├─ useAddCell()                         ├─ useRunCell()
  ├─ cellRegistry.createCell(type)        ├─ Extract source from cell contents
  ├─ AO: NEW_CELL                        ├─ Handle pending magic edits
  └─ Redux: upsertCell()                 ├─ Create AppSessionCell if needed
                                          ├─ AO: RUN_CELL
  Update                                  └─ Kernel executes → outputs flow back
  │
  ├─ AO: UPDATE_CODE_CELL / etc.
  ├─ Redux: setCellContentsField()
  └─ Multiplayer broadcast

  Delete
  │
  ├─ useDeleteCells()
  ├─ AO: DELETE_CELL
  └─ Redux: soft-delete (deletedDate set)
```

---

## 4. Execution Engine

### 4.1 Kernel Architecture

The client references two executor types:

| Executor | Purpose |
|----------|---------|
| **JUPYTER** | Standard Jupyter kernel for Python/R code execution |
| **MINERVA** | Hex's proprietary query execution engine (likely for SQL) |

**Kernel States:** `STARTING` → `RUNNING` → `STOPPING` → `STOPPED`

**Kernel Stopped Reasons:**
- `STOPPED` — normal shutdown
- `OUT_OF_KERNELS` — capacity limit hit
- `OVER_USER_KERNEL_LIMIT` — per-user limit
- `PAID_COMPUTE_DISABLED` — billing issue
- `USER_KILLED` — user terminated
- `OOM_KILLED` — out of memory
- `TIMED_OUT` — idle timeout
- `ERRORED` — crash

### 4.2 Cell Execution Flow

**Entry:** `hooks/cell/useRunCell.tsx` → `util/runCell.ts`

```
runCell({ cellId, cellRunMode, source?, forceOverwriteCache?, ... })
│
├─ 1. Read cell from Redux (type, contents)
├─ 2. Extract source code:
│     ├─ CodeCell:     getModel().getValue() or cellContents.source
│     ├─ SqlCell:      selected range OR full source
│     ├─ MarkdownCell: cellContents.source
│     ├─ TextCell:     serializeRichText()
│     └─ Others:       no-op (pure render cells)
│
├─ 3. Check for pending Magic (AI) edits → use AI diff source
├─ 4. Ensure AppSessionCell exists (AO: CREATE_APP_SESSION_CELL)
│
└─ 5. Dispatch AO: RUN_CELL
       ├─ appSessionCellId
       ├─ cellRunMode (CELL_ONLY | FROM_CELL_TO_END | ALL)
       ├─ source
       ├─ forceOverwriteCache
       ├─ executeTrace
       ├─ linesRun [startLine, endLine]  ← partial SQL selection
       ├─ maybeSkipSql
       └─ fetchPreciseRowCount
```

### 4.3 Execution Profiler

**File:** `common/src/compute/executionProfiler.ts`

Tracks per-cell and per-query timing from two event sources:

```
Cell Phases:
  ├─ Running      (kernel executing code)
  ├─ Processing   (post-execution processing)
  ├─ CacheHit     (result served from cache)
  └─ CacheMiss    (result not cached)

Query Phases (SQL):
  ├─ PreparingQuery  (query compilation / optimization)
  ├─ ExecutingQuery   (remote database execution)
  ├─ Streaming        (result transfer)
  ├─ ConnectionTime   (connection establishment)
  └─ QueueingTime     (waiting for connection slot)
```

Supports **HISC** (Hex Intelligent Smart Cache) detection — likely a
server-side query result caching layer.

### 4.4 Cell Run Modes

| Mode | Behavior |
|------|----------|
| `CELL_ONLY` | Run just this cell |
| `FROM_CELL_TO_END` | Run this cell + all downstream dependents |
| `ALL` | Run every cell in the notebook |

---

## 5. State Management (Redux)

### 5.1 Store Architecture

**File:** `redux/store.ts`

31 Redux slices using Redux Toolkit with Immer. Redux-Saga for side effects.

### 5.2 Key Slices

| Slice | Purpose |
|-------|---------|
| `hexVersionMPSlice` | Normalized cells + content for the notebook version |
| `appSessionMPSlice` | Runtime state: kernels, outputs, parameters, execution state |
| `hexMPSlice` | Project metadata: comments, categories, sharing |
| `logicViewSlice` | Editor UI: selected cell, scroll position, config panels |
| `cellGraphSlice` | Cell dependency graph |
| `outputContentSlice` | Lazy-loaded output content cache |
| `agentChatSlice` | AI agent chat state |
| `magicExploreSlice` | AI magic explore state |
| `dataBrowserSlice` | Data source browser |
| `schemaTreeBrowserSlice` | Database schema tree |
| `projectGraphV3Slice` | Project graph visualization |
| `appViewSlice` | Published app view state |

### 5.3 Normalized Entity Pattern

All multiplayer slices use Redux Toolkit's `EntityState` for normalized storage:

```typescript
// hexVersionMPSlice shape (per HexVersionId)
{
  cells: EntityState<CellMP>,                    // metadata by CellId
  cellContents: EntityState<CellContentsMP>,     // type-specific content
  canvasElements: EntityState<CanvasElementMP>,  // canvas layout
  gridElements: EntityState<GridElementMP>,      // grid layout
  storyElements: EntityState<StoryElementMP>,    // story/presentation
  staticCellIdToCellId: Record<StaticCellId, CellId>,
  // ...
}

// appSessionMPSlice shape (per AppSessionId)
{
  kernelInfo: { state, stoppedReason, executorType },
  cells: EntityState<AppSessionCellMP>,
  outputs: EntityState<OutputMP>,
  parameters: EntityState<ParameterMP>,
  scopeItems: EntityState<ScopeItemMP>,
  filterStates: EntityState<FilterSessionStateMP>,
  // ...
}
```

### 5.4 Selector Pattern

Scoped selectors prevent cross-session data leakage:

```typescript
const selectors = getAppSessionSelectors(appSessionId);
const cell = selectors.selectCellById(state, cellId);
const outputs = selectors.selectOutputsForCell(state, cellId);
```

---

## 6. Multiplayer & Atomic Operations

### 6.1 Atomic Operations (AO) Protocol

**Not CRDT. Not OT.** Hex uses a custom "Atomic Operations" protocol
where each edit is an atomic transaction dispatched to the server and
broadcast to other clients.

**Files:**
- `atomic-operations/AtomicOperationController.ts` — interface
- `atomic-operations/AtomicOperationControllerImpl.ts` — implementation (40KB)
- `atomic-operations/AtomicNetworkAdapterImpl.ts` — WebSocket transport

### 6.2 Operation Types

**HexVersion operations** (notebook structure edits):
```
NEW_CELL, DELETE_CELL, MOVE_CELL, RENAME_CELL_OUTPUT
UPDATE_CODE_CELL, UPDATE_SQL_CELL, UPDATE_MARKDOWN_CELL,
UPDATE_CHART_CELL, UPDATE_METRIC_CELL, UPDATE_WRITEBACK_CELL,
UPDATE_DISPLAY_TABLE_CONFIG, UPDATE_FILTER_CELL,
UPDATE_PIVOT_CELL, UPDATE_MAP_CELL, UPDATE_EXPLORE_CELL,
UPDATE_INPUT_CELL, UPDATE_BLOCK_CELL, UPDATE_COLLAPSIBLE_CELL,
UPDATE_CANVAS_ELEMENT, UPDATE_GRID_ROW, UPDATE_STORY_ELEMENT,
UPDATE_MAGIC_EVENT, CONVERT_MARKDOWN_TO_CODE, ...
```

**AppSession operations** (runtime/execution):
```
RUN_CELL, INTERRUPT_CELL, UPDATE_CELL_STATUS,
RUN_APP_SESSION, RESTART_APP_SESSION, STOP_APP_SESSION,
CREATE_APP_SESSION_CELL, UPDATE_APP_SESSION_CELL,
ADD_OUTPUT, UPDATE_OUTPUT, DELETE_OUTPUT,
SET_PARAMETER_VALUE, CREATE_PARAMETER_VALUE,
UPSERT_SCOPE_ITEM, DELETE_SCOPE_ITEM,
UPDATE_KERNEL_STATUS, CLEAR_OUTPUTS, ...
```

### 6.3 Operation Flow

```
Client A (edit)                    Server                    Client B
     │                               │                          │
     ├─ dispatch AO ──────────────>  │                          │
     ├─ optimistic Redux update      │                          │
     │                               ├─ validate + persist      │
     │                               ├─ broadcast ────────────> │
     │                               │                          ├─ apply to Redux
     │                               │                          │
```

Each operation handler implements:
- `applyToStore()` — Redux state mutation
- `mapToUndo()` — Generate inverse operation for undo
- `mapToInitialRevision()` — Handle version conflicts

### 6.4 Multiplayer Layers

| Layer | Scope | Files |
|-------|-------|-------|
| `hex-multiplayer/` | Project-level (comments, metadata) | `HexMPModel.generated.ts` |
| `hex-version-multiplayer/` | Version-level (cells, layout) | `HexVersionMPModel.generated.ts` |
| `appsession-multiplayer/` | Session-level (outputs, kernels) | `AppSessionMPModel.generated.ts` |

---

## 7. GraphQL API Surface

### 7.1 Client Setup

**File:** `util/createApolloClient.ts`

- Apollo Client with WebSocket link (graphql-ws) for subscriptions
- HTTP link for queries/mutations
- Split link routing based on operation type

### 7.2 Key Mutations

| Mutation | Purpose |
|----------|---------|
| `SaveVersion` | Save notebook version (name, preview, push to GitHub) |
| `PublishVersion` | Publish for sharing |
| `RestoreVersion` | Roll back to previous version |
| `DeleteHex` | Delete entire project |
| `ClearOutputsForAppSession` | Clear all cell outputs |
| `SetProjectOrganizationRole` | Change sharing permissions |
| `getStreamingEditV2` | AI magic streaming edit |

### 7.3 Generated Types

All `.generated.ts` files are auto-generated from the GraphQL schema using
GraphQL-Codegen. They provide typed hooks: `use[Operation]Query`,
`use[Operation]Mutation`, `use[Operation]Subscription`.

---

## 8. Routing & Layout

### 8.1 URL Structure

```
/:org/project/:hexId/:version         → Notebook editor (LogicView)
/:org/project/:hexId/app/:sessionId   → Published app view
/:org/project/:hexId/explore/:id      → Explore mode
/:org/home                            → Workspace home
```

### 8.2 View Types

```typescript
type ViewType = "ui" | "logic" | "split" | "component" | "debug";
```

### 8.3 Provider Tree

```
Root (app.tsx)
├── ErrorBoundary
├── ApolloProvider                    ← GraphQL client
├── Redux Provider                    ← Store
├── AtomicControllerContext           ← AO controller registry
├── ConnectionManagerProvider         ← WebSocket lifecycle
├── ThemeWrapper                      ← Dark/light theme
├── HelmetProvider                    ← Page title/meta
├── ToasterProvider                   ← Notifications
├── DndProvider                       ← Drag-and-drop (react-dnd)
└── HexRoutes
    └── AppRoute
        ├── ProjectContextProvider    ← hexId, version, language, permissions
        └── SessionContextProvider    ← appSessionId, editability
            └── AppRouteContent
                ├── LogicView         ← Notebook editor
                │   ├── Sidebar       ← Data browser, outline, history
                │   └── CellList      ← Scrollable cell container
                │       └── Cell[]    ← Individual cells
                ├── AppView           ← Published app
                └── ExploreView       ← Data exploration
```

### 8.4 Render Contexts

Each cell adapts its rendering based on context:

| Context | Usage |
|---------|-------|
| `LOGIC_VIEW` | Notebook editor — full editing UI |
| `APP_VIEW` | Published app — output only, interactive inputs |
| `PUBLISHED_APP` | Public embed — minimal chrome |
| `SIDE_BAR` | Sidebar preview |
| `DIFF_VIEW` | Version diff comparison |
| `EXPLORE` | Explore mode |
| `ELEMENT_MEASURER` | Invisible measuring pass for layout |

---

## 9. Visualization & Output Rendering

### 9.1 Output Renderer Components

**Directory:** `components/renderer/`

| Renderer | Library | Cell Types |
|----------|---------|------------|
| `table/` | ag-Grid | DISPLAY_TABLE, SQL output, PIVOT |
| `vega/` | Vega-Lite | VEGA_CHART, CHART |
| `plotly/` | Plotly.js | CODE (plotly output) |
| `markdown/` | Custom | MARKDOWN |
| `html/` | iframe sandbox | CODE (HTML output) |
| `image/` | Native | CODE (image output) |
| `traceback/` | Custom | Error display |
| `button/` | Blueprint | INPUT (button type) |
| `slider/` | Blueprint | INPUT (slider type) |
| `dropdown/` | Blueprint | INPUT (dropdown type) |
| `text-input/` | Blueprint | INPUT (text type) |
| `datetime/` | Blueprint | INPUT (date type) |
| `file-upload/` | Custom | INPUT (file type) |

### 9.2 Chart System

Two chart systems coexist:

1. **Legacy:** `VEGA_CHART` cell → Vega-Lite spec → `vega-spec/` builders
2. **New:** `CHART` cell → `chart/editor/` (24 chart type editors) → rendered output

**Chart types visible in editor:** Bar, Line, Scatter, Area, Histogram,
Box Plot, Heatmap, Pie/Donut, Funnel, and more (24 subdirectories in `chart/editor/`).

### 9.3 Geospatial

- `components/deckgl/` — Deck.gl map layers
- `MAP` cell type with geographic visualization

### 9.4 Sankey Diagrams

- `sankey/` — Custom Sankey/flow diagram generator

---

## 10. Explore V2 (No-Code Data Exploration)

**Directory:** `explore-v2/`

A drag-and-drop data exploration mode, separate from the code notebook.

```
ExploreWrapper.tsx
├── ExploreStateProvider      ← Explore-specific state context
├── ExploreRoute.tsx          ← Route handler
├── chart/                    ← Chart config UI
├── editor/                   ← Field/dimension editor
├── field-picker/             ← Drag sources for dimensions/measures
├── field-menu/               ← Right-click context menus
├── table/                    ← Table view with filtering/sorting
├── pivot/                    ← Pivot table support
├── view/                     ← View mode switcher (table/chart/pivot)
├── hooks/                    ← State hooks
└── atomic-operations/        ← Explore-specific AO system
```

Explore has its own atomic operations layer — edits to the explore
configuration are multiplayer-synced just like notebook cell edits.

---

## 11. Version Control

### 11.1 Version Operations

- **Save** — `SaveVersion` mutation (name, preview image, optional GitHub push)
- **Publish** — `PublishVersion` mutation (makes app publicly accessible)
- **Restore** — `RestoreVersion` mutation (roll back to previous snapshot)

### 11.2 Diff & History

**Directory:** `components/versions/`

- `history/` — Version history browser
- `diff/` — Side-by-side diff visualization (Monaco diff editor)
- `publish/` — Publishing dialogs
- `review-request/` — Code review workflow for team approvals

### 11.3 Git Integration

The save mutation includes `pushToGithub` and `forcePush` parameters,
suggesting Hex has native Git sync capabilities.

---

## 12. Magic / AI Features

### 12.1 Core System

**Directory:** `magic/`

| File | Purpose |
|------|---------|
| `MagicContext.tsx` | Magic state context & provider |
| `useCreateSmartEdit.ts` | Hook to trigger AI code generation |
| `MagicElement.tsx` | Inline AI suggestion UI |
| `MagicHotkeys.tsx` | Keyboard shortcuts for AI features |
| `MagicOnboardingPopover.tsx` | First-time AI feature intro |
| `MagicTooltipWrapper.tsx` | AI action tooltip |

### 12.2 How Magic Works

1. User triggers AI edit (hotkey, button, or inline prompt)
2. Client sends `getStreamingEditV2` GraphQL mutation with:
   - `cellId`, `kind` (edit type), `input` (prompt)
   - `customInstruction`, `traceback` (for error fixing)
   - `mentionedTableIds`, `mentionedDataframes` (context)
3. Server streams AI-generated code back via subscription
4. Client shows diff preview (pending magic event)
5. User accepts/rejects → `UPDATE_MAGIC_EVENT` AO
6. On accept: cell source replaced, optionally auto-run

**Magic Event States:** `PENDING` → `ACCEPTED` | `REJECTED` | `ERRORED`

### 12.3 Agent Chat

**Redux:** `agentChatSlice.ts`

A chat-based AI agent interface (separate from inline magic edits).
Likely supports multi-turn conversations for complex data tasks.

---

## 13. Data Connections

### 13.1 Supported Sources

From the UI and type definitions:

| Source | Connection Type |
|--------|----------------|
| Snowflake | Direct |
| PostgreSQL | Direct |
| BigQuery | OAuth |
| MySQL | Direct |
| Redshift | Direct |
| Athena | AWS |
| Databricks | OAuth |
| ClickHouse | Direct |
| dbt Semantic Layer | API |

### 13.2 Schema Browser

- `redux/slices/schemaTreeBrowserSlice.ts` — Lazy-loaded database schema tree
- `redux/slices/dataBrowserSlice.ts` — Data source browser UI state
- Schema tree supports: databases → schemas → tables → columns

---

## 14. MCP Apps SDK

**Directory:** `mcp-apps-sdk/`

A relatively new integration allowing Hex to serve as an MCP (Model Context
Protocol) tool provider:

| File | Purpose |
|------|---------|
| `HexAppWrapper.tsx` | Wrapper for MCP-compatible app rendering |
| `McpAppIdentifier.tsx` | MCP app identification component |
| `SearchProjectsRenderer.tsx` | Project search for MCP tools |
| `host-communicator/mcp-apps.tsx` | Host↔app communication layer |
| `host-communicator/openai-globals.ts` | OpenAI compatibility globals |
| `mcpTheme.tsx` | MCP-specific theming |
| `urlUtils.ts` | URL handling for MCP context |

This suggests Hex apps can be exposed as tools that AI agents (Claude, GPT,
etc.) can invoke via the MCP protocol.

---

## 15. Key File Index

### Core Architecture
| File | Purpose |
|------|---------|
| `app.tsx` | App entry, provider tree |
| `route/HexRoutes.tsx` | Main router |
| `views/LogicView.tsx` | Notebook editor page |
| `redux/store.ts` | Redux store (31 slices) |
| `atomic-operations/AtomicOperationControllerImpl.ts` | Multiplayer core |

### Cell System
| File | Purpose |
|------|---------|
| `components/cell/Cell.tsx` | Cell component |
| `components/cell/cellRegistry.tsx` | Cell type registry (18 types) |
| `components/cell/useAddCell.ts` | Cell creation |
| `components/cell/cell-container/SourceCellContainer.tsx` | Cell chrome (38KB) |
| `util/runCell.ts` | Cell execution logic |
| `hooks/cell/useRunCell.tsx` | Execution hook |
| `graph/getCellReferencesV3.ts` | Dependency extraction |

### State
| File | Purpose |
|------|---------|
| `redux/slices/hexVersionMPSlice.ts` | Cells + content state |
| `redux/slices/appSessionMPSlice.ts` | Runtime state |
| `util/projectContext.ts` | Project context provider |
| `util/sessionContext.ts` | Session context provider |

### Types
| File | Purpose |
|------|---------|
| `common/src/enums.ts` | All enums (CellType, KernelState, etc.) |
| `common/src/idTypeBrands.ts` | Branded ID types |
| `common/src/cell/cellTypeInputTypes.ts` | Cell I/O type compatibility |
| `common/src/compute/executionProfiler.ts` | Execution profiler |

---

## 16. Skeptical Notes & Open Questions

### What We Can See (Client Only)

- The **client-side architecture** is clear: React + Redux + Apollo + custom AO protocol.
- Cell types, rendering, state management, and UI flow are well-understood.
- The GraphQL schema is partially reconstructable from `.generated.ts` files.

### What We Cannot See

1. **Backend kernel infrastructure** — How are Jupyter kernels provisioned?
   Kubernetes pods? Lambda? The client only references kernel states and IDs.
   The "Minerva" executor is completely opaque.

2. **Query execution path** — SQL goes through the kernel, but the actual
   routing to Snowflake/Postgres/BigQuery is server-side. We see connection
   IDs but not the connection pool or proxy implementation.

3. **HISC (Hex Intelligent Smart Cache)** — Referenced in the execution
   profiler. Likely a server-side query result cache, but the eviction
   strategy and storage backend are unknown.

4. **Atomic Operations server** — We see the client protocol, but the server's
   conflict resolution, persistence, and broadcast mechanisms are hidden.
   It's unclear if this is built on top of something (Redis Streams? Kafka?
   PostgreSQL LISTEN/NOTIFY?) or is fully custom.

5. **AI/Magic backend** — The `getStreamingEditV2` mutation sends prompts
   to the server, but which LLM powers it (GPT-4? Claude? Custom fine-tune?)
   and how context is assembled is unknown.

6. **Multiplayer consistency** — The AO protocol handles optimistic updates
   with revision numbers, but the exact conflict resolution semantics
   (last-write-wins? merge? reject?) are server-side.

### Speculative Observations

- **Rspack over Webpack** — Hex recently switched to Rspack (visible in
  webpack runtime stubs). Suggests they're optimizing build times for a
  large codebase.

- **pnpm monorepo** — Source paths show `node_modules/.pnpm/` structure
  and `@hex/client`, `@hex/common` packages. Likely a turborepo or
  nx-style monorepo.

- **Blueprint UI** — Heavy use of `@blueprintjs/core` (Palantir's component
  library). Suggests enterprise DNA in the UI layer.

- **Monaco Editor** — Uses Monaco (VS Code's editor) for code cells.
  Visible in bundle analysis.

- **Lexical for rich text** — Text cells likely use Meta's Lexical editor
  (referenced in component names).

- **ag-Grid for tables** — Enterprise data grid library for table rendering.

- **Vega-Lite migration** — Two chart systems coexist: legacy `VEGA_CHART`
  and new `CHART`. The new system has 24+ chart type editors suggesting
  Hex is building a proprietary chart editor to replace Vega-Lite.

- **Component import system** — `COMPONENT_IMPORT` cells allow embedding
  one Hex project inside another. This is architecturally interesting —
  it means Hex projects are composable, not just standalone.

- **Explore as a separate mode** — Explore V2 is a full no-code data
  exploration environment, not just a cell type. It has its own atomic
  operations and state management. This dual-mode (code + no-code) design
  is similar to Observable's approach.

### Scale Indicators

- **218 bundle files + 1,173 chunks** = massive SPA
- **5,208 first-party source files** visible from home page alone
- **31 Redux slices** = complex state
- **18 cell types x 5 render modes = 90 cell renderer variants**
- **~14,741 total source entries** (including vendor) in just the home page chunks
- The full app (all routes) likely has 10,000+ first-party files

---

*Generated by source map extraction and static analysis of the Hex.tech
client bundle. No server-side code was accessed. All observations about
backend behavior are inferred from client-side code patterns.*
