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

## Phase 3: Final Profiling (After Optimization)

> Fill in after applying optimizations.

### Comparison summary

| Interaction | Baseline commit | Optimized commit | Improvement |
|-------------|-----------------|------------------|-------------|
| Sorting countries | 207.9ms | | |
| Searching for a country | 134.3ms | | |
| Selecting a different year | 206.3ms | | |
| Toggling columns | 181.5ms | | |

### Optimized profiling details

<!-- Add screenshots and metrics for each interaction after optimization -->
