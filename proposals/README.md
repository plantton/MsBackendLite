# Design proposals (not yet reviewed)

Patches to DESIGN.md and PLAN.md written outside this repository. They are
**not part of the design** until a human has reviewed them and they have
been merged into DESIGN.md / PLAN.md by a docs-only PR.

DESIGN.md and PLAN.md stay the source of truth. If a proposal contradicts
them, DESIGN.md wins until the proposal is accepted.

## Status

| File | Changes | Status | Depends on |
|---|---|---|---|
| `01-spectrum-filters.md` | §5.2 filter rows and `msLevel` slot, §8.2, new §8.3 (memory classes, guards G1–G3), §12; milestones F1–F5 | pending review | — |
| `02-modify-combine.md` | §5.2 rows for `applyProcessing`, `*<-` replacement methods, `setBackend`, `c`/`split`/`cbind2`/`joinSpectraData`; §8.2 addition, §8.3 additions, new §8.4 (cache memory), §12; milestones W1–W5 | pending review | 01 (uses its categories, G1–G3, U1–U2; W1 replaces "E messages" in F3) |

Status values: `pending review` → `accepted` / `accepted with changes` /
`rejected` → `merged` (with PR number).

## Open questions for the reviewer

- 01: §12 was written as "Known limitations" without seeing the current §12.
  Milestone numbers F1–F5 are provisional.
- 02: forbidding `$<-` on the six summary columns; `supportsSetBackend()`
  printing a `message()` before returning `FALSE`; milestone numbers W1–W5.

## How to merge one proposal (for the coding agent)

Only when the user asks, and one proposal per branch/PR:

1. Read DESIGN.md, PLAN.md, CLAUDE.md/AGENTS.md and the proposal.
2. List conflicts between the proposal and the current documents. Stop and
   wait for the user's answer.
3. Edit DESIGN.md and PLAN.md in place (merge into the existing structure,
   renumber milestones to fit PLAN.md). Docs only, no R code.
4. Update the status table above to `merged (#PR)`.
