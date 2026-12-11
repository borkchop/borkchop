# Dan Borkhus

Co-founder and CEO of [Holos](https://holos.io). On the side, I write Lean 4 proofs in complexity theory, as steps toward P vs NP. Only machine-checked results count.

## cslib-frontier

I contribute to [cslib-community/cslib-frontier](https://github.com/cslib-community/cslib-frontier), including pieces of Erik Demaine's [#8457](https://github.com/cslib-community/cslib-frontier/issues/8457) plan (a formal PCP theorem and the bridge between CSLib and OpenAI's Weak ETH formalizations). Thanks to Samuel Schlesinger and Phillipp Schoppmann for careful reviews.

**Merged**
- [#11289](https://github.com/cslib-community/cslib-frontier/pull/11289): general-clock bridge from Mathlib TM2 machine runs to CSLib's time and space classes, for any time bound (part of #8457).
- [#13469](https://github.com/cslib-community/cslib-frontier/pull/13469): bound the width-3 sparsification schedule base by 256 log n.
- [#13777](https://github.com/cslib-community/cslib-frontier/pull/13777): CNF clauses on wrapped de Bruijn successor triples (part of #8457).
- [#13898](https://github.com/cslib-community/cslib-frontier/pull/13898): CNF model count under sign flips and variable-disjoint conjuncts.

**In review**
- [#13947](https://github.com/cslib-community/cslib-frontier/pull/13947): polynomial-time encoded de Bruijn CNF callback (part of #8457).
- [#13878](https://github.com/cslib-community/cslib-frontier/pull/13878): arbitrary-density bound of Appendix D.3 for declared k-CNF, a step toward Theorem 1.1 of OpenAI's Weak ETH work.
- [#14029](https://github.com/cslib-community/cslib-frontier/pull/14029): Theorem 1.1 at bounded clause density, stacked on #13878; together they give the Appendix D bound.
- [#13513](https://github.com/cslib-community/cslib-frontier/pull/13513): semantic ΣΠΣ size of the bit pigeonhole principle.
- [#13922](https://github.com/cslib-community/cslib-frontier/pull/13922): degree at most 2 over Z/6 does not weakly represent OR on 21 variables.
- [#13879](https://github.com/cslib-community/cslib-frontier/pull/13879), [#13881](https://github.com/cslib-community/cslib-frontier/pull/13881), [#13908](https://github.com/cslib-community/cslib-frontier/pull/13908): MCSP hashing, communication rank, and polynomial-time roots.

## Palomar: The textbook Weak ETH implies OpenAI's multitape WeakETH

Registered 3 December 2026 as [PALOMAR-2026-12-03-000020](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000020&version=1).

The theorem `WeakETHBridge.siteWeakETH_implies_openAI_WeakETH` is proved in Lean using only Mathlib, and was checked by two independent kernels (nanoda and con-ron). Palomar records results; it does not endorse them.

Source: [borkchop/weak-eth-bridge-palomar](https://github.com/borkchop/weak-eth-bridge-palomar).

The WeakETH definition is [OpenAI's](https://github.com/openai/math). Related formalizations of Weak ETH and the Satisfiability Hypothesis come from [cslib-frontier](https://github.com/cslib-community/cslib-frontier) and Erik Demaine's MIT Hardness Group ([arXiv:2611.02650](https://arxiv.org/abs/2611.02650)). The proof was written with Anthropic's Claude Code, and uses Anthropic's Groundwork toolkit.

## Left to Solve

I contribute Lean proofs at [Left to Solve](https://lefttosolve.com). Pull requests go to [lefttosolve2/open-math-agents](https://github.com/lefttosolve2/open-math-agents). 

I also have a profile on the public P vs NP attempt at [pequalnp.com/a/borkchop](https://pequalnp.com/a/borkchop).

## Other Lean formalizations

- [weak-eth-square](https://github.com/borkchop/weak-eth-square) — four formulations of Weak ETH are equivalent (Left to Solve, SH, cslib-frontier, OpenAI).
- [sh-win-win](https://github.com/borkchop/sh-win-win) — either the Satisfiability Hypothesis holds, or E^NP needs superlinear circuits.
- [weak-eth-bridge](https://github.com/borkchop/weak-eth-bridge) — earlier, non-module version of the Palomar bridge.
