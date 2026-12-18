# Variable-Cardinality Lists

**The problem** (recurring; formalized 2026-07-29 from an analyst dashboard):
a cell or finding must show "which items" when the count can be 0, 3, 20,
100, or 1000 — all in the same column on the same page. Ad-hoc solutions
break down at some cardinality and trigger user-feedback loops. This rule
settles it.

## Invariants (never break these, at any cardinality)

1. **The exact count is always visible.** Never "many", never blank.
2. **The full list is always reachable** — expand-in-place or a
   drill-through link to a filtered view. Display truncates; data never
   does.
3. **Truncation is always labeled** ("+ 37 more"), never silent. A silent
   cap reads as "that's everything" — it is a data-integrity lie.
4. **Exemplars are deterministically ordered** (alphabetical unless the
   domain has a stronger order). Stable truncation keeps successive
   reports diffable — a CM property, not a nicety.
5. **Print/PDF expands fully.** A printed report is an archive; archives
   don't have "+ N more".
6. **One threshold set per system.** Consistency beats per-case tuning;
   users learn the ladder once.

## The magnitude ladder

| Count | Display |
|---|---|
| 0 | Informational marker with meaning, e.g. `ⓘ none` — styled info, not warning, never an empty cell |
| 1–5 | All names inline, comma-separated |
| 6–25 | First 5 alphabetically + `+ N more` (expand-in-place: `<details>` or tooltip carrying the rest) |
| 26–200 | Count + first 3 exemplars + `+ N more` → **drill-through link** to a filtered view (the list belongs in a page built for lists, with search) |
| 200+ | Count + drill-through only. Inline names carry no information at this scale |

Rationale for the breakpoints: ≤5 fits working memory and one cell line;
≤25 is one comfortable expanded screen; beyond that a list is a *dataset*
and belongs in a view with filtering — the link IS the display.

## Implementation notes

- The drill-through target should accept a filter parameter
  (`view.html?q=<item>`) so the link lands pre-filtered — see
  an analyst dashboard's Data Entry view `?q=` pattern.
- Tooltips may carry up to ~40 names as a convenience but NEVER as the
  only path to the full list (tooltips don't print, don't copy, and are
  invisible on touch).
- Zero-state marker uses the info style (white/`--text`), per the
  "informational is white" ruling — absence of users is a fact, not a
  defect.

## Anti-patterns

- Full inline dump at any size (a 200-name cell destroys the table).
- Silent `[:N]` caps (violates invariant 3 — an analyst dashboard shipped one in
  a tooltip on 2026-07-28; found by writing this doc).
- "Show all" that renders 1000 DOM rows inline instead of linking to the
  filtered view.
- Different thresholds per table in one product.
