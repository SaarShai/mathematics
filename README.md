# Mathematics · Saar Shai

Independent researcher working on finite geometry, number theory, Farey fractions and computational verification.

[ORCID](https://orcid.org/0009-0002-2266-7909) · [BibTeX for all five preprints](papers.bib)

## Research with reproducible checks

### [Counting linear sets of high minimum weight on a projective line](https://github.com/SaarShai/linear-set-counts)

There are **q² + 2q + 3** projective linear classes of spanning rank-four linear sets over the field of order q on the projective line over its quartic extension.
Using the completion theorem below, the paper counts **23 and 43** projective semilinear classes of binary supports with no weight-one points in the rank-11 degree-12 and rank-15 degree-16 cases, respectively.
[Read the paper](https://github.com/SaarShai/linear-set-counts/blob/main/companion.pdf) or [explore the catalogues and checks](https://github.com/SaarShai/linear-set-counts#reproduction).
Working preprint. Two AI systems reviewed the argument. It has not undergone human peer review.

### [Completing finite point sets without adding directions](https://github.com/SaarShai/affine-completion)

How far can a finite noncollinear point set grow without creating a new direction?
If every line in a determined direction that meets the set contains at least three of its points, the largest such extension is its affine span over a finite subfield.
The paper applies this to two conjectures on directions and to the possible ranks of linear sets.
[Read the paper](https://github.com/SaarShai/affine-completion/blob/main/paper/completion.pdf) or [rerun the finite checks](https://github.com/SaarShai/affine-completion/tree/main/verify).
Working preprint. Two AI systems reviewed the argument. It has not undergone human peer review.

### [Exceptional primes and factorizations of leading power sums over F_q[t]](https://github.com/SaarShai/exceptional-primes-power-sums)

Böckle and Thakur stated a list of hypotheses about the prime factors of power sums over polynomials with coefficients in a finite field.
The paper proves Hypothesis 6.3 for every q > 2, with a sharp digit-deletion threshold, and settles the ternary case of Hypothesis 6.1(1) quantitatively.
It proves Hypothesis 6.1(3) and gives counterexamples to Hypotheses 6.1(2), 6.1(4) and the final clause of 6.4 as printed. Hypothesis 6.1(1) for primes q > 3 remains open.
[Read the paper](https://github.com/SaarShai/exceptional-primes-power-sums/blob/main/paper/paper.pdf) or [rerun the checks](https://github.com/SaarShai/exceptional-primes-power-sums/blob/main/verify/audit_verify.py), which use only standard Python.
Submitted to arXiv. Two AI systems reviewed the paper; no human expert has reviewed it yet.

### [Sharp density thresholds for consecutive triples in stable sets](https://github.com/SaarShai/stable-sets-consecutive-triples)

When must a set of integers contain three consecutive numbers n+1, n+2, n+3 for many n?
For stable sets with equal density in every residue class, density above 1/6 is enough, and an explicit example shows 1/6 is sharp. For weakly stable sets the sharp threshold is 1/4.
As an application, for a positive lower proportion of n, each of n+1, n+2, n+3 has a prime factor above its 233/250 power.
[Read the paper](https://github.com/SaarShai/stable-sets-consecutive-triples/blob/main/paper/paperA.pdf) or [inspect the Lean files](https://github.com/SaarShai/stable-sets-consecutive-triples/tree/main/lean).
Preprint. Two AI systems reviewed the paper; no human expert has reviewed it yet.

### [The first four consecutive integers n with 2φ(n) ≤ n](https://github.com/SaarShai/totient-runs/releases/tag/v1.1.1)

For which denominators are at most half the fractions already in lowest terms? Every even denominator qualifies.
Finding four consecutive successes requires two qualifying odd neighbors of the same even integer.
The first run begins at **1,255,062,759,604,928,928,164,664**.
[Read the paper](https://github.com/SaarShai/totient-runs/blob/v1.1.1/paper/first-four.pdf), [inspect the Lean theorems](https://github.com/SaarShai/totient-runs/blob/v1.0.0/proof/Minimality.lean) or [rerun the code](https://github.com/SaarShai/totient-runs/tree/v1.0.0).
The finite computation uses native evaluation.
Submitted to arXiv. Two AI systems reviewed the paper; no human expert has reviewed it yet.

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
