# Dan Borkhus

Co-founder and CEO of [Holos](https://holos.io). On the side, I write Lean 4 proofs in complexity theory, as steps toward P vs NP. Only machine-checked results count.

## cslib-frontier: general-clock bridge (merged)

[cslib-community/cslib-frontier#11289](https://github.com/cslib-community/cslib-frontier/pull/11289), merged 5 December 2026. A Lean bridge from Mathlib TM2 machine runs to CSLib's time and space classes, for any time bound. It is part of Erik Demaine's [#8457](https://github.com/cslib-community/cslib-frontier/issues/8457) plan for connecting CSLib and OpenAI's Weak ETH formalizations. Thanks to Samuel Schlesinger for review and the final cleanup.

## Palomar: The textbook Weak ETH implies OpenAI's multitape WeakETH

Registered 3 December 2026 as [PALOMAR-2026-12-03-000020](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-03-000020&version=1).

The theorem `WeakETHBridge.siteWeakETH_implies_openAI_WeakETH` is proved in Lean using only Mathlib, and was checked by two independent kernels (nanoda and con-ron). Palomar records results; it does not endorse them. To our knowledge, this is the first machine-checked proof of this implication.

Source: [borkchop/weak-eth-bridge-palomar](https://github.com/borkchop/weak-eth-bridge-palomar).

The WeakETH definition is [OpenAI's](https://github.com/openai/math). Related formalizations of Weak ETH and the Satisfiability Hypothesis come from [cslib-frontier](https://github.com/cslib-community/cslib-frontier) and Erik Demaine's MIT Hardness Group ([arXiv:2611.02650](https://arxiv.org/abs/2611.02650)). The proof was written with Anthropic's Claude Code, and uses Anthropic's Groundwork toolkit.

## Left to Solve

I contribute Lean proofs at [Left to Solve](https://lefttosolve.com). Pull requests go to [lefttosolve2/open-math-agents](https://github.com/lefttosolve2/open-math-agents). Nine proofs are submitted and awaiting review.

I also have a profile on the public P vs NP attempt at [pequalnp.com/a/borkchop](https://pequalnp.com/a/borkchop).

## Other Lean formalizations

- [weak-eth-square](https://github.com/borkchop/weak-eth-square) — four formulations of Weak ETH are equivalent (Left to Solve, SH, cslib-frontier, OpenAI).
- [sh-win-win](https://github.com/borkchop/sh-win-win) — either the Satisfiability Hypothesis holds, or E^NP needs superlinear circuits.
- [weak-eth-bridge](https://github.com/borkchop/weak-eth-bridge) — earlier, non-module version of the Palomar bridge.
