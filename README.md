# Even-cycle-intersecting families of permutations of odd degree (Lean 4)

**Theorem.** Let `n ≥ 3` be odd. If `F ⊆ Sₙ` and `a⁻¹b` has a cycle of even length for all
distinct `a, b ∈ F`, then `|F| ≤ 2^(n-2)`.

This halves Lindzey's bound `2^(n-1)` (arXiv:2601.12613) for odd `n`. The bound is attained for
`n = 3, 5, 7` and for every `n = 2^m + 1` with `m ≥ 1`. In particular, the largest such family in `S₇` has
exactly 32 members; the matching family of 32 is due to Alexander W
(https://github.com/8xp4jtb47i5h/eventown7-lean).

```lean
theorem ECI.eci_odd (n : ℕ) (hodd : Odd n) (h3 : 3 ≤ n) (F : Finset (Perm (Fin n)))
    (hF : ∀ a ∈ F, ∀ b ∈ F, a ≠ b → ∃ x, Even (minimalPeriod (⇑(a⁻¹ * b)) x)) :
    F.card ≤ 2 ^ (n - 2)
```

`minimalPeriod σ x` is the length of the cycle of `σ` through `x`.

## Build

Requires [elan](https://github.com/leanprover/elan). The toolchain is `leanprover/lean4:v4.37.0-rc2`,
and Mathlib is pinned at commit `0c200c9b54fe785fbaeea52be8f47c60245788bc`.

```
lake exe cache get      # download prebuilt Mathlib
lake build
lake env lean AxCheck.lean
```

Expected axiom output: `[propext, Classical.choice, Quot.sound]`. There is no `sorry` and no
`native_decide`.

## Files

| File | Content |
|---|---|
| `ECI/CauchyBinet.lean` | A symmetrised Cauchy–Binet identity over maps `T → [n]` |
| `ECI/Minors.lean` | `det(1+N) + det(1-N)` as a weighted sum of principal minors of even size |
| `ECI/PermMat.lean` | Permutation matrices and the projection `P = I - J/n` |
| `ECI/Cycle.lean` | An even cycle gives eigenvalue `-1`. A cycle shorter than `n` gives eigenvalue `1` on the sum-zero space |
| `ECI/Diag.lean` | `det(1+P) = 2^(n-1)` and `det(1-P) = 0` |
| `ECI/Main.lean` | Feature vectors, the Gram identity, and the main theorem |

## Proof outline

1. For `g ∈ Sₙ`, set `N = Π_g P`. The proof uses a weighted family of minors of `P Π_g` as a feature
   vector, and the inner product of two such vectors equals `(det(I+N) + det(I-N))/2`, where `g`
   is `a⁻¹b`.
2. If `g` has an even cycle, `det(I+N) = 0`. If moreover `n` is odd, `det(I-N) = 0` as well.
3. On the diagonal (`g = 1`) the value is `2^(n-2)`.
4. A Gram (Cauchy–Schwarz) argument then gives `|F|² ≤ |F| · 2^(n-2)`.

The paper gives a determinant proof of the same upper bound.

## Supporting computations (`checks/`)

These are not part of the proof; the note reports their results and they can be rerun.

| File | Run | Checks |
|---|---|---|
| `hooks.py` | `python3 checks/hooks.py` | `Ψ(1) = 2^(n-2)` and `Ψ = 0` on every class with an even cycle, odd `n ≤ 15` (exact, Murnaghan–Nakayama) |
| `delsarte.py` | `python3 checks/delsarte.py 7` | Delsarte LP bound and exact rational dual certificate (needs `scipy`) |
| `eci.c` | `cc -O2 -o eci checks/eci.c && ./eci 6` | Exact maximum ECI family for small `n` (branch and bound) |
| `sat_check.py` | `python3 checks/sat_check.py 5 9` | Independent SAT check, `n ≤ 5` (needs `python-sat`) |
| `check_family.py` | `python3 checks/check_family.py checks/s5_family.txt` | ECI property of a listed family (all ordered pairs) |

`s5_family.txt` is the non-subgroup extremal family in `S₅` from the note. For the `S₇` family of 32,
take the list from Alexander W's repository and run `check_family.py` on it.

## Authors

Kevin Buehler (GitHub: Kbuehler17), with AI assistance. An AI mathematics assistant found the proof
and wrote this formalisation under the author's direction. The author is responsible for the
content.
