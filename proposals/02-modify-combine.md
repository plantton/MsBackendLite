# DESIGN.md / PLAN.md patch — modifying and combining methods (group D)

Checked against Spectra `main` @48cacff (2026-10-30). Uses the terms of the
filters patch: categories **B** backend (slot or SQL) · **D** Spectra default ·
**E** stop and point to `export()` · **S** small data only; guards G1–G3;
upstream items U1–U2.

---

## 5.2 Methods — changes

Three of these errors are raised **by Spectra before any backend method
runs**. The backend cannot word them. `isReadOnly()` must stay a silent
predicate: `combineSpectra()` and Spectra's backend test suite call it.

| Call | Cat | Implementation and what the user sees |
|---|---|---|
| `applyProcessing(sps)` | E | Non-empty queue: Spectra stops at its `isReadOnly()` check ("MsBackendLite is read-only …"), before any read. Empty queue: returns `sps`, no error. Text not ours; the pointer to `export()` comes from the documentation and U3. `export()` is this backend's `applyProcessing()`: it runs the queue chunk by chunk into a new file. |
| `peaksData<-`, `mz<-`, `intensity<-` | E | Backend methods replacing the `MsBackend` defaults ("not implemented"). Message M1. Spectra defines none of them for `Spectra` objects; users arrive through the next two rows. |
| `$<-`, `[[<-` on `mz`, `intensity` | E | Empty queue: backend `$<-` stops with M1. Non-empty queue: Spectra stops first and recommends `applyProcessing()` plus `setBackend(MsBackendMemory())` (U3). |
| `spectraData<-` | E | Backend method stops with M1. **Late error:** when `value` has no peak columns, Spectra first reads all peaks (`spectraData(object, pvs)`), then calls the backend (§8.3). |
| `setBackend(x, MsBackendLite())` | E | `supportsSetBackend()` prints M2 with `message()` and returns `FALSE`; Spectra then stops. The predicate keeps its contract. Not built as a writer: `setBackend()` initialises one backend per chunk and merges them, leaves the queue unapplied, and has no final step for `.valid_db()` and the rename. |
| `setBackend(sps, <other>)` | D / S | Default. On-disk target (`MsBackendHdf5Peaks`, `MsBackendSql`): one chunk of peaks in R at a time. In-memory target: S (§8.3). |
| `$<-`, `[[<-`, `rtime<-`, … on spectrum variables | D | `MsBackendCached` cache. `msLevel` replaces the slot (B). Spectra has no `msLevel<-` for `Spectra`; users write `sps$msLevel <-`. Stops (M3) for every reserved name of §4.3, now including `peak_start`, `peak_count`, `dataStorage`, and for the six summary columns (I6: they describe the stored peaks; `export()` recomputes them). |
| `cbind2(sps, df)` | D | Default: one `[[<-` per column into the cache; stops if a variable exists. |
| `joinSpectraData(sps, df)` | S | Plain function, cannot be overridden. It calls `spectraData(x)` (all non-peak columns) three times to read one key, then writes each new variable to the cache twice. Large data: `sps$v <- df$v[match(sps$key, df$key)]`, one column read. U4. |
| `c()`, `concatenateSpectra()` | B | `backendMerge()`. Same `dbfile`: concatenate slots and cache; no query, duplicates allowed. Different files: stop, name `mergeSQLiteDatabases()`. Other backend class: stop. Non-empty queue: Spectra stops first and suggests `applyProcessing()`; documented route: `c()` before peak-level filters, or `export()` each object and merge. |
| `split()` | D | `split.default()`: one `[` per group, slots and cache only. Every chunked path in Spectra calls it, so `[` must never open a connection. Do not split a large object into one group per spectrum. |

**Messages** (one internal helper). M1: "MsBackendLite is read-only: `<call>`
cannot replace `<what>`. Process with Spectra functions, then write a new
database with `export(sps, MsBackendLite(), file = )`." M2: "Fill a database
with `export(sps, MsBackendLite(), file = )`, or `createMsBackendLiteDatabase()`
for mzML files." M3: "`<name>` is managed by MsBackendLite."

---

## 8.2 Reversibility — add after the existing paragraph

None of these methods writes to the database. An assigned spectrum variable
lives in the cache of that R object only. It shadows the database column of
the same name: reads and R-side filters use the cached values, and SQL
filters fall back to the default. `c()`, `split()` and `cbind2()` return new
objects made of slots and cache. Going back: (1) keep the earlier object; it
is untouched and holds no peaks; (2) `reset()` drops selection, cache and
queue together; (3) assign a variable again to replace its cached values.
There is no undo for one variable. Peak values cannot be edited at all; the
only peak-level change is a queue step, removed by `reset()`. Going forward:
`export()` writes the selection, the cached variables (as ordinary columns)
and the processed peaks to a new file with provenance. The source file stays
as it was, so every exported state can be reproduced or discarded.

---

## 8.3 Memory classes — additions

| Behaviour | Calls | Rule |
|---|---|---|
| No peaks read, O(n) slots and cache | `$<-`, `cbind2`, `c`, `split` | Any size (§8.4). |
| All spectrum variables read | `joinSpectraData` | S. |
| Class 1: chunk in, chunk out to disk | `export()`, `setBackend()` to an on-disk backend | Any size, slow only. |
| Class 2: peaks accumulate in R | `setBackend(sps, MsBackendMemory())`, also called inside `combineSpectra()`; the pre-read of `spectraData<-` | S. |

**Guards for class 2.**

- **G1 covers the single-read branches.** `setBackend()` on a one-chunk
  object and `spectraData<-` with an empty queue call `spectraData(backend)`
  once. Above `MsBackendLite.maxPeaks` this stops before SQL.
- **Gap (same as G3).** On a multi-chunk object `setBackend()` reads
  `spectraData(z)` per chunk; each read is within the chunk budget (G2) and
  passes G1. `backendMerge()` of the *target* backend then builds the full
  O(P) object. Our backend never sees the total. `spectraData<-` with a
  non-empty queue accumulates the same way and fails only afterwards.
  Spectra's own error texts recommend exactly this `setBackend()` call, so
  users will try it.
- **Measures.** U2 (`backendMaxPeaks()`) extended to `setBackend()` with
  Spectra's in-memory targets and to `spectraData<-`. Until then: M1 and M2
  never suggest `MsBackendMemory`; the vignette gives the safe order (subset,
  check `sum(sps$peaksCount) * 16` bytes, then `setBackend()`); `show()`
  prints the size.
- **Not guardable.** User loops such as `lapply(split(sps, f), peaksData)`:
  every piece passes G1. Documented only.

## 8.4 Cache memory (new)

A cached variable is one R vector of length `n` per object: 4 bytes per
spectrum for integer and logical, 8 for numeric, 8 plus the strings for
character. At 1e7 spectra that is 40, 80 and at least 80 MB per variable.
Every subset copies the selected cache rows, and each earlier object kept for
undo keeps its own copy. A few variables are fine at any size. With many
derived variables, `export()` once: they become database columns, cost no R
memory and can be filtered with SQL. `show()` lists the cached variables and
their total size.

---

## 12. Known limitations (additions)

- Errors raised by Spectra (`applyProcessing()`; `$<-` and `c()` with a
  non-empty queue) cannot be reworded. They suggest `applyProcessing()`,
  which cannot work, or `setBackend(MsBackendMemory())`, which is class 2 (U3).
- `spectraData<-` may read all peaks before it fails.
- `setBackend()` to an in-memory backend is unguarded on multi-chunk objects.
- `joinSpectraData()` is for small data.
- Cached variables exist per R object and are lost unless exported.
- No in-place peak editing. The planned route stays
  `export(..., chunkFUN = )`, a chunk-wise writable workspace, deferred until
  a real `peaksData<-` use case appears. Keep this entry.

---

## PLAN.md — new milestones (after F3)

**W1 Read-only errors** (replaces "E messages" in F3). Message helper; the
E rows; `supportsSetBackend()`; reserved and summary names in `$<-`. Done
when: every backend-raised error contains `export(`; with an empty queue no
SQL runs before the error; `isReadOnly()` and `supportsSetBackend()` return a
logical; `applyProcessing()` with an empty queue returns the object;
Spectra's backend test suite passes.

**W2 Cache and combine.** `$<-`, `[[<-`, `cbind2`, `backendMerge`, `split`.
Done when: results equal MsBackendMemory on the test data; a cached variable
shadows its column, survives `[`, is dropped by `reset()` and written by
`export()`; `c()` covers same file, different files, other class and unequal
cache columns; `split()` and `c()` open no connection.

**W3 Documentation.** Man page section and vignette chapter "Changing data":
the §5.2 table, the ways back, cache cost, the `match()` idiom, the safe
`setBackend()` order.

**W4 Benchmarks (MsBench).** Cache memory for one numeric and one character
variable at 1e6 and 1e7 spectra; `split()` into 10 and 1000 groups;
`joinSpectraData()` against the `match()` idiom; `setBackend()` to memory on a
subset against the 16 bytes per peak estimate.

**W5 Upstream** (with F5). U3: Spectra checks writability before reading peaks
in `spectraData<-`, and its read-only messages mention `export()`. U4:
`joinSpectraData()` reads the key column once. U2 as extended in §8.3.
