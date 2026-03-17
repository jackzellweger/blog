# Pedagogy Check — *The Grade: How a One-Percent Railroad Incline Sorted American Cities*

**Date:** 2026-03-17
**Agent:** Phase 3.5 (Pedagogy)

---

## Verdict: Section order is sound. No reordering required.

---

## Analysis by Section

### 1 → The Coefficient That Built America (Physics)

**Role:** Establishes the foundational physical constraint (coefficient of friction, grade resistance, ruling grade) before any historical or economic argument is made.

**Dependency check:** No prior concepts are assumed. Every term — adhesion, tractive effort, contact patch, ruling grade — is defined here. The ruling grade concept is introduced precisely where needed (§1.3) before being applied in §2 and §3. ✓

---

### 2 → Reading the Landscape — The Allegheny Problem (Geography)

**Role:** Applies the physics of §1 to a specific geographical problem: the Appalachian barrier and the race among seaboard cities to cross it. Introduces the B&O Railroad and the four notorious mountain grades.

**Dependency check:** Requires the concept of ruling grade (defined in §1.3). Uses "20 lbs/ton per 1% grade" (defined in §1.2). The Cranberry Grade (2.84%) is meaningless without §1's framework — placed correctly after it. ✓

**Arc:** Problem before solution. §2 establishes *why* the mountain was so hard to cross before §3 shows how the Pennsylvania Railroad solved it. ✓

---

### 3 → The Horseshoe and the Company Town (Altoona)

**Role:** Shows the positive consequence of solving the grade problem — a city conjured from nothing. Provides the Horseshoe Curve's technical specifications and Altoona's full biographical treatment.

**Dependency check:** Requires §1 (ruling grade, grade arithmetic) and §2 (Allegheny geography, the B&O's difficulties). The 1.8% grade of Horseshoe Curve is only meaningful after §1's framework explains why 1.8% vs 4.5% is the difference between possible and impossible. ✓

**Arc:** Solution (Horseshoe Curve) leads directly to consequence (Altoona). Motivation (why the curve was necessary) is established in §2. ✓

---

### 4 → Who the Grade Chose — Winners, Losers, and the Logic of Bypass

**Role:** Generalizes from the Altoona case to the broader pattern of urban selection: the Pittsburgh/Wheeling rivalry, the ghost town catalogue, and Chicago as the supreme beneficiary of flat terrain.

**Dependency check:** Requires §1 (ruling grade as selection mechanism — referenced explicitly via `\cref{sec:ruling-grade,sec:norris}`). The ghost towns are comprehensible without §3, but the mechanism behind bypass (grade constraint channeling investment) requires §1 and §2. Chicago's glacial-plain advantage is meaningless without the prior explanation of why grade matters at all. ✓

**Arc:** Cases build from mild (Wheeling survives but stagnates) → severe (ghost towns) → triumphant (Chicago). Escalating stakes hold attention. ✓

---

### 5 → The Accumulation Engine — How Rail Access Became Capital

**Role:** Moves from descriptive (which places won and lost) to mechanistic (why the initial sorting became permanent). Introduces path dependence, sunk costs, and coordination as theoretical frameworks.

**Dependency check:** Requires §4's case studies as the empirical base. The Donaldson-Hornbeck 60% figure (removing all railroads decreases agricultural land value by 60%) is the first rigorous quantification of what §4 described narratively. Altoona is referenced via `\cref{sec:altoona-founding,sec:company-town}` rather than re-described. The agglomeration shadow concept is fully defined here and cross-referenced from §7. Path dependence is introduced here with a forward pointer to Allen & Donaldson's formal quantification in §7. ✓

**Arc:** §4 shows *what happened*; §5 explains *why it stuck*. Correct sequencing: empirics before theory. ✓

**Motivation timing:** The compounding logic section (§5.7) presents the accumulation sequence as a forward-looking story, appropriately after the historical cases have established that this sequence did in fact occur. ✓

---

### 6 → The Concrete Echo — How Highways Followed Rails

**Role:** Shows that the 20th-century highway system reinforced rather than disrupted the railroad's spatial sorting. The double-bypass concept extends the sorting narrative into the interstate era.

**Dependency check:** Requires §4's account of which cities the railroad built (Pittsburgh, Chicago) and which it bypassed (Helena, Peach Springs precursors). The FDR map and Fairbank report are historical narrative requiring no prior technical concepts. The "corridors of inheritance" section implicitly relies on §1's explanation of why low-grade corridors are valuable — the paragraph notes that grade specifications differ between rail and road but that the *general corridors* are the same. ✓

**Arc:** §5 explains the lock-in mechanism; §6 shows it operating in a new technological context. ✓

---

### 7 → The Zip Code Is a Fossil — Persistence in the 21st Century

**Role:** Grounds the argument in present-day data — the DCI distress index, ZIP-code income figures, and the Altoona/Wheeling case study — to show that the 19th-century sorting remains measurable today.

**Dependency check:** Requires §5's path dependence framework (David's QWERTY conditions are introduced here as a formal codification of the sunk-cost and coordination mechanisms already described in §5). Requires §3 and §4 for the Altoona and Wheeling histories (both cross-referenced rather than re-described). The Allen-Donaldson multi-century persistence finding appears here in full, with §5 carrying a forward reference. ✓

**Arc:** §6 shows the highway reinforcement; §7 shows the 21st-century residue. Chronological and logical progression maintained. ✓

---

### 8 → Against Determinism — What the Grade Doesn't Explain

**Role:** Intellectual honesty check. Identifies the limits of the argument — mountain cities, Sun Belt growth, political confounders — and frames the grade as a lens rather than a law.

**Dependency check:** This section depends on *all preceding sections* having established the grade's power; the caveats only land if the reader has accepted the main argument. Cronon's first/second nature framework is used here in its full argumentative form (necessary but not sufficient), with a back-reference to its first introduction in §4. Path dependence is critiqued (Thelen, Martin, Puffert) after it has been fully established in §5 and §7. The Pittsburgh/Wheeling rivalry is used as a case for political confounders, with a cross-reference to §4's full statistical treatment. ✓

**Motivation timing:** The counterexamples are held until the end — precisely where they belong. Presenting them earlier (before the main argument) would undercut its persuasive force; presenting them here models the intellectual virtue of qualification without pre-empting the argument. ✓

---

## Summary

The eight-section sequence follows a clean pedagogical arc:

1. **Physics** → establishes the constraint
2. **Geography** → applies it to a specific barrier
3. **Engineering case study** → shows the constraint being solved, with human consequences
4. **Historical cases** → generalizes the pattern (winners, losers, ghost towns)
5. **Theory** → explains why the pattern persisted (accumulation engine, path dependence)
6. **Highway era** → shows the constraint reinforced in a new technological register
7. **Present day** → grounds the argument in measurable 21st-century data
8. **Caveats** → qualifies the argument without undermining it

Every technical term is introduced before it is needed. No section requires knowledge from a later section. The causal chain moves consistently from physical constraint → economic sorting → institutional lock-in → present-day persistence, with the "against determinism" chapter providing appropriate epistemic humility at the close. No reordering is warranted.
