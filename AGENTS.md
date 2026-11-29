## Design proposals
- `docs/proposals/` holds reviewed-later design proposals. They are NOT
  part of the design until merged into DESIGN.md / PLAN.md.
- Do not implement anything from a proposal unless the task explicitly
  names that proposal and section.
- When asked to merge a proposal: merge one section at a time into
  DESIGN.md / PLAN.md, show the diff, and wait for approval before the next.
- After all sections are merged or rejected, change the status line in the
  proposal header to MERGED (or REJECTED) with the date.## Design proposals

`proposals/` holds unreviewed patches to DESIGN.md and PLAN.md.

- Do not implement anything from `proposals/` and do not treat it as part of
  the design. DESIGN.md and PLAN.md are the source of truth.
- Merge a proposal into DESIGN.md / PLAN.md only when the user asks, one
  proposal per branch and PR, following `proposals/README.md`.
- Before editing, list conflicts with the current documents and wait for the
  user's answer.
