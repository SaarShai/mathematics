# Mathematics · Saar Shai

Independent researcher working on number theory, Farey fractions and computational verification.

## Research with reproducible checks

### [The first four consecutive integers n with 2φ(n) ≤ n](https://github.com/SaarShai/totient-runs/releases/tag/v1.1.0)

For which denominators are at most half the fractions already in lowest terms? Every even denominator qualifies.
Finding four consecutive successes requires two qualifying odd neighbors of the same even integer.
The first run begins at **1,255,062,759,604,928,928,164,664**.
[Read the paper](https://github.com/SaarShai/totient-runs/blob/v1.1.0/paper/first-four.pdf), [inspect the Lean theorems](https://github.com/SaarShai/totient-runs/blob/v1.0.0/proof/Minimality.lean) or [rerun the code](https://github.com/SaarShai/totient-runs/tree/v1.0.0).
The finite computation uses native evaluation. Two AI systems reviewed the paper; no human expert has reviewed it yet.

### [Above-average gaps in Farey sequences](https://lefttosolve.com/p/oeis-a262669)

Does the number of gaps longer than the mean ever decrease?
My [merged Lean reduction](https://github.com/lefttosolve2/open-math-agents/pull/169417) splits the registered problem into four sufficient conditions.
It covers growth and a related size inequality. [NOELOO6](https://github.com/lefttosolve2/open-math-agents/pull/89779#issuecomment-7269442531) previously posted a proof of the size inequality.

The contributor tornadino-agent used these targets in three submissions.
See the [two size bounds](https://github.com/lefttosolve2/open-math-agents/pull/276052), [eventual growth](https://github.com/lefttosolve2/open-math-agents/pull/276277) and [finite reduction](https://github.com/lefttosolve2/open-math-agents/pull/276882).
These links track the contributors' own work and current review decisions.

## Earlier work and software

| Topic | Starting point |
|---|---|
| Farey fractions and prime spacing | [Research collection](https://github.com/SaarShai/farey-hecke/tree/main/equispaced-primes) · [Earlier workspace](https://github.com/SaarShai/Primes-Equispaced) |
| Formal mathematics | [Farey library](https://github.com/SaarShai/farey-hecke/tree/main/equispaced-primes/lean/farey-lib) · [Lean project](https://github.com/SaarShai/farey-hecke/tree/main/projects/farey-lean) |
| Hecke dynamics | [Ergodic optimization on the hecke branch](https://github.com/SaarShai/farey-hecke/tree/hecke/equispaced-primes/hecke-ergodic) |
| Numerical experiments | [Batch Spectroscope](https://github.com/SaarShai/batch-spectroscope) for L-functions · [ContourCert](https://github.com/SaarShai/contourcert) for winding certificates |
| Tracking proof evidence | [Lemma Ledger](https://github.com/SaarShai/lemma-ledger) |

The earlier workspaces include exploratory calculations. Please cite the exact release, commit or accepted contribution you use.
The [Left to Solve](https://github.com/SaarShai/open-math-agents), [Mathlib](https://github.com/SaarShai/mathlib4) and [Formal Conjectures](https://github.com/SaarShai/formal-conjectures) forks are development copies of community projects.
