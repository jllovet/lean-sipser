# Citation Guidelines for lean-sipser

## Purpose

This document provides instructions for properly citing sources used in the formalization of Sipser's *Introduction to the Theory of Computation* in Lean 4. Proper attribution ensures academic integrity and helps others trace the origins of definitions, theorems, and proof strategies.

## How to Cite in This Project

### 1. In Lean Source Files

Use doc comments (`/-- ... -/`) above definitions and theorems to cite their origin. Follow this format:

```lean
/--
Sipser, Theorem 1.45 (Pumping Lemma for Regular Languages):
If A is a regular language, then there is a number p (the pumping length) where
if s is any string in A of length at least p, then s = xyz satisfying:
1. for each i >= 0, xy^i z ∈ A,
2. |y| > 0,
3. |xy| <= p.

Mathlib proof: `DFA.pumping_lemma`
-/
theorem pumping_lemma_regular ...
```

When a proof is adapted from another formalization project, cite it:

```lean
/--
Adapted from Mathlib4 `Mathlib.Computability.DFA`.
Original proof by [contributor name] (Mathlib PR #XXXX).

Corresponds to Sipser, Theorem 1.39.
-/
```

### 2. Citing Sipser's Textbook

Always reference the specific edition, chapter, section, theorem/lemma number, and page when applicable:

**Full citation:**
> Sipser, Michael. *Introduction to the Theory of Computation*. 3rd ed. Cengage Learning, 2013. ISBN: 978-1-133-18779-0.

**In-line references in Lean files:**
- `Sipser, Definition 1.5` — for definitions
- `Sipser, Theorem 1.39` — for theorems
- `Sipser, Lemma 1.60` — for lemmas
- `Sipser, Example 1.73` — for examples
- `Sipser, Problem 1.46` — for exercises

### 3. Citing Mathlib4

When using or adapting Mathlib4 definitions or theorems:

**Full citation:**
> The Mathlib Community. *Mathlib4: The Lean 4 Mathematical Library*. https://github.com/leanprover-community/mathlib4

**In-line references:**
- Cite the specific module: `Mathlib.Computability.DFA`
- Cite the specific declaration: `DFA.pumping_lemma`
- Link to docs when helpful: `https://leanprover-community.github.io/mathlib4_docs/Mathlib/Computability/DFA.html`

### 4. Citing Other Lean Projects

#### CSLib
> Lean FRO. *CSLib: The Lean Computer Science Library*. https://github.com/leanprover/cslib
>
> Avigad, Jeremy, et al. "CSLib: A Lean Library for Computer Science." arXiv:2602.04846 (2025).

#### AutomataTheory (ctchou)
> Chou, C.T. *AutomataTheory*. https://github.com/ctchou/AutomataTheory

#### LeanMillenniumPrizeProblems
> Lean DOJO. *LeanMillenniumPrizeProblems*. https://github.com/lean-dojo/LeanMillenniumPrizeProblems

### 5. Citing Academic Papers

When a proof strategy follows a published paper rather than Sipser's textbook:

```lean
/--
Proof follows Carneiro (2019), "Formalizing computability theory via partial
recursive functions," arXiv:1810.08380.

See also Sipser, Section 3.3.
-/
```

### 6. Other Useful References

- Carneiro, Mario. "Formalizing computability theory via partial recursive functions." arXiv:1810.08380 (2019).
- Leichtfried. "PDA-CFG Equivalence in Lean." Bachelor's thesis, TU Wien. https://www.dmg.tuwien.ac.at/hetzl/teaching/b_leichtfried.pdf
- Sheng. "Formally Verifying Automata." MS thesis, CMU. https://www.andrew.cmu.edu/user/avigad/Students/sheng_ms.pdf

## General Principles

1. **Always cite Sipser** when a definition or theorem corresponds to one in the textbook, even if the formalization differs.
2. **Always cite Mathlib** when importing or adapting its definitions/proofs.
3. **Cite the proof strategy source** when it differs from Sipser (e.g., using a different proof technique found in a paper or another formalization).
4. **Credit contributors** when adapting substantial proof work from other projects.
5. **Note divergences** when your formalization necessarily differs from Sipser's presentation (e.g., constructive vs. classical reasoning, different encoding choices).
