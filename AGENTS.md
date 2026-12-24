# Codex workflow for MsBackendLite

MsBackendLite is a read-only SQLite backend for Bioconductor's `Spectra`.
The goal is to analyse centroided mass spectrometry data larger than RAM
while keeping the original database unchanged.

## Start each session

Check the current branch and working tree with `git status --short --branch`.
Preserve local work, including untracked drafts. Establish three things
before planning work or describing the project.

1. **Accepted design.** Read `DESIGN.md` for the architecture and `PLAN.md`
   for milestones and acceptance criteria. Use these as the source of truth
   for intended behaviour. Distinguish the prototype from later ideas in
   DESIGN §12. Consult `CLAUDE.md` for repository conventions and local
   resource constraints.
2. **Extended design.** Read both proposal indexes and the full drafts in
   all three directories below, including pending work. Compare overlapping
   versions. An index alone misses design decisions and corrections. Use
   proposals to understand trade-offs, dependencies and open questions.
3. **Implemented functionality.** Check `DESCRIPTION`, `NEWS.md`, `NAMESPACE`,
   the relevant methods in `R/` and their tests in `tests/testthat/`.
   Compare them with the plan. A checked box, example or README status can
   lag the code. Distinguish tests inspected from tests actually run.

For a project review, report what works today, what is planned and what
remains proposed. Flag discrepancies with file references. For a request
to continue implementation, locate the first unfinished step in `PLAN.md`
and check for existing work before starting. A review alone stays read-only.

## Implementation baseline

At version 0.99.4 the plan recorded M0 and M1 complete. Use this as a
starting point and verify progress against the current checkout.

- `R/MsBackendLite.R` defines the S4 class, constructor and validity checks.
  Some validity work listed under M2.1 already existed at M1.
- `R/db-schema.R` defines the schema and checks invariants I1–I4. Each
  spectrum points to contiguous peak rows via `peak_start` and `peak_count`.
- `R/db-write.R` implements chunked export, peak cleanup, recomputed
  summaries and validation before renaming the partial file. At this version
  `export()` returns the file path invisibly. Returning a `Spectra` object
  depends on the reader in M2.

The roadmap covers reading (M2), raw-file import (M3), database merging
(M4) and documentation (M5). F and W milestones belong to the drafts.

## Extended design reading map

- `proposals/README.md` covers `01-spectrum-filters.md` and
  `02-modify-combine.md`. The second covers assignments, cached variables,
  read-only errors, combining objects and converting backends (W1–W5).
- `docs/proposals/` contains the dated spectrum-filter draft and the
  peak-filter draft. Check their headers and compare them with the other
  versions. Include any related drafts at the repository root and in
  `notes/` when present.
- `docs/design-patches/README.md` describes a separate sequence (F1–F13).
  Read `01-spectrum-filters.md`, `02-peak-filters.md` and
  `03-read-all-peaks.md` in order. They cover SQL spectrum selection,
  reversible peak predicates before the processing queue, and memory use
  across Spectra calls. Patch 3 revises the classifications in patch 1.

Identify drafts by path and topic. The two files numbered 02 cover
different work. Section §8.4 and upstream labels U3/U4 also have different
meanings across the two series. Check the cited Spectra revision before
relying on claims about method dispatch or upstream changes.

## Review backend behaviour

- Keep databases immutable. Write derived data to a new file. Keep selection,
  cached variables and processing state in R. Reopen read-only connections
  from the path in each process.
- Trace a call from `Spectra` through the backend and back to the caller.
  Check both peaks per chunk and how much of the result the caller retains.
  Distinguish limits the backend can enforce from proposed upstream checks.
- Separate stored summaries from values computed after processing. Check
  cached overrides, processing order, subsetting, duplicates, empty spectra
  and exactly what each undo operation can restore.
- For implementation work, compare results with `MsBackendMemory` and use
  the Spectra compliance suite as specified in DESIGN §11. Use small
  synthetic tests locally. Keep benchmarks in the separate `MsBench` project.

## Proposal review and approval

Reading or discussing a draft never authorizes merging or implementing it.
Only text merged into `DESIGN.md` and `PLAN.md` changes the accepted design.

- Merge only on explicit request. Before editing for a merge, list conflicts
  with the current design, plan and agent instructions, then wait for the
  user's answer. Keep each proposal on its own documentation-only branch
  and pull request.
- For `proposals/`, follow `proposals/README.md`, including dependencies and
  status updates. Do not implement directly from these drafts.
- For `docs/proposals/`, merge one section at a time, show the diff and wait
  for approval before the next section. Once all sections are resolved,
  mark the header MERGED or REJECTED with the date. Do not implement from
  a draft unless the task explicitly names the proposal and section.
- For `docs/design-patches/`, follow its README. Require maintainer approval
  in the status table before applying a patch or writing code from it.
  Respect patch order, later corrections and the required status updates.
