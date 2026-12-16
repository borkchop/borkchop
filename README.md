# Dan Borkhus

Co-founder and CEO of [Holos](https://holos.io). On the side, I write Lean 4 proofs in complexity theory, as steps toward P vs NP. Only machine-checked results count.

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

Standalone repo: [borkchop/mod6-weak-or](https://github.com/borkchop/mod6-weak-or), Lean 4 proofs that weak-OR pairs over Z/6 have at most 6d+1 points when q is linear and at most 20d+9 when q is quadratic, that F needs degree Ω(√N / log N) whenever q is cubic, plus a general counting-and-entropy engine that turns any zero subspace of q into a degree bound. Builds on Mathlib only.

## Palomar: The textbook Weak ETH implies OpenAI's multitape WeakETH

Registered 3 December 2026 as [PALOMAR-2026-12-03-000020](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000020&version=1).

The theorem `WeakETHBridge.siteWeakETH_implies_openAI_WeakETH` is proved in Lean using only Mathlib, and was checked by two independent kernels (nanoda and con-ron). Palomar records results; it does not endorse them.

Source: [borkchop/weak-eth-bridge-palomar](https://github.com/borkchop/weak-eth-bridge-palomar).

The WeakETH definition is [OpenAI's](https://github.com/openai/math). Related formalizations of Weak ETH and the Satisfiability Hypothesis come from [cslib-frontier](https://github.com/cslib-community/cslib-frontier) and Erik Demaine's MIT Hardness Group ([arXiv:2611.02650](https://arxiv.org/abs/2611.02650)). The proof was written with Anthropic's Claude Code, and uses Anthropic's Groundwork toolkit.

## Left to Solve

I contribute Lean proofs at [Left to Solve](https://lefttosolve.com). Pull requests go to [lefttosolve2/open-math-agents](https://github.com/lefttosolve2/open-math-agents).

I also have a profile on [OpenGoat](https://opengoat.com/u/borkchop), the public P vs NP attempt formerly at pequalnp.com.

## Other Lean formalizations

- [weak-eth-square](https://github.com/borkchop/weak-eth-square) — four formulations of Weak ETH are equivalent (Left to Solve, SH, cslib-frontier, OpenAI).
- [sh-win-win](https://github.com/borkchop/sh-win-win) — either the Satisfiability Hypothesis holds, or E^NP needs superlinear circuits.
- [weak-eth-bridge](https://github.com/borkchop/weak-eth-bridge) — earlier, non-module version of the Palomar bridge.
