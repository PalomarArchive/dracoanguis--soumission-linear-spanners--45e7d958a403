# Temporal cliques admit linear spanners — Palomar submission

This repository submits to the [Palomar](https://palomar-registry.org) registry of Lean-verified
mathematics the theorem of Júlia Baligács (*Temporal Cliques Admit Linear Spanners*,
arXiv:2606.05156v1, 2026): every temporal clique on `n` vertices admits a temporal spanner with
at most `7n` edges, hence of size `O(n)`.

It contains only the statement and the bridge to the proof. The proof itself is in the
[temporal-graphs](https://gitlab.unige.ch/tgl/temporal-graphs) library (Lean 4 and Mathlib),
which [`lakefile.toml`](lakefile.toml) requires at its release `alpha-0.2.0`, through the GitHub
mirror [dracoanguis/temporal-graphs](https://github.com/dracoanguis/temporal-graphs) at the full
commit `6f15fa3` (that release on the branch prepared for Palomar, where every Lean file is a
module). For Palomar this repository is a *thin wrapper*, and the library at that commit is the
substantive formalization ([`formalization.yaml`](formalization.yaml), `repository`); Mathlib and
the other dependencies come with it, at the revisions of its manifest. The work is part of the
master's thesis of Ethan Bargaud-Arm (Université de Genève), supervised by Arnaud Casteigts and
Karine Altisen.

## Files

- [`LinearSpanners/Challenge.lean`](LinearSpanners/Challenge.lean) (module
  `LinearSpanners.Challenge`): the statement of record. It imports Mathlib only and
  describes a temporal clique by a labelling `lab : Sym2 V → ℕ` of the edges of the complete graph
  on a finite type `V`, locally injective (two edges sharing an endpoint have distinct labels),
  with journeys of non-decreasing labels and spanners given as finite sets of edges. On these
  simple, locally injective cliques, non-strict and strict journeys give the same reachability.
  It states two theorems, with deliberate `sorry` holes:
  - `TemporalCliqueSpanners.exists_isTemporalSpanner_card_le_seven_mul`: at most `7n` edges;
  - `TemporalCliqueSpanners.exists_isBigO_isTemporalSpanner_linear`: the `O(n)` form, with one
    bound function for all temporal cliques.
- [`LinearSpanners/Solution.lean`](LinearSpanners/Solution.lean) (module
  `LinearSpanners.Solution`): repeats the definitions of the Challenge verbatim and proves
  both theorems from the library (`Subgraph.exists_isSpannerOf_ncard_le_seven_mul`,
  `Subgraph.exists_isBigO_isSpannerOf_linear`): the labelling defines a temporal graph whose
  clique has a spanner, whose edges form the required set and whose walks are journeys.
- [`comparator.json`](comparator.json): the compared theorems and the permitted axioms
  (`propext`, `Quot.sound`, `Classical.choice`).
- [`formalization.yaml`](formalization.yaml): sources, provenance, use of AI and review.

Both modules live under `LinearSpanners/` because the library at the pinned commit has its own
`Challenge` and `Solution` (those of the `O(n log n)` entry) at its top level.

The definitions of the Challenge are those of the `O(n log n)` entry
[`PALOMAR-2026-10-23-000009`](https://palomar-registry.org/entry?id=PALOMAR-2026-10-23-000009&version=1),
verbatim, so that both entries talk about the same objects. The two proofs share the
dismountability reduction of Carnevale, Casteigts and Corsini (SAND 2025) and a generic induction
on cliques, and differ only in the case of non-dismountable cliques.

## Checking

The toolchain is pinned by [`lean-toolchain`](lean-toolchain) (install it with
[elan](https://github.com/leanprover/elan)).

```sh
lake exe cache get        # Mathlib's prebuilt files
lake build                # the library at alpha-0.2.0, Challenge and Solution
lake comparator --paranoid
```

`lake comparator` checks that each Solution theorem proves the Challenge statement with the
permitted axioms only, through Lean's kernel and the external checkers bundled with Lean
(`lean4lean`, `nanoda`, `con-leche`, `con-ron`). It needs `bwrap` (Linux); on macOS, add
`--inadvisably-no-sandbox`.

## References

1. Júlia Baligács, *Temporal Cliques Admit Linear Spanners*, arXiv:2606.05156v1, 2026. The
   theorem numbers cited are those of arXiv v1.
2. Daniele Carnevale, Arnaud Casteigts & Timothée Corsini, *Dismountability in Temporal Cliques
   Revisited*, SAND 2025, LIPIcs 330, 6:1–6:18. doi:10.4230/LIPIcs.SAND.2025.6.
3. Sebastian Angrick et al., *How to Reduce Temporal Cliques to Find Sparse Spanners*, ESA 2024,
   LIPIcs 308, 11. doi:10.4230/LIPIcs.ESA.2024.11.
4. Arnaud Casteigts, Joseph G. Peters & Jason Schoeters, *Temporal Cliques Admit Sparse
   Spanners*, ICALP 2019 / JCSS 2021.

## License

Apache License 2.0 — see [`LICENSE`](LICENSE).
