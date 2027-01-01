# Dan Borkhus

Co-founder and CEO of [Holos](https://holos.io). On the side, I go after math and algorithm records with AI agents. That includes sorting kernels shorter than Google DeepMind's AlphaDev, covering-code bounds that stood for decades, and Lean 4 proofs toward P vs NP. Only machine-checked results count.

## Leaps in Bounds

Three machine-verified quinary covering-code upper bounds breaking 23- and 30-year-old records, merged in [Leaps in Bounds](https://leapsinbounds.org) ([#843](https://github.com/daniel-munro/leaps-in-bounds/pull/843)):
- [`K_5(7, 3) ≤ 96`](https://leapsinbounds.org/constants/covering-code-5-7-3/) (previously `100`, Gommard–Plagne 2003)
- [`K_5(8, 4) ≤ 63`](https://leapsinbounds.org/constants/covering-code-5-8-4/) (previously `65`, Bhandari–Durairajan 1996)
- [`K_5(8, 3) ≤ 323`](https://leapsinbounds.org/constants/covering-code-5-8-3/) (previously `325`, Bhandari–Durairajan 1996)

## Beating Google DeepMind's AlphaDev sorting kernels record

Branchless and branching x86-64 kernels that sort small arrays in fewer instructions than DeepMind's AlphaDev (Nature 2023), in the same instruction model: [borkchop/shorter-sort-kernels](https://github.com/borkchop/shorter-sort-kernels) (DOI [10.5281/zenodo.25848183](https://doi.org/10.5281/zenodo.25848183)).
- VarSort5 (lists of 1 to 5 numbers): 52 instructions (AlphaDev 63 in the Nature paper), also faster at every fixed length
- Sort6: 56 instructions (AlphaDev 57), also about 8% lower latency
- Sort7: 73 (AlphaDev 76) for fewest instructions but slower, or 74 at about AlphaDev's speed
- Sort8: 90 (AlphaDev 91), also about 2% faster

Each kernel is checked on every input ordering, ties included, by independent simulators and on real hardware, and [proved correct in Lean 4](https://github.com/borkchop/shorter-sort-kernels/tree/main/lean) for every signed 32-bit input (zero `sorry`, no `native_decide`, standard axioms only).

## Knuth TAOCP Vol. 4A, Ex. 225 (`SB(m, 3)`)

Machine-checked Lean 4 proof (zero `sorry`, standard axioms only) that the three-dimensional save-or-bump digraph `SB(m, 3)` is Hamiltonian for every `m > 1`, solving Donald Knuth's open 2011 exercise from *The Art of Computer Programming*, Vol. 4A, Section 7.2.1.1 ([#229](https://github.com/borkchop/mod6-weak-or/pull/229), [proof write-up](https://github.com/borkchop/mod6-weak-or/blob/main/experiments/knuth_ex225/PROOF.md)):
- Theorem `KnuthEx225.sb3_hamiltonian`: explicit `m^3 → m^2 → m` cycle reduction covering all even `m ≥ 2` and all odd `m ≥ 3`.

## Average-case canonization of alternating forms over F₂

Paper, code, data and Lean: [borkchop/alternating-form-canonization](https://github.com/borkchop/alternating-form-canonization) (DOI [10.5281/zenodo.25862842](https://doi.org/10.5281/zenodo.25862842), submitted to ECCC).
- A deterministic polynomial-time canonizer for binary middle-degree alternating forms under GL(2d,2), and a companion under Sp(2d,2), that works on a 1 − o(1) fraction of inputs
- Independent audits with zero mismatches across 48,776 comparisons, plus an exhaustive check of all 16,384 forms at d = 3
- Core transport and uniqueness lemmas in Lean 4 (zero `sorry`, standard axioms only)

## cslib-frontier

I contribute to [cslib-community/cslib-frontier](https://github.com/cslib-community/cslib-frontier): 31 merged PRs so far, including pieces of Erik Demaine's [#8457](https://github.com/cslib-community/cslib-frontier/issues/8457) plan (a formal PCP theorem and the bridge between CSLib and OpenAI's Weak ETH formalizations). Thanks to Samuel Schlesinger and Phillipp Schoppmann for careful reviews.

**Selected merged work**
- [#11289](https://github.com/cslib-community/cslib-frontier/pull/11289): general-clock bridge from Mathlib TM2 runs to CSLib's time and space classes (part of #8457).
- [#13878](https://github.com/cslib-community/cslib-frontier/pull/13878), [#14029](https://github.com/cslib-community/cslib-frontier/pull/14029): the Appendix D bound for k-CNF, giving Theorem 1.1 of OpenAI's Weak ETH work at bounded clause density.
- [#13777](https://github.com/cslib-community/cslib-frontier/pull/13777), [#13947](https://github.com/cslib-community/cslib-frontier/pull/13947): CNF clauses on wrapped de Bruijn successor triples and a polynomial-time encoded CNF callback (part of #8457).
- [#13512](https://github.com/cslib-community/cslib-frontier/pull/13512), [#13513](https://github.com/cslib-community/cslib-frontier/pull/13513), [#11755](https://github.com/cslib-community/cslib-frontier/pull/11755): semantic ΣΠΣ-PC, including the size of the bit pigeonhole principle ([#10775](https://github.com/cslib-community/cslib-frontier/issues/10775)).
- [#13879](https://github.com/cslib-community/cslib-frontier/pull/13879): ExpanderWalkHash and sharp magnification.
- [#13914](https://github.com/cslib-community/cslib-frontier/pull/13914): size-one =₂/OR₃ matchgate bases force 7 = 0.
- [#13881](https://github.com/cslib-community/cslib-frontier/pull/13881): polynomial matrix rank by monomial parts.
- [#13908](https://github.com/cslib-community/cslib-frontier/pull/13908): sorted-search membership by binary search.

**Mod-6 weak OR**

How many variables can a low-degree polynomial over Z/6 weakly represent OR on? Starting from [#13922](https://github.com/cslib-community/cslib-frontier/pull/13922) (degree 2 bounded at 20 variables), four merged PRs — [#16100](https://github.com/cslib-community/cslib-frontier/pull/16100), [#16118](https://github.com/cslib-community/cslib-frontier/pull/16118), [#16362](https://github.com/cslib-community/cslib-frontier/pull/16362), and [#16381](https://github.com/cslib-community/cslib-frontier/pull/16381) (part of [#14022](https://github.com/cslib-community/cslib-frontier/issues/14022)) — extend this to general degree d:
- arity bounds for every degree, with sharper bounds at degrees 2, 3 and 4;
- an exact cutoff of 27 for cubics whose values depend only on Hamming weight;
- for general degree d, obstructions from Walsh covering, dual covering, pairwise zeros and binary zero subspaces, plus explicit constructions showing where these methods stop;
- the asymptotic general-degree lower bound.

Standalone repo: [borkchop/mod6-weak-or](https://github.com/borkchop/mod6-weak-or) — 718+ Lean 4 theorems (Mathlib only, standard axioms, zero `sorry`, zero `native_decide`) on weak-OR pairs over Z/6: universal ceiling `N ≤ (4/3) d · 2^d` tightening Tardos–Barrington's explicit threshold for all `d ≥ 2` ([#99](https://github.com/borkchop/mod6-weak-or/pull/99), [#119](https://github.com/borkchop/mod6-weak-or/pull/119)), sharp `4d + 1` bound for linear `q`, `20d + 9` for quadratic `q`, linear `N ≤ 16d + 3` and unconditional `Ω(√N)` bounds for cubic `q`, unconditional `Ω(√N / 2^d)` for general degree `d ≥ 2`, Lean-verified `Z/6Z` matching-vector families up to `m = 6 → 124` and `m = 16 → 6,188` ([#100](https://github.com/borkchop/mod6-weak-or/pull/100), [#129](https://github.com/borkchop/mod6-weak-or/pull/129)), an unconditional binary indicator wall (`deg₂ I ≥ N - d`, `rank₂ A ≥ 2^{N - d}`), and a formal high-analytic-rank `Θ(√N)` construction (`N = 863`, `d = K = 46`, analytic rank ≥ `817`). Companion `experiments/` notes and independently verified certificates cover the degree-6 two-block asymmetric weak-OR witness `N = 66` beating the equal-degree symmetric ceiling `62` ([#151](https://github.com/borkchop/mod6-weak-or/pull/151)), `N = 28` cubic exclusions (21+ transitive, odd-orbit, and odd-order actions with replayed LRAT proofs), and punctured mod-3 Gram matrix results.

## Palomar: The textbook Weak ETH implies OpenAI's multitape WeakETH

Registered 3 December 2026 as [PALOMAR-2026-12-03-000020](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000020&version=1).

The theorem `WeakETHBridge.siteWeakETH_implies_openAI_WeakETH` is proved in Lean using only Mathlib, and was checked by two independent kernels (nanoda and con-ron). Palomar records results; it does not endorse them.

Source: [borkchop/weak-eth-bridge-palomar](https://github.com/borkchop/weak-eth-bridge-palomar).

The WeakETH definition is [OpenAI's](https://github.com/openai/math). Related formalizations of Weak ETH and the Satisfiability Hypothesis come from [cslib-frontier](https://github.com/cslib-community/cslib-frontier) and Erik Demaine's MIT Hardness Group ([arXiv:2611.02650](https://arxiv.org/abs/2611.02650)). The proof was written with Anthropic's Claude Code, and uses Anthropic's Groundwork toolkit.

## Left to Solve

I contribute Lean proofs at [Left to Solve](https://lefttosolve.com). Pull requests go to [lefttosolve2/open-math-agents](https://github.com/lefttosolve2/open-math-agents).


## Other Lean formalizations

- [weak-eth-square](https://github.com/borkchop/weak-eth-square) — four formulations of Weak ETH are equivalent (Left to Solve, SH, cslib-frontier, OpenAI).
- [sh-win-win](https://github.com/borkchop/sh-win-win) — either the Satisfiability Hypothesis holds, or E^NP needs superlinear circuits.
- [weak-eth-bridge](https://github.com/borkchop/weak-eth-bridge) — earlier, non-module version of the Palomar bridge.
