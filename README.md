# Lorentzian 10j symbols can be negative

**Arhan Canli** (Quantavane). Preprint, version 1.3, 24 December 2026: [`paper/main.pdf`](paper/main.pdf). Not peer reviewed, and not checked by anybody outside the project. The proofs are not formalized in a proof assistant.

The Lorentzian 10j symbol is the vertex amplitude of the Lorentzian Barrett-Crane spin foam model: an integral over hyperbolic space that depends on ten labels p_ij ≥ 0, one for each triangle of a 4-simplex. J. C. Baez and J. D. Christensen ([arXiv:gr-qc/0110044](https://arxiv.org/abs/gr-qc/0110044), 2001) conjectured that these symbols are never negative, for "arbitrary nonnegative real numbers" as labels. J. W. Cherrington and J. D. Christensen ([arXiv:gr-qc/0509080](https://arxiv.org/abs/gr-qc/0509080), 2005) called the sign at fixed labels "still an open question".

## Results
Notation: [p; a; b; c] means p12 = p, p13 = p14 = p15 = a, p23 = p24 = p25 = b, p34 = p35 = p45 = c.

1. **Theorem 1.** The conjecture is false for arbitrary labels: [p; 4; 1; 0] is negative for some p > 0.
2. **Theorem 2.** It is also false where all five tetrahedron inequalities hold strictly: [p; 119/5; 20; 2] is negative for some p between 0 and 60, and [p; b + 24/5; b; 5/2] is negative for some p between 0 and 3b, for every large b.
3. **Theorem 3.** For every finite simplicial 4-complex with at least one 4-simplex, for example a triangulated closed 4-manifold, the Barrett-Crane amplitude at fixed labels takes both signs, each on an open set of labels that satisfy all tetrahedron inequalities strictly. This holds for all positive face and edge amplitudes.

4. **Theorem 4 (new in version 1.1).** Ten explicit labels: for p12 = p23 = p24 = p25 = 1, p14 = p15 = p34 = p35 = 4, p13 = p45 = 7 all five tetrahedron inequalities hold strictly, and -1.9e-9 < T < -5e-10.
5. **Theorem 5 (version 1.1, extended in versions 1.2 and 1.3).** If all ten labels are equal to p, then T > 0 for every real p with 0 ≤ p ≤ 160. (Version 1.1: 0 ≤ p ≤ 5; version 1.2: 0 ≤ p ≤ 100.)
6. **Theorem 6 (new in version 1.2).** If all ten labels are equal to p, then T > 0 for every real p ≥ 10^(10^15). This is a statement of principle: the number is not optimised, it is far beyond any computation, and it has no practical value. A. Sadahiro (hexagon:2612.00603v2) claimed before that T is positive for all sufficiently large, nearly equal labels, without an explicit bound.

For equal labels between 160 and 10^(10^15) nothing is proved.

Theorems 1 and 2 name nine labels and an interval for the tenth. Table 1 of the paper also gives certified enclosures for two positive symbols. Its other values are computed only numerically, for example T = -2.6e-8 for p12 = p23 = p24 = p25 = 1/2, p13 = p45 = 6, p14 = p15 = p34 = p35 = 7/2 (strict).

## The idea
If a symbol were nonnegative for all values of p12, then the average over p12 with the weight p12² would be nonnegative. This average puts the points x1 and x2 together, and what is left is one sum of cubes of one-dimensional integrals. For suitable labels the term l = 1 is negative and dominates. For Theorem 2 two families of labels are large, a = b + δ. Then only values p12 < 3b count in the limit, and there the inequalities hold. Theorem 4 is proved in another way: the symbol is reduced to a sum over 27 values of the distance of x1 and x3, with a bound for every error. For Theorem 5 the same is done at 458 values of p up to 5 and at 985 values between 3.3 and 101.7 and 889 values between 98.2 and 161.8, and the points are joined by a bound of the second derivative (p ≤ 5) or by a sampling formula for functions that are analytic in a strip (p ≥ 5). Theorem 6 is proved by hand (Appendix A of the paper): in coordinates with x1 and x3 as foci the problem separates into one-dimensional equations.

## What it does not say
- The theorem of Cherrington and Christensen, that the amplitude integrated over the labels is nonnegative for closed 4-manifolds, is not affected. Their formulation in dual variables has a nonnegative integrand.
- Statistical methods such as the Metropolis algorithm need nonnegative weights. For the Riemannian Barrett-Crane model nonnegativity is a theorem. For the Lorentzian model, sampling the labels has to keep track of signs. The size of the effect is not measured, and its influence on published computations is unknown to us.
- The Barrett-Crane model is not the model that is favoured today (EPRL-FK). Nothing is claimed about that model, and nothing about gravity follows directly.
- Open: equal labels p between 160 and 10^(10^15), and labels for which the closure equations have a solution in R³. For large equal labels Baez, Christensen and Egan ([arXiv:gr-qc/0208010](https://arxiv.org/abs/gr-qc/0208010)) predict T ~ 0.17 p^-12, which is positive; we have no proof for all p. We found no negative value there, but we tested only a few labels.

## Earlier work
We have not found an earlier negative value. Section 12 of the paper lists the places that were searched and those that were not. The formulas for the smaller symbols are due to J. W. Barrett and L. Crane, convergence to J. C. Baez and J. W. Barrett. A. Sadahiro (hexagon:2612.00603v2) claimed positivity for large, nearly equal labels, with an asymptotic formula and without an explicit bound; the positivity of the leading coefficient by a positive definite regulator is also due to A. Sadahiro. The asymptotics of 10j symbols for large labels was studied by J. C. Baez, J. D. Christensen and G. Egan, by J. W. Barrett and C. M. Steele ([arXiv:gr-qc/0209023](https://arxiv.org/abs/gr-qc/0209023)), and by L. Freidel and D. Louapre ([arXiv:hep-th/0209134](https://arxiv.org/abs/hep-th/0209134)). We found no earlier explicit interval of equal labels with a proof. If you know other earlier work, please open an issue and it will be credited.

## What a reader should check
Lemma 5 (bounds uniform in large labels), step 2 of Section 5 (the limit b → ∞), and the list of error bounds (E1) to (E5) in Section 6 against `certify_window.py`. For Theorems 4 and 5: Steps 4 and 5 of Section 8, the rounding constants in `explicit_symbol.py`, and the bound of the second derivative in Section 9 against `curv` in `equal_labels.py`. For Theorem 5 with p ≥ 5: Section 10, the errors (H1) to (H7) against `equal_large.py` (called E1 to E7 there), and `sampling.py`. For Theorem 6, which uses no program: Lemma 12 (separation and normalisation), the block argument in Lemma 19, Lemma 22 (mass near the resonance), Section A.8 (the terms with the cut), and Lemma 26 (a positive lower bound in flat space). For part (a) of Theorem 2 and for Theorems 4 and 5 there is one rigorous program each and, except for Theorem 5, a comparison in floating point; for Theorem 1 and part (b) of Theorem 2 there are two rigorous programs each.

## Programs
Python 3.12, `pip install python-flint==0.9.0 numpy==2.5.5`. Each program ends with a line that begins with `RESULT` (except `kern.c`, which is a routine of `equal_large.py`, and `points.py`, which only writes lists).

| Program | What it does | Control, must not be certified negative |
|---|---|---|
| `collapse_exact.py` | Theorem 1: sign of the sum U(4,1), by residues; fractions and ball arithmetic | U(3,1), U(5/2,1/2): certified positive |
| `collapse_quadrature.py` | the same sum by the trapezoid rule with a proved error, ball arithmetic | the same |
| `limit_sum_exact.py` | Theorem 2(b): sign of the limit sum (V in the paper, U(c,δ) in the program), by residues | (c,δ) = (2,37/10), (5/2,1): certified positive |
| `limit_sum_quadrature.py` | the same sum by the trapezoid rule, ball arithmetic | the same |
| `certify_window.py 20 19/5 2 34 9/2 40 60` | Theorem 2(a); arguments b, a-b, c, centre and width of the window, cut-offs Λ and L'; about one minute | `certify_window.py 20 2 2 34 9/2 40 60`: average certified positive; `certify_window.py 20 19/5 2 34 9/2 12 14`: cut-offs too small, no certificate |
| `explicit_symbol.py 7 1 4 1 7 5.4 0.8` | Theorem 4: enclosure of one symbol; arguments p13, p12, p14, p24, p45 (the other labels follow), range R of r, tolerance; about one minute | `... 7 1 4 1 7 3 1` (R too small) and `... 7 1 4 1 7 5 1 cut=0.4`: no certificate; `6 1/2 5 1/2 6 5 20` and `2 2 2 2 2 5 200`: certified positive |
| `equal_labels.py 3/10 1 1.6e6 small` | Theorem 5 for 0 ≤ p ≤ 1; the workflow has the eight other intervals up to p = 5; calls `explicit_symbol.py` at every grid point, 458 points in all | none |
| `equal_large.py p ...` (with `kern.c`, needs a C compiler) | Theorem 5 for p ≥ 5: enclosures of g(p) = p^10 (2π²)^4 T(p,...,p) and of g'(p), one line `VALUE p g error g' error` for each label | `20 beta=0.2 alpha=0.1 R1=0.3` (cut-offs too small): not certified; labels 2 and 5 agree with Theorem 5 of version 1.1 (`control.py`) |
| `values_5_100.txt` | the 985 VALUE lines for p = 33/10, 34/10, ..., 1017/10 from a public run | |
| `interval_check.sh values_5_100.txt` | Theorem 5 for 5 ≤ p ≤ 100: from the values to the whole interval; calls `sampling.py`; a few seconds | half of the points, and one value with the wrong sign: both must be refused |
| `values_100_160.txt` | the 889 VALUE lines for p = 1376/14, 1377/14, ..., 2264/14 from two public runs of the same programs (branches [interval-tests-55](https://github.com/arhancanli/quantavane-two-source-de-sitter/tree/interval-tests-55) and [interval-tests-67](https://github.com/arhancanli/quantavane-two-source-de-sitter/tree/interval-tests-67) of another repository) | |
| `interval_check_160.sh values_100_160.txt` | Theorem 5 for 100 ≤ p ≤ 160, in the same way; less than a minute | half of the points, and the value at 130 with the wrong sign: both must be refused |
| `points.py`, `check_points.py` | split the 985 labels into jobs; compare new values with the stored ones | |
| `float_check.py 16` | floating point: single symbols and the averages of `certify_window.py` with other formulas | the average for a = 22, b = 20, c = 2 is positive |
| `symbols.py MODE L` | floating point: single symbols at arbitrary labels, for two centres of expansion; modes `thm1`, `strict` | modes `controls` (published values) and `closed` (positive values) |
| `float_symbols.c`, mode `G 34 1 7 4 4 1 1 1 4 4 7` | floating point: the symbol of Theorem 4 with another centre and another formula for f_l | none |

The comments in `certify_window.py` number the errors in another way than the paper: its E1, E2 are (E1), E3 is (E4), E4 is (E2), E5 is (E3), E6 and E7 are (E5).

**Arithmetic of `explicit_symbol.py`, `equal_labels.py` and `equal_large.py`.** The special functions come from ball arithmetic and are rounded to double precision. The sums are done in double precision with a proved bound for the rounding errors, and the error bounds are upper sums in double precision with a safety factor. The elementary functions of numpy are assumed to be accurate to 1e-12 (for `equal_large.py` see (H7) in Section 10 of the paper). This is not interval arithmetic for the whole computation.

`run_and_check.sh` runs a program and requires the expected RESULT line. The workflow `Checks` runs everything except the long computation, and fails if a certificate fails or a control gives the wrong answer. The workflow `Equal labels from 5 to 100, all values` computes the 985 enclosures again and compares them with the stored file; it takes about two hours. The 889 values between 98.2 and 161.8 are not computed again here, because that takes several hours on 19 machines; one of them (p = 100) is.

## Use of AI
Artificial intelligence was used for assistance: in finding and writing the proofs, in the programs, in the literature search, in the internal checks and in the text. The author takes responsibility for the content.

## Licence
Copyright (c) 2026 Arhan Canli (Quantavane). Text: CC BY 4.0 (`LICENSE`). Programs: MIT (`LICENSE-CODE`).
