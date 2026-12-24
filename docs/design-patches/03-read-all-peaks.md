# DESIGN.md / PLAN.md patch 3 — functions that read all peaks

Checked against Spectra `main` @48cacff. Continues patches 1–2: categories
**B** (backend, SQL) · **D** (Spectra default) · **E** (stop, point to
`export()`) · **S** (small data only); guards G1–G3; upstream U1–U4; milestones
F1–F9.

---

## 8.5 Functions that read all peaks (new)

### What the source says

- Only two of these functions reach a backend method: `lengths()` (queue and
  chunk factor both empty) and `longForm()` (queue empty). `isEmpty()`,
  `ionCount()` and `isCentroided()` scan all peaks even with an empty queue.
  SQL can therefore act only inside the backend's peak read (predicates,
  §8.4), in a direct backend call, or after U1.
- With a non-empty queue the current peaks exist only after R functions have
  run. No SQL aggregate can replace that. Those calls stay D.
- E cannot be attached to a function. The backend is not told which function
  is reading; it can stop only a read that it sees in full (G1).

### Memory classes

| Class | Held in memory | Rule |
|---|---|---|
| 1 | one chunk, then one value per spectrum | any size; slow (full scan) |
| 1f | all peaks of one file or partition, then one value per spectrum | any size if one file fits |
| 2 | all peaks of the selection | small data only |
| 2b | n × m values | small data only |

### Decision per function

| Function | Class | Cat | Read path and design |
|---|---|---|---|
| `lengths` | 1 | B in the backend, else D | Backend: `peakCount`, or SQL `COUNT` with predicates (F6). `Spectra`: scan when the queue is not empty, and on multi-chunk objects (U1). |
| `isEmpty` | 1 | same | Backend: from `lengths()`. `Spectra` always scans. |
| `ionCount` | 1 | same | Backend: `totIonCurrent`, or R `sum()` per chunk with predicates. `Spectra` always scans. |
| `isCentroided` | 1 | D | Heuristic on the peaks, always scans. Import rejects profile data, so the answer is known. |
| `entropy` | 1 | D | |
| `containsMz` | 1 | D; B deferred | Three obstacles to SQL: matching uses `closest()` (the boundary problem of `filterMzValues`), source databases have no m/z index, and Spectra never calls the backend. With the opt-in index it is one index range scan, mapped to spectra through `peakStart`. Planned with XIC. |
| `bin` | 1, then lazy | D | Without `breaks`: one scan for the m/z range, then a queue step. Passing `breaks` (range from `sps$lowMZ`, `sps$highMZ`) skips the scan. |
| `estimatePrecursorIntensity` | 1f | D | All MS1 peaks of one `dataOrigin` in a single read. G1 applies per file. |
| `precursorPurity` | 1f | D | Per file, `peaksData()` of the parent MS1 spectrum **repeated once per MS2 spectrum**, chunked, so G1 does not see it. Handled in `.fetch_peaks()` (§5.2). |
| `containsNeutralLoss` | 2 inside | S, or chunked | Calls `mz()` on the whole object (a `TODO` in the source). Run it through `chunkapply()`. U5. |
| `spectrapply` | by `FUN` | D | Default: one group per spectrum, so n `Spectra` objects and n queries. Always pass `chunkSize`. |
| `chunkapply` | by `FUN` | D | The recommended tool. `FUN` returns one value per spectrum: class 1. `FUN` returns peaks: class 2, unguarded. Chunks count spectra (default 1000); `chunks = processingChunkFactor(sps)` uses the peak budget. |
| `longForm` | 2 | S | Queue empty: the backend method is called once, unchunked, so G1 covers the whole request. Queue not empty: chunked (case b below). Large data: SQL on `peak_long`. |
| `asDataFrame` | 2 | S | Reads all peaks twice and repeats every spectra variable per peak. Same alternative. |
| `computeMzDeltas`, `plotMzDelta` | 2 | S | `peaksData()` of all MS2 spectra. Use a sample. |
| `combineSpectra` | 2 | S | Spectra moves a read-only backend to `MsBackendMemory` and reads each partition `p` in one read. The default `p = dataStorage` is one partition, the whole object: G1 decides. `p = sps$dataOrigin` reads per file; the result stays in memory. Large data: F13. |
| `compareSpectra` | 2b | S | `x, y`: blocks of 10 000 spectra, one read each (G1); result 8·n·m bytes. `x` alone: roughly 20·n² bytes and n(n+1)/2 single-spectrum queries. Subset, `setBackend(sub, MsBackendMemory())`, then compare. |
| `plotSpectra`, `plotSpectraMirror` | 2 | S | One read per spectrum. |
| `plotSpectraOverlay` | 2 | S | Full `mz()` and `intensity()`. |

**Stored shortcuts.** While the queue and `peakFilter` are empty, the stored
columns give the answer with one column query: `sps$peaksCount`,
`sps$peaksCount == 0`, `tic(sps)`, `sps$lowMZ`, `sps$highMZ`.

### Protection for class 2 (replaces G3 in §8.3)

| Case | What the backend sees | Guard |
|---|---|---|
| a. Single read | the whole request | G1, enforced |
| b. Spectra reads chunks and joins them with `unsplit()` | chunks within the budget, the same for class 1 and class 2 | none in the backend |
| c. User code keeps the results; n × m matrix | nothing | none |

- **Case a**: direct backend calls, single-chunk objects, `longForm` (empty
  queue), `combineSpectra`, `estimatePrecursorIntensity`, `compareSpectra`
  blocks. The G1 message names the next step: subset, `chunkapply()` with a
  summary function, `export()`, or `p = sps$dataOrigin`.
- **Case b**: `peaksData`, `mz`, `intensity`, `spectraData` with peak columns,
  `longForm` (queue); through them `asDataFrame`, `computeMzDeltas`,
  `containsNeutralLoss`, `plotSpectraOverlay`, `precursorPurity`. A user-set
  `processingChunkSize()` replaces the peak budget by a spectrum count; G1
  still caps each read.
- **U2, located.** Every case b function enters through five Spectra methods:
  `peaksData`, `mz`, `intensity`, `spectraData`, `longForm`. Class 1 functions
  call the internal `.peaksapply()` with a summary function instead. One check
  of `sum(lengths(backend))` against `backendMaxPeaks()` in those five methods
  closes case b and leaves class 1 untouched.
- **Backstop for b and c.** Base R `mem.maxVSize()` limits the vector heap.
  Accumulation then ends in an R error instead of swapping. The limit is
  session-wide, so the package never sets it. The vignette recommends a value
  below physical RAM.
- **Somewhere to go.** `export()` writes a filtered or processed result to a
  new database, one chunk in memory. Long tables come from SQL on `peak_long`.
- Rejected: switching chunking off above the limit so that G1 fires. It would
  stop class 1 as well.

### Reversibility

None of these functions changes state. Each reads the current state of the
four layers (selection, cache, SQL predicates, queue) and returns a value. The
backend keeps no peak-derived result: it is not told when the queue changes,
so a kept value would go stale. After `reset()`, `dropPeaksFilter()` or a
return to an earlier object, calling the function again gives the values of
that state. Two exceptions. `bin()` adds one queue step, undone by the
previous object or `reset()`. `combineSpectra()` returns a new in-memory
object that no longer points to the database; the source object is unchanged.
A result stored as a spectra variable (`sps$n <- lengths(sps)`) is a snapshot
in the cache layer: later filters do not update it, and `reset()` drops it.

---

## 5.2 Methods — changes

| Method | Change |
|---|---|
| `lengths`, `isEmpty`, `ionCount` | Add: reached from a `Spectra` only as described in §8.5. They serve direct backend use and U1. |
| `longForm` | Default kept. It calls `spectraData()` with peak columns, which passes G1. |
| `.fetch_peaks()` | Repeated spectrum ids are read once and the list reuses the same matrix (R shares it until it is modified). G1 counts distinct spectra. `precursorPurity` then holds one file's MS1 peaks while the queue is empty. |
| `isCentroided`, `entropy`, `containsMz`, `compareSpectra`, `combineSpectra` | No backend method. |
| G1 message | Next steps by case (§8.5). |

## 8.3 — corrections to patch 1

`containsNeutralLoss` is class 2 inside and `estimatePrecursorIntensity` is
class 1f; both were listed as class 1. `chunkapply()` is class 1 only when
`FUN` returns one value per spectrum.

## 12. Known limitations (additions)

- With a non-empty queue every class 1 function is a full peak scan. Nothing
  is cached.
- `isEmpty()`, `ionCount()` and `isCentroided()` scan even with an empty queue
  (U1).
- Class 2 through Spectra's accessors is unguarded until U2. Accumulation in
  user code always is.
- `compareSpectra`, `combineSpectra`, `computeMzDeltas`, `asDataFrame`,
  `longForm` and plotting need a subset that fits in memory.
- `containsMz` has no SQL path in the first version.
- `precursorPurity` with a non-empty queue copies the repeated MS1 spectra.

---

## PLAN.md — new milestones (after F9)

**F10 Read-all tests.** For every class 1 and 1f function: `identical()` to
MsBackendMemory with an empty queue, with predicates and with a queue; the
number of peak queries equals the number of chunks;
`chunkapply(sps, containsNeutralLoss)` equals the direct call.

**F11 Guards.** G1 messages by case; G1 on distinct spectra; shared matrices
for repeated ids. Done when: `combineSpectra()` with the default `p`,
`longForm()` with an empty queue and an oversized
`estimatePrecursorIntensity()` stop before SQL with the right message;
`precursorPurity()` memory stays near one file's MS1 peaks; the
`mem.maxVSize()` behaviour is confirmed on Linux, macOS and Windows.

**F12 Documentation.** Vignette section "Functions that read all peaks": the
§8.5 table, the stored shortcuts, `chunkapply()` patterns, "subset →
`MsBackendMemory` → compare or plot", the backstop.

**F13 Deferred; each needs a benchmark first.** SQL `containsMz` on a database
with the m/z index (with XIC). Chunk-wise `export(chunkFUN = )` with chunk
borders aligned to a grouping factor, for `combineSpectra` on large data.

**F4/F9, added.** Scan time per 1e9 peaks for class 1; R peak memory per file
for class 1f.

**F5, added.** U1 also covers `ionCount()`. U2 names the five entry points.
U5: `containsNeutralLoss()` through `.peaksapply()`.
