# Performance Report

## Environment

- **Mode:** Development (`npm run dev`)
- **Browser:** Chrome
- **React DevTools:** Profiler tab (Flamegraph view)

---

## Phase 1: Initial Profiling (Baseline)

### Observations

Before optimization, every interaction triggers a full re-render of the `App` component. The flame charts consistently show `CountryList` as the main bottleneck — it re-renders all country cards even when only a single item is visible (e.g. during search). Child components under `CountryList` form a dense row of bars, indicating unnecessary re-renders across the entire list.

---

### 1. Sorting countries

| Metric | Value |
|--------|-------|
| Commit duration | 207.9ms |
| Render duration | 207.9ms |

**Flame chart:**

![Sorting - flame chart](./public/screenshots/before-sort.png)

**Notes:** `App` caused the update (14.9ms self). `CountryList` accounts for 178.4ms of the total render time. Hundreds of `CountryCard` children re-render on every sort change.

---

### 2. Searching for a country

| Metric | Value |
|--------|-------|
| Commit duration | 134.3ms |
| Render duration | 134.3ms |

**Flame chart:**

![Search - flame chart](./public/screenshots/before-search.png)

**Notes:** `App` caused the update (15.3ms self). `CountryList` takes 101.6ms despite only one country ("Egypt") being visible — all list items are still rendered.

---

### 3. Selecting a different year

| Metric | Value |
|--------|-------|
| Commit duration | 206.3ms |
| Render duration | 206.3ms |

**Flame chart:**

![Year change - flame chart](./public/screenshots/before-year.png)

**Notes:** `App` caused the update (11.6ms self). `CountryList` accounts for 179.4ms (37.3ms self). Every country card and its `DataTable` re-render on year change.

---

### 4. Toggling columns

| Metric | Value |
|--------|-------|
| Commit duration | 181.5ms |
| Render duration | 181.5ms |

**Flame chart:**

![Column toggle - flame chart](./public/screenshots/before-columns.png)

**Notes:** `App` caused the update (8.2ms self). `CountryList` accounts for 158.7ms (33.4ms self). Column toggle re-renders the entire country list and all nested tables.

---

## Phase 2: Optimizations Applied

| Technique | Where |
|-----------|-------|
| `useMemo` | Filtered/sorted country list, `rowProps` for virtualized list |
| `useCallback` | All event handlers in `App` |
| `React.memo` | `CountryList`, `CountryCard`, `DataTable`, `SearchBar`, `YearSelector`, `ColumnModal` |
| Stable `key` props | `country.id` in list, `column` name in table rows |
| Virtualization | `react-window` `List` in `CountryList` |

---

## Phase 3: Final Profiling (After Optimization)

### Observations

After optimization, render duration dropped by **69–83%** across all interactions. The flame charts now show only a handful of visible `CountryCard` components instead of hundreds. Memoized components appear as `(Memo)` in the profiler — `SearchBar` and `YearSelector` no longer re-render when unrelated state changes. Virtualization limits DOM nodes to visible rows only (~12 cards instead of the full dataset).

---

### Comparison summary

| Interaction | Baseline render | Optimized render | Improvement |
|-------------|-----------------|------------------|-------------|
| Sorting countries | 207.9ms | 47.8ms | **77.0%** |
| Searching for a country | 134.3ms | 41.6ms | **69.0%** |
| Selecting a different year | 206.3ms | 41.5ms | **79.9%** |
| Toggling columns | 181.5ms | 30.1ms | **83.4%** |

> Improvement = `(baseline − optimized) / baseline × 100`

---

### 1. Sorting countries

| Metric | Baseline | Optimized |
|--------|----------|-----------|
| Commit duration | 207.9ms | 47.8ms |
| Render duration | 207.9ms | 47.8ms |

**Flame chart:**

![Sorting - optimized flame chart](./public/screenshots/after-sort.png)

**Notes:** `App` (8.9ms self). `CountryList (Memo)` takes 25.9ms — only ~12 visible cards rendered via virtualization instead of the entire dataset.

---

### 2. Searching for a country

| Metric | Baseline | Optimized |
|--------|----------|-----------|
| Commit duration | 134.3ms | 41.6ms |
| Render duration | 134.3ms | 41.6ms |

**Flame chart:**

![Search - optimized flame chart](./public/screenshots/after-search.png)

**Notes:** `App` (10.3ms self). `CountryList (Memo)` takes 20ms with a single visible `CountryCard` — previously all items were rendered even when filtered to one result.

---

### 3. Selecting a different year

| Metric | Baseline | Optimized |
|--------|----------|-----------|
| Commit duration | 206.3ms | 41.5ms |
| Render duration | 206.3ms | 41.5ms |

**Flame chart:**

![Year change - optimized flame chart](./public/screenshots/after-year.png)

**Notes:** `App` (11ms self). `CountryList (Memo)` takes 16.5ms. Only visible cards re-render; memoized cards with unchanged props are skipped.

---

### 4. Toggling columns

| Metric | Baseline | Optimized |
|--------|----------|-----------|
| Commit duration | 181.5ms | 30.1ms |
| Render duration | 181.5ms | 30.1ms |

**Flame chart:**

![Column toggle - optimized flame chart](./public/screenshots/after-columns.png)

**Notes:** `App` (9.3ms self). `CountryList (Memo)` takes 16.3ms — largest improvement (83.4%) thanks to virtualization combined with `React.memo` on `DataTable` and `CountryCard`.
