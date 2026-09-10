---
name: tanstack-table
description: Data-table, server-pagination, and row-virtualization decisions for this project using TanStack Table v8 and Virtual v3. Use when adding or changing tables, large lists, or infinite scrolling.
license: Apache-2.0
metadata:
  author: m2
  version: '3.0'
---

# Tables and virtualization

TanStack Table and TanStack Virtual are independent headless libraries. Choose Table for its column, grouping, sorting, or filtering state model; choose Virtual only when measured rendering/scrolling needs windowing. Do not use row-count thresholds as a substitute for assessing the data source, row cost, and actual scrolling behavior.

## Existing implementation boundaries

- src/components/VirtualTable.tsx is the shared, used reference for semantic table row virtualization. It uses TanStack Virtual, requires getRowKey, owns the rendering window, and leaves request state to its caller.
- src/views/IntvMng/Analysis/components/ResultList.tsx uses TanStack Table with manual server pagination and appended rows; it is not virtualized. Its sticky columns, widths, caches, and near-end threshold are report-specific.
- src/views/IntvMng/Workbench/components/artifact/previews/SpreadsheetGrid.tsx virtualizes a static file preview. Its index key, fixed row estimate, and column resizing are not templates for changing business data.

Use a normal semantic table for bounded data or server pages that render smoothly. Add windowing only after confirming it addresses a real rendering cost. Simple lists do not need react-table merely because they have columns.

## Virtualization contract

- Bind the virtualizer to the exact element that actually scrolls. That element needs a resolvable constrained height: an explicit height, or a complete h-full, flex-1, min-h-0 ancestor chain.
- Use a stable domain identifier for changing entities: getRowId for TanStack Table, getItemKey for a virtualizer, and getRowKey for VirtualTable. An index is acceptable only for static, never-reordered preview rows.
- For semantic table row virtualization, preserve table, thead, tbody, th, and td semantics. Use tbody spacer rows above and below the virtual window; measure rows only when their height is genuinely dynamic.
- When separating header and body tables, share their column-width definition and synchronize horizontal scrolling. Scrollbar-gutter measurement is shared-component internals, not a page-level copy/paste pattern.

Do not absolutely position ordinary tr elements, create a nested competing scrollport, or switch to div elements merely because a UI looks spreadsheet-like. Use role=grid only when semantics genuinely change and complete two-dimensional keyboard navigation is implemented.

## Data ownership and controlled state

The virtualizer renders a viewport; it does not own pagination, filtering, sorting, retries, or API calls. A feature hook/page owns hasNextPage, loading and failure state, duplicate near-end protection, and reset behavior.

When filters or sort order change, clear prior pages, reset scroll position, and ensure an old response cannot append into the new query. manualPagination only declares a Table state model; it does not request data or implement sorting. Send the selected sorting/pagination criteria to the existing API boundary and treat server behavior explicitly.

## Semantics, accessibility, and verification

- Keep table headers as th. A sortable header control updates the controlled sorting state and aria-sort.
- Put row actions in focusable buttons or links. A tr with only onClick is not an accessible action.
- Ensure initial loading, empty state, append loading, and errors have visible and meaningful states.
- Test an added virtual/infinite table for initial load, empty state, one near-end load while a request is pending, stable item identity, reset after query changes, and narrow-width horizontal scrolling.

The current virtual and table components have no dedicated targeted tests. Add coverage with the feature rather than treating this absence as a license to copy undocumented behavior.
