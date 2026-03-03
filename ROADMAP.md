# Roadmap: Formalizing Sipser's *Introduction to the Theory of Computation* in Lean 4

## Overview

This project aims to formalize the definitions, theorems, and proofs from Michael Sipser's *Introduction to the Theory of Computation* (3rd edition) using Lean 4 and Mathlib4.

## Current Landscape

### What Mathlib4 Already Provides

| Topic | Mathlib Module | Key Declarations |
|-------|---------------|-----------------|
| Formal languages | `Computability.Language` | `Language`, Kleene algebra, Arden's Lemma |
| DFA | `Computability.DFA` | `DFA`, `DFA.accepts`, complement/union/intersection closure, pumping lemma |
| NFA | `Computability.NFA` | `NFA`, subset construction (`NFA.toDFA`), pumping lemma, reversal |
| ε-NFA | `Computability.EpsilonNFA` | `εNFA`, epsilon-closure, conversion to NFA |
| Regular expressions | `Computability.RegularExpressions` | `RegularExpression`, Brzozowski derivatives, `rmatch` |
| Myhill-Nerode theorem | `Computability.MyhillNerode` | `isRegular_iff_finite_range_leftQuotient` |
| Context-free grammars | `Computability.ContextFreeGrammar` | `ContextFreeGrammar`, `Derives`, `Language`, reversal closure |
| Primitive recursive functions | `Computability.Primrec` | `Primrec`, `Primrec₂` |
| Partial recursive functions | `Computability.Partrec` | `Partrec`, `Computable` |
| Turing machines | `Computability.TuringMachine` | TM0, TM1, TM2 hierarchy |
| TM computability | `Computability.TMComputable` | `TM2Computable`, `TM2ComputableInPolyTime` |
| TM–Partrec equivalence | `Computability.TMToPartrec` | Constructive TM evaluating any Partrec function |
| Halting problem | `Computability.Halting` | `ComputablePred.halting_problem`, `rice`, `rice2` |
| Reducibility | `Computability.Reduce` | Many-one (`≤₀`), one-one (`≤₁`) reductions, degrees |
| Turing degrees | `Computability.TuringDegree` | Turing degree ordering |

### Related Lean 4 Projects

- **[leanprover/cslib](https://github.com/leanprover/cslib)** — Official CS library for Lean. Targeting undergraduate ToC coverage by end of 2026. ([arXiv:2602.04846](https://arxiv.org/abs/2602.04846))
- **[ctchou/AutomataTheory](https://github.com/ctchou/AutomataTheory)** — Automata on finite and infinite words. Results being ported to CSLib.
- **[lean-dojo/LeanMillenniumPrizeProblems](https://github.com/lean-dojo/LeanMillenniumPrizeProblems)** — Formalizes P vs NP statement.

### No existing project systematically formalizes Sipser's book.

---

## Phased Plan

### Phase 0: Project Setup

- [ ] Initialize Lean 4 project with `lake init`
- [ ] Add Mathlib4 as a dependency
- [ ] Set up module structure mirroring Sipser's chapters
- [ ] Consider using [Lean blueprints](https://github.com/PatrickMassot/leanblueprint) for tracking theorem status
- [ ] Join [Lean Zulip](https://leanprover.zulipchat.com/) (`#mathlib4`, `#CSLib` channels)

---

### Phase 1: Regular Languages (Sipser Chapters 0–1)

Mostly leveraging Mathlib. Focus on wrappers, textbook examples, and filling gaps.

| Sipser Section | Topic | Work Required |
|---------------|-------|--------------|
| 0 | Mathematical preliminaries | Formalize key set/function/relation definitions as needed |
| 1.1 | Finite automata (DFA) | Re-export Mathlib's `DFA`. Prove textbook examples |
| 1.2 | Nondeterminism (NFA) | Re-export `NFA`, `NFA.toDFA`. Prove closure under union, concatenation, star |
| 1.3 | Regular expressions | **Gap: Prove regex↔NFA/DFA equivalence** (biggest open gap in Mathlib automata theory; multiple competing PRs exist) |
| 1.4 | Nonregular languages | Pumping lemma is in Mathlib. Formalize specific examples (e.g., `{0ⁿ1ⁿ}` is not regular) |

**Difficulty**: Low to moderate.

---

### Phase 2: Context-Free Languages (Sipser Chapter 2)

Significant original formalization work. Mathlib has only basic CFG definitions.

| Sipser Section | Topic | Work Required |
|---------------|-------|--------------|
| 2.1 | Context-free grammars | Extend Mathlib's `ContextFreeGrammar`. Formalize Chomsky Normal Form, CYK algorithm |
| 2.2 | Pushdown automata | **Define PDA from scratch.** Reference [Leichtfried's thesis](https://www.dmg.tuwien.ac.at/hetzl/teaching/b_leichtfried.pdf) (~2000 lines for PDA-CFG equivalence) |
| 2.3 | CFG↔PDA equivalence | Prove both directions |
| 2.4 | Non-context-free languages | **Formalize CFL pumping lemma from scratch.** Prove examples (e.g., `{aⁿbⁿcⁿ}` is not context-free) |

**Difficulty**: High. Largely unformalized territory.

---

### Phase 3: Computability Theory (Sipser Chapters 3–6)

Strong Mathlib foundations. Work is connecting Sipser's presentation to existing formalizations.

| Sipser Section | Topic | Work Required |
|---------------|-------|--------------|
| 3.1 | Turing machines | Map Sipser's single-tape TM to Mathlib's TM0/TM1. Prove specific TMs accept specific languages |
| 3.2–3.3 | Variants, Church-Turing thesis | Leverage `TMToPartrec.lean`. Formalize multi-tape → single-tape simulation |
| 4.1 | Decidable languages | Use `ComputablePred`. Prove decidability of A_DFA, A_NFA, A_CFG, E_DFA |
| 4.2 | Undecidability | Halting problem already in Mathlib. Wrap and relate to Sipser's diagonalization argument |
| 5.1 | Undecidable problems from language theory | Formalize specific reductions (e.g., A_TM ≤_m HALT_TM) |
| 5.2 | A simple undecidable problem | Post correspondence problem (likely original work) |
| 5.3 | Mapping reducibility | Use Mathlib's `Reduce.lean`. Connect to Sipser's presentation |
| 6.1 | Recursion theorem | Formalize (not specifically in Mathlib) |
| 6.2 | Decidability of logical theories | Connect to Mathlib's logic foundations |
| 6.3 | Turing reducibility & information | Use `TuringDegree.lean`, `RecursiveIn.lean` |

**Difficulty**: Moderate. Strong foundations, careful bridging needed.

---

### Phase 4: Complexity Theory (Sipser Chapters 7–10)

The most challenging and least formalized area. Research-level for later chapters.

| Sipser Section | Topic | Work Required |
|---------------|-------|--------------|
| 7.1–7.2 | Time complexity, CLASS(P) | Extend `TMComputable.lean`. Use explicit polynomial bounds (not Big-O) |
| 7.3 | CLASS(NP) | Use Cook's verifier-based definition. Reference LeanMillenniumPrizeProblems |
| 7.4–7.5 | NP-completeness, Cook-Levin | **Major gap: Formalize SAT, 3SAT, Cook-Levin theorem.** Significant research contribution |
| 8.1–8.3 | Space complexity, PSPACE | **Define from scratch.** Formalize Savitch's theorem |
| 8.4–8.6 | PSPACE-completeness, L, NL | Define log-space, NL-completeness |
| 9 | Intractability | Hierarchy theorems, relativization, circuit complexity |
| 10 | Advanced topics | Probabilistic computation, interactive proofs. Research-level |

**Difficulty**: Very high.

---

## Design Principles

1. **Depend on Mathlib4** — import and build on existing definitions rather than reinventing them
2. **Predicate-based definitions** — use `Language.IsRegular`, `Language.IsContextFree`, etc. rather than tying definitions to specific representations
3. **Explicit polynomial bounds** — use concrete bounds (e.g., `37 * n ^ 2`) rather than Big-O notation in formal proofs (per Lean community recommendation)
4. **Existential complexity** — for complexity classes, prove machines *exist* rather than constructing them explicitly
5. **Cite sources** — follow `CITATIONS.md` for attributing definitions and proof strategies
6. **Coordinate with CSLib** — avoid duplicating work; contribute upstream where possible

## Key Challenges

- **Regex↔DFA equivalence** is the largest automata theory gap in Mathlib. Contributing a proof here has high community value.
- **Encoding issues**: Representing complex types as natural numbers for Partrec is unwieldy. Prefer TM-based computability (`TM2ComputableInPolyTime`) for complexity theory.
- **Universe polymorphism**: Keep types in the smallest universe possible. Mathlib's `ContextFreeGrammar` restricts nonterminals to `Type` for simplicity.
- **Constructive vs. classical**: Some of Sipser's proofs are inherently classical (diagonalization, nonconstructive existence). Use `Classical.choice` and `Decidable` instances as needed.
