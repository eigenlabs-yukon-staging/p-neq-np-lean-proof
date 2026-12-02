# Rung 3: P ≠ NP iff SAT lies in no DTIME(n^k + k)

**Declared rung:** 3 (35 points).

**Theorem:** `PEqualNP.Outside.P_ne_NP_iff_SAT_not_mem_DTIME`

**Statement (exactly as in the ladder table):**

```lean
PEqualNP.Library.P ≠ PEqualNP.Library.NP ↔ ∀ k : ℕ, PEqualNP.Search.SAT ∉ PEqualNP.Library.DTIME (fun n : ℕ => n ^ k + k)
```

**Proving file:** `lean/PEqualNP/Outside/P_ne_NP_iff_SAT_not_mem_DTIME.lean`

Reference: `brilliant-hq/pequalnp-proofs` at commit `364123c9dcfa1899438ad3b87670bb55f7c3ddae`,
Lean `leanprover/lean4:v4.36.0`, Mathlib `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`.

This submission does **not** claim P ≠ NP or any lower bound for SAT. It proves the
equivalence. Both sides stay open.

## The file

The file has three import lines, all modules of the reference project at the pinned commit,
and then the single theorem. It declares nothing else: no helper, no notation, no instance, no
`open`, no option and no comment. So nothing in the file can change what the statement means.
It contains none of `sorry`, `admit`, `axiom`, `native_decide`, `unsafe`, `implemented_by`
or `extern`.

```lean
import PEqualNP.Library.L004
import PEqualNP.Library.L018
import PEqualNP.Library.L031

theorem PEqualNP.Outside.P_ne_NP_iff_SAT_not_mem_DTIME :
    PEqualNP.Library.P ≠ PEqualNP.Library.NP ↔
      ∀ k : ℕ, PEqualNP.Search.SAT ∉ PEqualNP.Library.DTIME (fun n : ℕ => n ^ k + k) := by
  have hsat := PEqualNP.Library.L018 PEqualNP.Search.SAT PEqualNP.Library.L031
  have hP := PEqualNP.Library.L004 PEqualNP.Search.SAT
  constructor
  · intro hne k hk
    exact hne (hsat.mp (hP.mpr ⟨k, hk⟩))
  · intro hall heq
    obtain ⟨k, hk⟩ := hP.mp (hsat.mpr heq)
    exact hall k hk
```

## Reference theorems used (statements at the pinned commit)

| Theorem | File (SHA-256 at the pinned commit) | Statement |
|---|---|---|
| `PEqualNP.Library.L004` | `lean/PEqualNP/Library/L004.lean` (`b6fc1da2e58da601159a5a2b713da7aeb035db58e17afbf1559e064be06dedfa`) | `∀ L : Language Bool, L ∈ PEqualNP.Library.P ↔ ∃ k : ℕ, L ∈ PEqualNP.Library.DTIME (fun n : ℕ => n ^ k + k)` |
| `PEqualNP.Library.L018` | `lean/PEqualNP/Library/L018.lean` (`c4438d32cd56ab637c820712ede2675c59a8f545191c2dd686e1522b462d89b0`) | `∀ L : Language Bool, PEqualNP.Library.NPComplete L → (L ∈ PEqualNP.Library.P ↔ PEqualNP.Library.P = PEqualNP.Library.NP)` |
| `PEqualNP.Library.L031` | `lean/PEqualNP/Library/L031.lean` (`504151a610c292d35f58f80703e051d0701937661d7aa1890bbb19ed8aea5c3d`) | `PEqualNP.Library.NPComplete PEqualNP.Search.SAT` |

The definitions read are `lean/PEqualNP/Defs/Base.lean`
(`6b010a3577605e43ecd3f9121c1c2d0cfa82d8cfeb204c89a2c23154bc166e04`) and
`lean/PEqualNP/Defs/Search.lean`
(`2df0484c0554e95c92bcedd7af3c3db95aa944d894dfe7c59bf6589d7c1368e5`).

All three are checked theorems of the reference library: L004 is proved directly in its file,
L018 from L010 (P ⊆ NP) and L016 (P is closed under polynomial-time reductions), and L031 is
the library's Cook–Levin theorem for the exact `encodeCNF` encoding of `PEqualNP.Search.SAT`.

## Map of the argument

Write `S := PEqualNP.Search.SAT` and `D k := PEqualNP.Library.DTIME (fun n => n ^ k + k)`.

1. `hsat : S ∈ P ↔ P = NP`. This is `L018` applied to `S` with the NP-completeness proof
   `L031`.
2. `hP : S ∈ P ↔ ∃ k, S ∈ D k`. This is `L004` applied to `S`.
3. (→) Assume `P ≠ NP`. Take `k` and `hk : S ∈ D k`. Then `hP.mpr ⟨k, hk⟩ : S ∈ P` and
   `hsat.mp` of it gives `P = NP`, which contradicts the assumption. So `S ∉ D k` for every `k`.
4. (←) Assume `∀ k, S ∉ D k` and `heq : P = NP`. Then `hsat.mpr heq : S ∈ P` and `hP.mp` gives
   some `k` with `S ∈ D k`, which contradicts the assumption at that `k`. So `P ≠ NP`.

`≠` unfolds to `→ False` and `∉` to `¬ (· ∈ ·)`, so `intro` on each goal is definitional.

The new work here is only how the three library theorems are combined. The substance, the
Cook–Levin construction and P as the union of the `n ^ k + k` classes, is in the reference
library.

## Local verification

I ran the reference checker of the pinned tree on this exact file on the solver machine:

    node tools/check-lean.mjs lean/PEqualNP/Outside/P_ne_NP_iff_SAT_not_mem_DTIME.lean <statement file> check

Its last line was `ACCEPTED (check)`. That run is context only. The hosted evaluator does not run
Lean, and the organizers' run of the reference checker is the formal check.
