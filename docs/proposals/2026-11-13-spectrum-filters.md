<!--
Status: PROPOSED — not yet merged into DESIGN.md / PLAN.md.
Origin: design discussion 2026-11-13, checked against Spectra main @48cacff and MsBackendSql @9b5f2fe.
Review: accept/reject each section, merge accepted text into DESIGN.md / PLAN.md, then mark this file MERGED.
-->

# DESIGN.md / PLAN.md patch — spectrum filters and peak-memory guard

Checked against Spectra `main` @48cacff (2026-10-30) and MsBackendSql @9b5f2fe.

Categories: **B** backend implementation (SQL or slot, never touches peaks) ·
**D** keep the Spectra/MsBackend default · **E** stop and point to `export()` ·
**S** small data only (guarded, §8.3).

---

## 5.2 Methods — changes

**New slot `msLevel`** (integer, length `n`): read in `backendInitialize()` in
the same query as `peak_count`, subset in `extractByIndex()`, concatenated in
`backendMerge()`, checked by validity. Cost 4 bytes per spectrum, like
`peakCount`. `msLevel()` and `spectraData(, "msLevel")` return the slot;
`$<-` on `msLevel` replaces the slot.

Replace the row "`filterMsLevel`, `filterRt`, … Not overridden" by:

| Method | Cat | Implementation |
|---|---|---|
| `uniqueMsLevels` | B | `unique(object@msLevel)`, no query. Every peak-level filter calls it twice (default `msLevel.` and `.check_ms_level()`), so this must cost nothing. Do not copy MsBackendSql: its `SELECT DISTINCT` ignores the current subset. |
| `filterMsLevel` | B | `object[object@msLevel %in% msLevel]`, no query. |
| `filterRt` | B | SQL `"msLevel" IN (…) AND "rtime" BETWEEN ? AND ?` (uses `idx_spectrum_mslevel_rtime`; without `msLevel.` the IN list is `uniqueMsLevels()`). With `msLevel.`, spectra of other levels are kept via the slot, as in the default. |
| `filterPrecursorMzRange` | B | SQL `"precursorMz" BETWEEN ? AND ?` (`idx_spectrum_precursormz`). |
| `filterPrecursorMz` (deprecated) | D | Spectra calls `filterPrecursorMzRange(backend)` → B. |
| `filterPrecursorMzValues` | B | SQL: one `BETWEEN` window per value (`mz ± (tolerance + ppm)`) joined by `OR`, index used. More than 1000 values → D (one column read). |
| `filterDataOrigin` | B | SQL `"dataOrigin" IN (…)` returning id and value; reorder by `match()` when the request is unsorted, as the default does. |
| `filterDataStorage` | D | `dataStorage()` is `rep(dbfile, n)`; no query anyway. |
| `filterPolarity` | B | SQL `"polarity" IN (…)`. |
| `filterPrecursorCharge` | B | SQL `"precursorCharge" IN (…)`. |
| `filterIsolationWindow` | B | SQL `"isolationWindowLowerMz" <= ? AND "isolationWindowUpperMz" >= ?`. |
| `filterAcquisitionNum` | B | **Required**: the MsBackend default stops. Semantics of MsBackendMemory: within the selected files, keep `acquisitionNum %in% n`; spectra of other files are kept. SQL `"acquisitionNum" IN (…) OR NOT (<file condition>)`; `dataStorage` equal to `dbfile` selects all spectra. |
| `filterPrecursorScan` | D | Recursive parent/child walk per `dataOrigin` in R on three columns. A recursive CTE is for §11. |
| `filterRanges` | B | SQL, one `BETWEEN` per variable joined by `AND`/`OR`; numeric columns only (`r_class` integer/numeric). NA rule copied from the default (`rowSums(na.rm = FALSE)`): a NULL in any listed variable drops the row, **also for `match = "any"`**, so add `IS NOT NULL` terms. |
| `filterValues` | D | The default converts values to ranges and calls `filterRanges()` → B. |
| `filterEmptySpectra` | B | Backend method: `object[object@peakCount > 0L]`. The Spectra method never reaches it (it calls `lengths(sps)`), see §8.3. |

**Shared helper `.sql_filter(object, where, params, vars)`** for all SQL rows:

1. Empty filter argument or zero-length object → return `object`, no connection.
2. Any variable in `vars` cached locally (`$<-`) or not a database column →
   `callNextMethod()` (default on the R values). Same rule as MsBackendSql.
3. `SELECT spectrum_id_ FROM spectrum WHERE (<where>) AND spectrum_id_
   BETWEEN <min id> AND <max id>`, values always bound as parameters,
   identifiers quoted. The current ids are never sent as an `IN` list.
4. `extractByIndex(object, which(object@spectraIds %in% hits))`: current order
   and duplicates are kept, exactly as `object[logical]` in the default.
5. NULL never matches (same as `which()` on `NA`), except the `filterRanges`
   rule above.

Filters always test **stored** spectrum values (or cached ones), never the
processed peaks: `filterRanges(sps, "totIonCurrent", …)` after
`filterIntensity()` uses the stored TIC, as with every backend (§8.1).

Other §5.2 rows changed:

| Method | Change |
|---|---|
| `backendParallelFactor` | `.chunk_factor(object@peakCount)`, but `factor()` when the selection fits in one chunk, so small objects skip the chunked path. |
| `peaksData`, `mz`, `intensity`, `spectraData` with peak columns | Pass guard G1 (§8.3) before any SQL. |
| `$<-`, `peaksData<-`, `spectraData<-` on `mz`/`intensity` | E: stop, message names `export()`. |

---

## 8.2 Three layers of state — reversibility (replace the text under the table)

The first row of the table becomes "backend slots `spectraIds`, `peakStart`,
`peakCount`, `msLevel`". The rest of the table is unchanged.

Every spectrum-level filter, SQL or default, does the same thing: it computes a
set of positions and calls `extractByIndex()`. It writes nothing to the
database. The new object differs from the old one only in four integer/numeric
vectors of length `n`. Because R copies on modify, the object from before the
filter is untouched. Keeping it costs about 20 bytes per spectrum, no peaks.
`reset()` reopens the selection from the database: all spectra, cache dropped,
processing queue emptied (Spectra's `reset()` clears the queue and calls
`reset(backend)`). Results are made permanent only by `export()` to a new file.
Undoing only the last step is still out of scope. Users keep the previous object
for that.

---

## 8.3 Peak-level functions: memory classes (new)

| Class | Functions | Memory | Rule |
|---|---|---|---|
| 1. One summary per chunk | `lengths`, `isEmpty`, `ionCount`, `tic(initial = FALSE)`, Spectra `filterEmptySpectra`, `containsMz`, `containsNeutralLoss`, `entropy`, `isCentroided`, `bin()` without `breaks` (m/z range pass), `estimatePrecursorIntensity`, `chunkapply()` with summary `FUN`, `export()` | one chunk + O(n) result | Allowed on any size; slow only (full peak scan). |
| 2. Returns peaks | `peaksData`, `mz`, `intensity`, `$mz`, `$intensity`, `spectraData()` with peak columns, `asDataFrame`, `longForm`, `as.list`, `combineSpectra`, `setBackend(sps, MsBackendMemory())` | O(P) result | S: small data or a subset only. |
| 2b. Quadratic result | `compareSpectra` | O(n·m) matrix | S: document, subset first. |
| Writes peaks | `applyProcessing` (Spectra already stops for read-only backends), `peaksData<-`, `setBackend(x, MsBackendLite())` | — | E. |

**Class 1 gap.** Spectra's `lengths()` takes the chunked path whenever the
chunk factor is non-empty, **even with an empty queue**
(`if (length(x@processingQueue) || length(f))`). So `filterEmptySpectra(sps)`
on an unprocessed large object scans all peaks. Mitigations: the
single-chunk `factor()` above; the documented shortcut `sps[sps$peaksCount > 0]`
(valid only with an empty queue); upstream issue U1 below.

**Class 2 guards.**

- **G1, single read (enforced in the backend).** `.fetch_peaks()` sums
  `peakCount[i]` before querying. Above `getOption("MsBackendLite.maxPeaks",
  5e7)` (about 800 MB) it stops with the size and three alternatives: subset
  first, `chunkapply()` with a summary function, `export()`.
- **G2, chunked reads.** `backendParallelFactor()` keeps each read at or below
  the chunk budget (default 1e6 peaks), so Spectra's chunked reads pass G1.
- **G3, accumulation (the gap).** In `.peaksapply()` Spectra reads chunk by
  chunk and then `unsplit()`s the results. Class 2 functions therefore build
  the full O(P) result although every single read is small. The backend only
  sees separate `split()` pieces and cannot tell whether the caller keeps
  peaks or a sum. Inspecting `sys.calls()` or a shared counter environment are
  rejected as fragile. Measures:
  - U2, upstream: a generic `backendMaxPeaks(object)` (default `Inf`), checked
    by Spectra's class 2 functions against `sum(lengths(object@backend))`
    before `.peaksapply()`. The stored count is an upper bound and costs
    nothing here. Other backends are unaffected.
  - Until then: `show()` prints the in-memory size of all peaks; the
    documentation and vignette say "subset, then read".
  - User-side accumulation (a loop that `c()`s chunks) cannot be guarded.
    It is documented only.

---

## 12. Known limitations (additions)

- Spectra-level `lengths()`/`isEmpty()`/`filterEmptySpectra()` scan peaks on
  multi-chunk objects even without processing (U1).
- Class 2 accumulation is guarded only per read until U2 exists.
- SQL filters use the stored values; locally cached variables fall back to R.
- `filterPrecursorScan`, `filterValues` (via `filterRanges`),
  `filterDataStorage` and `filterPrecursorMz` use defaults or delegation.
- Unindexed filters (`polarity`, `precursorCharge`, `dataOrigin`, isolation
  window, `filterRanges`) scan the `spectrum` table. They are still faster
  than the default, which reads the column into R.

---

## PLAN.md — new milestones (after the backend-core milestone)

**F1 msLevel slot.** Slot, `uniqueMsLevels`, `filterMsLevel`, backend
`filterEmptySpectra`, `$<-` on `msLevel`. Done when: results identical to
MsBackendMemory on the test data; a peak-level filter triggers no
`msLevel` query.

**F2 SQL filters.** `.sql_filter()` and the B rows in order: `filterRt`,
`filterPrecursorMzRange`, `filterPrecursorMzValues`, `filterDataOrigin`,
`filterAcquisitionNum`, `filterPolarity`, `filterPrecursorCharge`,
`filterIsolationWindow`, `filterRanges`. One PR per two to three filters.
Done when, for each filter: identical to MsBackendMemory including NA,
unsorted input, subset order and duplicates; cached-variable fallback;
zero-length object opens no connection; `EXPLAIN QUERY PLAN` shows index use
where an index exists.

**F3 Memory guard.** G1 with option and message; single-chunk
`backendParallelFactor()`; E messages. Done when: an over-limit
`peaksData(be)` stops before SQL; a chunked `mz(sps)` above the limit is
allowed; `show()` prints the size.

**F4 Benchmarks (MsBench).** Default vs B for every filter at 1e6 and 1e7
spectra; the cost of a peak-level filter before and after F1; flat R memory
for class 1 functions on a database larger than RAM.

**F5 Upstream.** Issues and PRs to Spectra: U1 (`lengths()`/`isEmpty()` use
the backend when the queue is empty), U2 (`backendMaxPeaks()`).
