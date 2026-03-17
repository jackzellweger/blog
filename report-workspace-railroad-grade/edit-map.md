# Edit Map: report.tex → report-knuth.tex
**Phase 6.5 Diff Anchor**
**Date:** 2026-03-17

This document records every structural and substantive change the Knuth pass made to the document. It is intended to help Phase 7 (Merge) land fact-check corrections in the correct location in report-knuth.tex.

---

## Scope of Changes

The Knuth pass touched only the **wrapper file** (`report.tex` → `report-knuth.tex`). All three chapter input files are **unchanged**:
- `chapter-physics-alleghenies-altoona.tex` — identical
- `chapter-winners-losers-capital.tex` — identical
- `chapter-highways-persistence-limits.tex` — identical

Therefore, all fact-check corrections to chapter content should be applied to the **chapter files directly**, not to report-knuth.tex itself (which only contains the Introduction, the three inter-chapter transitions, and the Conclusion).

---

## Section-by-Section Changes

### Introduction (report.tex lines 117–138 → report-knuth.tex lines 117–138)

**Opening paragraph rewritten.**

- Pre-Knuth: Opens with "Every city has a story, but the stories of American cities share a hidden grammar written in / steel, friction, and slope." — declarative, thesis-forward.
- Post-Knuth: Opens with a question: "Why did some American towns become cities while others, on equally promising ground, vanished / from the map? The answer is hidden in plain sight: written in steel, friction, and slope." — rhetorical question opener, same core content.
- The second sentence of the pre-Knuth version ("Before the first investor was wooed...") becomes the third sentence in post-Knuth.
- Added a non-breaking tilde (`a~shortlist`) in post-Knuth for typographic consistency.

**Second paragraph: no substantive change.** Both versions are essentially identical word-for-word.

**Impact on fact-checking:** No factual claims changed in the Introduction. The intro contains no specific numerical claims needing correction; all introduction-level claims are structural arguments.

---

### Transition 1: Altoona → Winners/Losers (between chapter 1–3 and chapter 4–5)

**Pre-Knuth:**
> The Pennsylvania Railroad's creation of Altoona from a bare cornfield demonstrated that the grade constraint could conjure cities as well as doom them. The next question is how systematically that conjuring and that doom played out across the rest of the continent.

**Post-Knuth:**
> The Pennsylvania Railroad's creation of Altoona from a~bare cornfield demonstrated that the grade constraint could conjure cities as well as doom them.  But was Altoona an exception, or did this conjuring and doom play out systematically across the continent?

Changes: rhetorical pivot converted from declarative to question; non-breaking tildes added; "rest of the" dropped. No factual content.

---

### Transition 2: Capital → Highways (between chapter 4–5 and chapter 6–8)

**Pre-Knuth:**
> The feedback loops that converted a nineteenth-century rail connection into twentieth-century institutional capital did not end with the steam locomotive. A new technology arrived that promised to rewrite the map---and instead largely traced it again.

**Post-Knuth:**
> The feedback loops that converted a~nineteenth-century rail connection into twentieth-century institutional capital did not end with the steam locomotive.  A~new technology arrived that promised to liberate geography from the constraints of the rail---and instead paved those constraints in concrete.

Changes: metaphor changed from "rewrite the map...traced it again" to "liberate geography...paved those constraints in concrete." Non-breaking tildes added. No factual content.

---

### Conclusion: The Lingering Grade (report.tex lines 167–216 → report-knuth.tex lines 168–217)

**Opening paragraph rewritten (minor):**
- Pre-Knuth: "The story told in this report begins with a dimensionless number..."
- Post-Knuth: "This report began with a~dimensionless number..." — active voice, shorter.

**Second paragraph (central finding):**
- Pre-Knuth: "The central finding is that the physical constraint of locomotive adhesion functioned as a \emph{durable sorting mechanism}."
- Post-Knuth: "The central finding is that locomotive adhesion functioned as a~\emph{durable sorting mechanism}." — "physical constraint of" removed; non-breaking tilde added.
- Rest of paragraph: word-for-word identical.

**Three mechanisms paragraph:** identical in both versions.

**Exceptions paragraph rewritten (moderate):**
- Pre-Knuth: "These mechanisms do not constitute an iron law. Denver and Salt Lake City overcame hostile topography through mineral wealth and massive capital mobilization. Sun Belt cities escaped the railroad's shadow through air conditioning, military spending, and the automobile. Silicon Valley escaped it through the university and the microchip. The grade is a lens, not a sentence. Where extraordinary economic prizes awaited, capital found ways around the steepest mountains."
- Post-Knuth: "These mechanisms do not constitute an iron law.  Denver and Salt Lake City overcame hostile topography through mineral wealth and massive capital.  Sun Belt cities escaped the railroad's shadow through air conditioning, military spending, and the automobile.  Silicon Valley escaped it through the university and the microchip.  The grade is a~lens, not a~sentence. Where extraordinary economic prizes awaited, capital found ways around the steepest mountains."
- Differences: "massive capital mobilization" → "massive capital" (minor word drop); non-breaking tildes added; sentences now each end with double space (Knuth paragraph spacing style). No factual change.

**Final paragraph (pre-penultimate):**
- Pre-Knuth: "But extraordinary prizes are rare. For the majority of American places, the default ruled... They are the downstream consequences of physical decisions made by locomotive engineers in the 1840s and 1850s, decisions that specified where track could run cheaply enough to justify the investment, and where it could not."
- Post-Knuth: same through "...locomotive engineers in the 1840s and 1850s:" then continues "where track could run cheaply enough to justify the investment, and where it could not." — the phrase "decisions that specified" is removed and replaced with a colon. Minor stylistic edit, no factual change.

**Last paragraph:**
- Pre-Knuth: "...those rules have proven more durable than almost anyone who lived by them could have imagined."
- Post-Knuth: "...those rules have proven more durable than anyone who lived by them could have imagined." — "almost" removed. Minor stylistic edit, no factual change.

---

## Summary: What the Knuth Pass Did NOT Change

| Element | Changed? |
|---------|----------|
| All chapter content (chapters 1–8) | **No** — chapter files unchanged |
| All specific numerical claims | **No** |
| All named people, dates, statistics | **No** |
| Epigraphs | **No** |
| Tables, figures, footnotes | **No** |
| Introduction second paragraph | **No** |
| Three mechanisms paragraph (Conclusion) | **No** |

## Implication for Fact-Check Corrections

Because all factual claims reside in the three chapter files (which the Knuth pass did not touch), **all corrections from factcheck-ch1-4.md and factcheck-ch5-8.md should be applied to the chapter files, not to report-knuth.tex.**

When creating report-final.tex, the workflow is:
1. Copy report-knuth.tex as the wrapper
2. Apply corrections to the relevant chapter .tex files

The following corrections must be located and applied to specific chapter files:

### Corrections in chapter-physics-alleghenies-altoona.tex (Sections 1–3):
- **CORRECTED** (Sec 1): `0.78` → correct value `0.55–0.70` for virgin steel on virgin steel lab max
- **WRONG** (Sec 4): Wheeling 1840 population `7,885` → `8,793` (in chapter-winners-losers-capital.tex)

### Corrections in chapter-winners-losers-capital.tex (Section 4):
- **WRONG**: Wheeling 1840 population `7,885` → `8,793` (in prose AND in table)

### Corrections in chapter-highways-persistence-limits.tex (Sections 6–8):
- **CORRECTED** (Sec 7): Altoona population `42,719` → `42,788`
- **CORRECTED** (Sec 4/7): Wheeling 2020 population `27,062` → `27,052`
- **CORRECTED** (Sec 8): Denver to Cheyenne distance `106 miles` → `105 miles`
- **CORRECTED** (Sec 8): "Joel Rauch" → "James E. Rauch" in body text

### Unverifiable + non-essential → remove:
- Peach Springs / Radiator Springs / Cars (2006) claim in footnote
- "The metropolitan area has shrunk 11.6 percent since 2000" (Wheeling)
- The Beaux-Arts B&O station construction/remodel/NRHP dates (1907–08, 1976, 1996)

### Unverifiable + important → soften:
- "Toledo was the second-largest railroad hub in the country by 1880, trailing only Chicago"
- "Urban workers earn approximately twenty-three percent more than rural workers, according to Federal Reserve Bank of New York data"
- Hornbeck & Rotemberg "twenty-five percent lower" productivity claim
- "A one-standard-deviation increase in market access between 1860 and 1880 was associated with a 12.9 percent increase in manufacturing productivity"
- Cronon's first/second nature distinction attributed to "Hegel and Marx" (the attribution is in a footnote)
- Hodgson 2018 seven-state list (Missouri, Kansas, Nebraska, Colorado, Wyoming, Utah, Nevada) — geographic scope unverifiable
- B&O "required fourteen tunnels and 114 bridges" (engineering statistics unverifiable)
- B&O Sandy Hook / December 1, 1834 date (unverifiable)
- "some 22,000 individuals held B&O stock" (plausible but unverifiable)
- "$280,000 gap" already flagged in text with [UNVERIFIED]; keep as-is (already softened in document)
