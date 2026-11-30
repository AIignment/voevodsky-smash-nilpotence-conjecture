---
id: "pm-150-formalize"
type: step
program: "voevodsky-smash-nilpotence-conjecture"
title: "Formalize Voevodsky's Smash-Nilpotence Conjecture in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/voevodsky-smash-nilpotence-conjecture/#step-pm-150-formalize"
tags:
  - agihome/step
  - agihome/program/voevodsky-smash-nilpotence-conjecture
  - agihome/status/verified
---

# Formalize Voevodsky's Smash-Nilpotence Conjecture in Lean 4

Program: [[programs/voevodsky-smash-nilpotence-conjecture/index|Voevodsky's Smash-Nilpotence Conjecture]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Voevodsky's Smash-Nilpotence Conjecture: For every field k, every smooth projective k-variety X of dimension d, every integer 0<=r<=d, and every class alpha in CH^r(X)_Q (codimension-r cycles modulo rational equivalence with rational coefficients), assume deg(alpha.beta)=0 for every beta in CH^(d-r)(X)_Q. Voevodsky's smash-nilpotence assertion is that there exists an integer N>=1, depending on alpha, for which the N-fold EXTERNAL product alpha times ... times alpha is zero in CH^(Nr)(X^N)_Q, where X^N is the fibre product over k. No algebraic-closure, characteristic-zero or geometric-connectedness hypothesis is imposed; disconnected smooth projective schemes are interpreted on their pure-dimensional components. The reverse implication, smash-nilpotent implies numerically trivial, is known, so this is equality of numerical and smash equivalence for rational cycles. Neither intersection powers on X, composition powers of correspondences, integral coefficients, nor a uniform or computable exponent replaces this assertion.

## Dependencies

### Unlocks

- [[programs/voevodsky-smash-nilpotence-conjecture/pm-150-frontier|Map barriers, subcases & attack frontier for Voevodsky's Smash-Nilpotence Conjecture]]

<!-- agihome:end -->

## Notes
