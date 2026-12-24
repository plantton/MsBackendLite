# DESIGN.md / PLAN.md patch 2 — peak-level filters and processing

Checked against Spectra `main` @48cacff and MsCoreUtils `main`. Continues
patch 1: categories **B** (backend, SQL) · **D** (Spectra default: queue, R per
chunk) · **E** · **S**; guards G1–G3; upstream U1–U2; milestones F1–F5.

---

## 8.4 Peak-level filters and processing (new)

### What the source says

- All 15 functions only call `addProcessing()`. The backend is not called and
  cannot refuse them. E and S therefore cannot be attached to these functions;
  they stay attached to the read functions (§8.3).
- Every Spectra read ends in `peaksData(<backend chunk>)`, then the queue runs
  on the result. `ionCount()` and `isEmpty()` always take this path;
  `lengths()`, `mz()`, `intensity()` and `peaksData()` take it unless the queue
  and the chunk factor are both empty.
- So a filter stored **in the backend** reaches every Spectra function without
  changing Spectra, and it always runs before the queue.

### Ways to connect

| # | Approach | Decision |
|---|---|---|
| 1 | Spectra default (queue) | Kept for all 15 functions; always correct. |
| 2 | Predicate list in the backend, applied in the `WHERE` of every peak read | **Recommended** for peak-wise filters. |
| 3 | Upstream: Spectra's filter methods hand the call to the backend when the queue is empty (U3) | Proposed. Makes 2 invisible to users. |
| 4 | Translate the queue into SQL by recognising `ProcessingStep@FUN` | Rejected: depends on unexported Spectra functions. |
| 5 | Subclass of `Spectra` | Rejected: every function that rebuilds a `Spectra` loses the class. |
| 6 | `export()` to a new database | For fixing a result, not for filtering. |

Entry points for 2: backend methods `filterIntensity()` and `filterMzRange()`
(ProtGenerics generics; no `MsBackend` method exists), usable before
`Spectra(be)`; and one exported function
`filterPeaksSql(sps, intensity, mz, keep, msLevel.)` for an existing `Spectra`.
It reads `sps@processingQueue` and assigns `sps@backend` (Spectra has no
exported accessor; U3 removes this).

**Order rule.** Predicates run before the queue, so SQL is used only while the
queue is empty. Otherwise `filterPeaksSql()` calls the Spectra function instead
(same result, R per chunk) and says so.

**What SQL gains.** `peak` has no m/z or intensity index, so SQLite still scans
the same rowid ranges (tested: the plan stays
`SEARCH peak USING INTEGER PRIMARY KEY`). Disk reads do not drop. Removed peaks
never enter R, and counts need no transfer at all.

### Decision per function

| Function | Peak-wise on stored values | Cat | Implementation |
|---|---|---|---|
| `filterIntensity` (numeric) | yes | B | `intensity BETWEEN ? AND ?` |
| `filterIntensity` (function) | no, needs the whole spectrum | D | |
| `filterMzRange` | yes | B | `mz BETWEEN ? AND ?`; `NOT` for `keep = FALSE` |
| `filterPeaksRanges` | yes | B, phase 2 | Spectra-variable ranges resolved per spectrum in R; peak ranges as `OR` of `AND`-ed `BETWEEN` |
| `filterPrecursorPeaks(mz = ">=")` | yes, bound per spectrum | B, phase 2 | Bound computed in R with Spectra's formula, joined from a temp table (tested: allowed on a read-only connection) |
| `filterPrecursorPeaks(mz = "==")`, `filterMzValues` | yes, but through `closest()`: `tolerance + ppm(peak m/z) + sqrt(eps)` | D | B only if phase 2 tests give identical peaks at the boundaries |
| `filterFourierTransformArtefacts` | no, neighbours | D | |
| `filterNoisePeaks` | no, quantile per spectrum | D | |
| `pickPeaks`, `smooth` | no, neighbours; change values | D | |
| `replaceIntensitiesBelow` | changes values; needs `centroided` | D | |
| `combinePeaks`, `deisotopeSpectra`, `reduceSpectra` | no, peak groups | D | |
| `scalePeaks` | no, sum or max per spectrum | D | |
| `shiftPeaks` | changes m/z | D | |

> Open point: the D classification of `filterIntensity` (function form) was not
> checked against `.peaks_filter_intensity_function` in the source. Verify
> before implementing.

D functions are lazy and cost nothing when called; the cost comes at read time
(§8.3). On very large data, run them once through `export()` (streamed, one
chunk in memory). The new database has an empty queue, so B filters apply
again.

---

## 5.2 Methods — changes

Rule 5 becomes: the backend's only peak-level state is the slot `peakFilter`;
the database is never modified.

| Method | Change |
|---|---|
| slot `peakFilter` | List of predicates (`variable`, `lower`, `upper`, `keep`, `msLevel`), empty by default. Kept by `extractByIndex()`, cleared by `reset()`, must be identical in `backendMerge()`, printed by `show()`, written to `processing_log` by `export()`. |
| `.fetch_peaks()` | Predicates are added to the rowid range query. Bounds are bound as REAL parameters, never pasted as text; an infinite bound drops its term. `peak_id_` is also selected and rows are assigned to spectra with `findInterval()` on `peakStart`. `msLevel` restrictions are resolved at read time from the `msLevel` slot (Spectra also evaluates them at read time); one query per group of spectra with the same predicates. |
| `lengths` | No predicates: `peakCount`. With predicates: SQL `COUNT` per spectrum (`LEFT JOIN`, 0 for empty). Exact, no peaks transferred. |
| `isEmpty`, backend `filterEmptySpectra` | From `lengths()`. |
| `ionCount`, `tic(initial = FALSE)` | No predicates: `totIonCurrent`. With predicates: `sum()` in R over the fetched intensities, per chunk. Never SQL `SUM()`: SQLite uses compensated summation (tested: 1e16, 1, 1, −1e16 gives 2; a plain double sum gives 0). |
| `backendParallelFactor` | Unchanged; stored counts are an upper bound. |
| `filterIntensity`, `filterMzRange` | New backend methods: append a predicate. |
| `filterPeaksSql()`, `dropPeaksFilter()` | New exported functions. |

---

## 8.1 — one more row in the example

| Step | `lengths()` | `ionCount()` | `sps$peaksCount` |
|---|---|---|---|
| `filterPeaksSql(sps, intensity = c(10, Inf))` | 3, 0, 2 | 80, 0, 102 | 3, 0, 5 |

**Equality with MsBackendMemory.** Spectra computes `lengths()`, `ionCount()`
and `isEmpty()` itself from the peaks the backend returns. They are identical
when the backend returns the same rows in the same order. For B this holds
because `MsCoreUtils::between()` is inclusive at both ends like SQL `BETWEEN`,
both compare the same IEEE doubles, I7 excludes NA, and sums are taken in R.
Tests use `identical()` against MsBackendMemory with the Spectra function.

---

## 8.2 Four layers of state (replaces the table and the text)

| Layer | Where | Changed by | Undone by |
|---|---|---|---|
| selected spectra, order | backend slots | `[`, spectrum filters | previous object, `reset()` |
| cached variables | MsBackendCached | `sps$x <- value` | `reset()` |
| SQL peak predicates | slot `peakFilter` | `filterPeaksSql()`, backend methods | `dropPeaksFilter()`, `reset()` |
| peak processing | Spectra queue | Spectra functions | previous object, `reset()` |

**Reversibility.** No layer writes to the database. A predicate is five small
values in the R object and is applied only when peaks are read. Predicates are
a conjunction that runs before the queue, so removing the last one gives
exactly the object that never had it, whatever subsetting or queue steps came
later. `dropPeaksFilter()` is therefore an exact one-step undo for this layer
(it can also remove any other predicate). The queue lives in Spectra and the
backend is not told about additions, so an undo that follows the order of all
steps across layers cannot be built in the backend. For selections and queue
steps the undo is the previous object: R copies on modify, and keeping it costs
about 20 bytes per spectrum, no peaks. `reset()` on the `Spectra` empties the
queue and calls `reset()` on the backend, which restores all spectra and
clears the cache and `peakFilter`.

---

## 8.3 — additions

- Classes 1 (one summary per chunk: memory-safe, slow) and 2 (returns peaks:
  the result accumulates) are unchanged. Adding or removing a filter reads
  nothing.
- **G1.** The stored count is an upper bound. Over the limit with predicates
  present: run the exact SQL `COUNT` before refusing.
- **G2.** D filters do not lower chunk memory: the full chunk is read, then
  reduced. B filters do.
- **G3 (the gap).** Unchanged in kind. Spectra joins the chunks outside the
  backend, and the backend cannot tell a class 2 caller from a class 1 caller.
  B narrows the gap (only surviving peaks accumulate); D does not narrow what
  is read. U2 closes it; with predicates the backend reports the exact count.
  Until then: `show()` prints the size, and large results go through
  `export()`.
- U1 gains: with an empty queue `lengths(sps)` becomes one SQL `COUNT`.

---

## 12. Known limitations (additions)

- Spectra's own filter functions always use the queue; SQL needs
  `filterPeaksSql()` until U3.
- SQL only while the queue is empty.
- No peak index: a B filter scans all selected peaks; the gain is on the R
  side.
- `filterMzValues` and `filterPrecursorPeaks(mz = "==")` stay D until proven
  identical.
- One-step undo exists only for SQL predicates.

---

## PLAN.md — new milestones (after F5)

**F6 Predicate layer.** Slot, validity, `.fetch_peaks()`, `lengths`,
`isEmpty`, `ionCount`, `show`, `reset`, `backendMerge`, `export`. Done when:
for random data with bounds equal to peak values, empty spectra, fully
filtered spectra, `msLevel.` subsets, `keep = FALSE`, duplicated and unordered
selections, `peaksData`, `lengths`, `ionCount` and `isEmpty` are `identical()`
to MsBackendMemory; the database checksum is unchanged.

**F7 Entry points and undo.** Backend `filterIntensity`, `filterMzRange`;
`filterPeaksSql()` with the fallback when the queue is not empty;
`dropPeaksFilter()`. Done when: a drop after later subsetting and queue steps
equals the object built without that predicate; `reset()` restores the opened
state.

**F8 Phase 2 predicates.** `filterPeaksRanges`, `filterPrecursorPeaks(">=")`;
the `closest()`-based filters only if the boundary tests pass.

**F9 Benchmarks (MsBench).** B against D at 10, 50 and 90 % removed peaks:
time, R peak memory, bytes read.

**F5, added.** U3: Spectra's `filterIntensity()` and `filterMzRange()` call the
backend method when the queue is empty and the backend supports it. U4: an
exported way to drop the last queue step.
