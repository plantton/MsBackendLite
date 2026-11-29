# Design patches — pending review

These files are proposed changes to `DESIGN.md` and `PLAN.md`. They are
**not approved yet**. Do not apply them, and do not write code from them,
until the maintainer marks a patch as `approved` in the table below.

| # | File | Topic | Touches | Status |
|---|---|---|---|---|
| 1 | `01-spectrum-filters.md` | Spectrum-level filters, `msLevel` slot, memory guard G1–G3 | DESIGN §5.2, §8.2, §8.3 (new), §12; PLAN F1–F5 | pending |
| 2 | `02-peak-filters.md` | Peak-level filters as SQL predicates, `peakFilter` slot, undo | DESIGN §5.2, §8.1–§8.4 (new), §12; PLAN F6–F9 | pending |
| 3 | `03-read-all-peaks.md` | Functions that read all peaks, memory classes, class 2 guards | DESIGN §5.2, §8.3, §8.5 (new), §12; PLAN F10–F13 | pending |

## Rules for applying a patch

1. Apply patches in order: 1, then 2, then 3. Each one builds on the earlier
   ones (labels G1–G3, U1–U5 and milestones F1–F13 continue across files).
2. Later patches override earlier ones where they disagree. Known case: patch 3
   reclassifies `containsNeutralLoss` and `estimatePrecursorIntensity`.
3. Patches were written against an excerpt of DESIGN.md, not the current file.
   Before editing, list every conflict with the current DESIGN.md, PLAN.md and
   the agent instruction file, and wait for the maintainer's answer.
4. Merge into the existing structure: keep current wording wherever a patch
   does not replace it. Renumber sections and milestones to fit the existing
   numbering.
5. Docs only: one patch per branch and PR, no R code.
6. After a patch is merged, set its status here to `applied`.

Source checked: Spectra `main` @48cacff (2026-10-30), MsBackendSql @9b5f2fe.
