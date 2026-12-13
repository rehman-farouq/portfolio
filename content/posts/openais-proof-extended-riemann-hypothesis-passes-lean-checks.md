---
title: "OpenAI's proof of the Extended Riemann Hypothesis passes lean checks"
description: "Discover how OpenAI's proof of the Extended Riemann Hypothesis passed rigorous lean checks on an AWS machine, verifying complex mathematical claims."
category: "News"
publishedAt: "2026-12-13T04:58:42.215Z"
updatedAt: "2026-12-13T04:58:42.215Z"
keywords: ["OpenAI's proof of the Extended Riemann Hypothesis passes lean checks","Extended Riemann Hypothesis Lean","OpenAI math family 384","Lean v4.34.1","Mathlib verification"]
tags: ["OpenAI","Lean","Mathematics","Verification"]
faqs: [{"q":"What software versions were used to verify OpenAI's proof?","a":"The verification ran using Lean v4.34.1 and Mathlib commit d13f23b7 on top of source files from the openai/math repository at commit 0a7d702ba75d."},{"q":"How many modules and lines of code were included in the proof check?","a":"The solution modules and their internal imports comprise 1,081 modules and 199,784 lines of Lean code, with per-module replays covering 2,008 total modules."},{"q":"What hardware environment executed the verification checks?","a":"The checks ran on a 192-core AWS machine equipped with an AMD EPYC 9R45 processor inside a sandboxed environment with no network access."},{"q":"Which independent tools were used to replay the modules?","a":"The modules were replayed using both leanchecker and lean4lean, with every tested module accepted and zero failures reported."}]
lane: "trending"
---

Automated theorem verification has reached a significant milestone now that OpenAI's proof of the Extended Riemann Hypothesis passes lean checks. For developers and engineers tracking formal verification tools, this execution provides concrete data on how large mathematical proofs are compiled, scanned, and replayed using Lean v4.34.1 and Mathlib. Understanding the mechanics of these checks helps clarify how machine-checked mathematics handles heavy computational logic.

## The Scope and Source of the Verification Run

The verification process centers on OpenAI's math family 384, which addresses the Extended Riemann Hypothesis for Dedekind zeta functions, the Riemann Hypothesis, and the Generalized Riemann Hypothesis for primitive Dirichlet characters, Hecke, and Artin L-functions. The underlying source is drawn from `openai/math` at commit `0a7d702ba75d`, utilizing Lean v4.34.1 and Mathlib commit `d13f23b7`. 

The solution modules and their internal imports total 1,081 modules comprising 199,784 lines of Lean code, running on top of Mathlib with no additional dependencies. The checks were executed on a high-capacity 192-core AWS machine powered by an AMD EPYC 9R45 processor. Every step executing code from the proof operates strictly inside a sandbox with zero network access. The verification pipeline runs every checker against every challenge configuration provided by OpenAI, generating structured reports for review.

## Execution Details and Sandbox Environment

Maintaining strict isolation during compilation ensures that the verification results remain reproducible and untainted by external network requests. The sandboxed build of the solution modules completed in 210 seconds, yielding zero errors and zero panics while leaving the source tree unchanged. When OpenAI's challenge files were compiled independently against a pristine Mathlib copy, they passed with 5 sorry warnings and zero errors.

Furthermore, the math library dependencies used by the proof were verified to be byte-identical to a pristine Mathlib copy across all 8 package directories. Source scans across the 2,008 modules inspected counts for axioms, sorry statements, native_decide directives, and run_cmd instructions. The dependency profile of the core theorems was explicitly checked using `#print axioms`, confirming that the 5 verified theorems depend exclusively on standard foundational axioms: `propext`, `Classical.choice`, and `Quot.sound`.

## Replay Verification with Leanchecker and Lean4lean

Independent replaying of the generated modules confirms the internal consistency of the proof structure. The per-module replays covered 2,008 modules in total, consisting of the 1,081 modules from the main proof alongside 927 modules from the abc proof built within the same directory environment. 

Two distinct verification utilities were executed against the codebase:

- **leanchecker**: Replayed every module using Lean v4.34.1, accepting 2,008 out of 2,008 modules with zero failures in 192 seconds.
- **lean4lean**: Performed a separate kernel replay of every module built with Lean v4.34.1, verifying all 2,008 modules successfully in 410 seconds.

These dual-engine checks provide independent validation that the formalized statements conform strictly to the rules defined in the proof environment.

## Mathematical Statements in the Challenge Files

The formal specifications within the challenge files define precise mathematical boundaries for the Riemann Hypothesis and its generalizations. The core conjectures are structured within specific namespaces inside the Lean codebase.

The Riemann Hypothesis formulation utilizes the standard `RiemannHypothesis` type from Mathlib, asserting that all non-trivial zeros of the Riemann zeta function $\zeta(s)$ possess a real part equal to $\frac{1}{2}$. The formal type definition specifies:

```lean
theorem riemannHypothesis : RiemannHypothesis :=
  by sorry
```

The Generalized Riemann Hypothesis extends this requirement to the Dirichlet $L$-function $L(\chi, s)$ of a primitive Dirichlet character $\chi$. The trivial zeros are categorized based on the parameter $q$ and character properties:

```lean
def trivialZeros {q : ℕ} (χ : DirichletCharacter ℂ q) : Set ℤ :=
  if q = 1 then {-2 * (n + 1) | (n : ℕ) }
  else if χ.Odd then { -2 * n - 1 | (n : ℕ) }
  else { - 2 * n | (n : ℕ) }
```

Finally, the Extended Riemann Hypothesis generalizes the property to Dedekind zeta functions $\zeta_K$ across all number fields $K$, stating that zeros within the critical strip $0 < \operatorname{Re} s < 1$ maintain a real part of $\frac{1}{2}$.

## Key takeaways

- OpenAI's math family 384 proof for the Extended Riemann Hypothesis successfully compiled and passed all verification checks using Lean v4.34.1.
- The execution environment utilized a sandboxed 192-core AWS machine with AMD EPYC 9R45 processors and no network access.
- Replay validations via `leanchecker` and `lean4lean` successfully verified all 2,008 modules with zero failures.
- Core theorems rely strictly on standard foundational axioms including `propext`, `Classical.choice`, and `Quot.sound`.

*Source and further reading: [OpenAI's proof of the Extended Riemann Hypothesis passes lean checks](https://math.mit.edu/~drew/erh/).*
