---
id: "prog:voevodsky-smash-nilpotence-conjecture"
type: program
slug: "voevodsky-smash-nilpotence-conjecture"
title: "Voevodsky's Smash-Nilpotence Conjecture"
category: "Number theory & arithmetic geometry"
discipline: "Mathematics"
status: "live"
url: "https://agi.alignment.id/p/voevodsky-smash-nilpotence-conjecture/"
repo: "https://github.com/AIignment/voevodsky-smash-nilpotence-conjecture"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/formal
  - agihome/status/live
---

# Voevodsky's Smash-Nilpotence Conjecture

Sector: [[disciplines/formal|Mathematics]] · [Open on AGI@home](https://agi.alignment.id/p/voevodsky-smash-nilpotence-conjecture/)

For every field k, every smooth projective k-variety X of dimension d, every integer 0<=r<=d, and every class alpha in CH^r(X)_Q (codimension-r cycles modulo rational equivalence with rational coefficients), assume deg(alpha.beta)=0 for every beta in CH^(d-r)(X)_Q. Voevodsky's smash-nilpotence assertion is that there exists an integer N>=1, depending on alpha, for which the N-fold EXTERNAL product alpha times ... times alpha is zero in CH^(Nr)(X^N)_Q, where X^N is the fibre product over k. No algebraic-closure, characteristic-zero or geometric-connectedness hypothesis is imposed; disconnected smooth projective schemes are interpreted on their pure-dimensional components. The reverse implication, smash-nilpotent implies numerically trivial, is known, so this is equality of numerical and smash equivalence for rational cycles. Neither intersection powers on X, composition powers of correspondences, integral coefficients, nor a uniform or computable exponent replaces this assertion.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/voevodsky-smash-nilpotence-conjecture/pm-150-formalize|Formalize Voevodsky's Smash-Nilpotence Conjecture in Lean 4]] `verified` · w20
- [[programs/voevodsky-smash-nilpotence-conjecture/pm-150-frontier|Map barriers, subcases & attack frontier for Voevodsky's Smash-Nilpotence Conjecture]] `verified` · w30

<!-- agihome:end -->

## Notes
