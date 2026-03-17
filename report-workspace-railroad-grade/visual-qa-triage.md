# Visual QA Triage Report
**Document:** report-final.tex / report-final.pdf
**Total pages:** 48
**Inspection date:** 2026-03-17
**Rendered at:** 150 dpi PNG

---

## Summary

| Metric | Count |
|--------|-------|
| Total pages inspected | 48 |
| Issues found | 3 (all on page 13, same figure) |
| Issues fixed | 3 |
| Pages with remaining problems | 0 |
| Final page count | 48 |

---

## Batch 1: Pages 01–10

| Page | Issue | Severity |
|------|-------|----------|
| 01 | None — title page, clean | — |
| 02 | None — table of contents (part 1), clean | — |
| 03 | None — table of contents (part 2), clean | — |
| 04 | None — Introduction text, clean | — |
| 05 | None — Section 1.1, clean | — |
| 06 | None — Section 1.2 with Figure 1 (force diagram TikZ), clean | — |
| 07 | None — Section 1.3, clean | — |
| 08 | None — Section 1.4–1.5, clean | — |
| 09 | None — Section 1.6 / Chapter 2 start, clean | — |
| 10 | None — Section 2.1–2.2, clean | — |

**Batch 1 verdict:** No issues.

---

## Batch 2: Pages 11–20

| Page | Issue | Severity |
|------|-------|----------|
| 11 | None — Section 2.3, clean | — |
| 12 | None — Section 2.4–2.5, clean | — |
| 13 | **THREE overlapping label issues in TikZ elevation profile (Figure 2)** | **SIGNIFICANT** |
| 14 | None — Section 2.6 text, clean | — |
| 15 | None — Section 3.1–3.2 text, clean | — |
| 16 | None — Table (Horseshoe Curve specs) + Figure 3 (plan view TikZ), clean | — |
| 17 | None — Section 3.3, clean | — |
| 18 | None — Section 3.4–3.5, clean | — |
| 19 | None — Section 3.6–3.7, clean | — |
| 20 | None — Chapter 4 start, clean | — |

**Batch 2 verdict:** Three overlapping label collisions on page 13 (same figure). See details below.

---

## Batch 3: Pages 21–30

| Page | Issue | Severity |
|------|-------|----------|
| 21 | None — Section 4.1 text, clean | — |
| 22 | None — Table + Figure 4 (railroad divergence chart), clean | — |
| 23 | None — Section 4.2, clean | — |
| 24 | None — Section 4.3.1–4.3.2 (Forestville, Pleasant Grove), clean | — |
| 25 | None — Section 4.3.3–4.3.4 (Steins, Independence), clean | — |
| 26 | None — Section 4.4 (Chicago), clean | — |
| 27 | None — Section 4.5, clean | — |
| 28 | None — Section 5.1 with economic citations, clean | — |
| 29 | None — Section 5.2, clean | — |
| 30 | None — Section 5.3–5.4, clean | — |

**Batch 3 verdict:** No issues.

---

## Batch 4: Pages 31–40

| Page | Issue | Severity |
|------|-------|----------|
| 31 | None — Section 5.5–5.6, clean | — |
| 32 | None — Section 5.7–5.8, clean | — |
| 33 | None — Figure 5 (accumulation engine TikZ), clean | — |
| 34 | None — Section 6.1, clean | — |
| 35 | None — Section 6.1–6.2, clean | — |
| 36 | None — Figure 6 (three corridor maps TikZ), clean | — |
| 37 | None — Section 6.3, clean | — |
| 38 | None — Section 6.4, clean | — |
| 39 | None — Section 7.1, clean | — |
| 40 | None — Figure 7 (path-dependence TikZ), clean | — |

**Batch 4 verdict:** No issues.

---

## Batch 5: Pages 41–48

| Page | Issue | Severity |
|------|-------|----------|
| 41 | None — Section 7.2, clean | — |
| 42 | None — Section 7.3, clean | — |
| 43 | None — Section 7.4, clean | — |
| 44 | None — Section 8.1, clean | — |
| 45 | None — Section 8.2, clean | — |
| 46 | None — Section 8.3–8.4, clean | — |
| 47 | None — Section 8.5–8.6, clean | — |
| 48 | None — Conclusion, clean | — |

**Batch 5 verdict:** No issues.

---

## Detailed Issue Log

### Page 13 — Figure 2: B&O Elevation Profile (TikZ)

**File:** `chapter-physics-alleghenies-altoona-final.tex` (lines ~453–513)

Three distinct label collision problems in a single TikZ diagram:

#### Issue 1: Y-axis label colliding with 3000 tick mark (FIXED)
- **Before:** `node[above, rotate=90, anchor=south]` placed at the arrowhead `(0,3200)`. The rotated "Elevation (ft)" label descended from y=3200, overlapping the "3000" tick label at y=3000.
- **Fix:** Replaced with a standalone `\node[rotate=90, anchor=south]` centered at `(-60, 1600)` — midpoint along the Y-axis, offset left of the tick marks.

#### Issue 2: "Allegheny Summit" label overlapping Cranberry Grade brace (FIXED)
- **Before:** `\node[above right]` at `(236, 2650)` placed the label in the same vertical band as the Cranberry Grade brace at y=2750 and the Newburg Grade annotation. "Allegheny Summit ~2,600 ft" ran rightward into the grade labels.
- **Fix:** Changed to `\node[left]` at `(232, 2550)` with `text width=2.0cm, align=right`, stacking the text to the left of the summit dot, below the Cranberry Grade brace.

#### Issue 3: X-axis label running into "Wheeling" city label (FIXED)
- **Before:** `node[below]` at the arrowhead `(380,0)` placed "Railroad miles from Baltimore" starting at x=380 — immediately adjacent to the "Wheeling" label also at x=379.
- **Fix:** Removed the node from the axis draw command; added `\node[below=18pt]` at `(190,0)` — centered beneath the full axis length, well clear of "Wheeling".

---

## Fixes Applied

**Modified file:** `/home/user/blog/report-workspace-railroad-grade/chapter-physics-alleghenies-altoona-final.tex`

Changes:
1. Y-axis draw command: removed inline label; added separate centered `\node[rotate=90]` at midpoint of axis.
2. Summit label: changed from `above right` at `(236,2650)` to `left` at `(232,2550)` with constrained text width.
3. X-axis draw command: removed inline label; added separate `\node[below=18pt]` centered at `(190,0)`.

**Recompile:** `latexmk -pdf -interaction=nonstopmode report-final.tex` — succeeded, 48 pages.

**Verification render:** `pdftoppm -png -r 150 -f 13 -l 13 report-final.pdf pages/page-fixed3` — page-fixed3-13.png confirms all three collisions resolved.

---

## Final Status

- **Total issues found:** 3 (all in Figure 2, page 13)
- **Issues fixed:** 3
- **Pages requiring no action:** 47
- **Final page count:** 48 (unchanged)
- **No orphaned headers, widowed lines, blank pages, overflowing tables, broken diagrams, or caption/figure separations detected across all 48 pages.**
