# Exponent Gaps in Subset Products (OEIS A060957)

Quantitative and structural theory of exponent gaps in subset products, extending the study of Ang's subset-product interpolation conjecture (OEIS A060957).

The broader research project investigates three main results:

- A sharp threshold at degree three for the emergence of exponent gaps, with continuity of quadratic slices.
- Quantitative realizations of finite exponent-set structures under explicit resource constraints.
- Near-linear asymptotic lower bounds for the maximum exponent gap for every fixed prime, yielding an asymptotic growth exponent of one.

## Published research — v1.0.0

Released November 28, 2026: [Near-Linear Growth of Exponent Gaps in Subset Products](https://github.com/5mhffbt5nx-lab/A060957-Exponent-Gaps/releases/tag/v1.0.0).

- [Expanded 53-page manuscript (PDF)](https://github.com/5mhffbt5nx-lab/A060957-Exponent-Gaps/releases/download/v1.0.0/Near-Linear_Growth_of_Exponent_Gaps_Expanded.pdf)
- [Complete research and Lean 4 formalization package (ZIP)](https://github.com/5mhffbt5nx-lab/A060957-Exponent-Gaps/releases/download/v1.0.0/A060957_Paper1_GitHub_v1.0.zip)

According to the release documentation, the package includes LaTeX sources, the Lean 4.36.0 development, pinned dependencies, verification records, theorem mappings and reproduction instructions. The recorded verification covers 124 compiled modules and 722 completed axiom audits, with no nonstandard axiom dependencies reported. The remaining semantic correspondence qualification concerning the degree-17 construction is documented in the release materials.

The older counterexample certificates described below are separate from this general formalization.

This is AI-assisted mathematical research, not yet peer reviewed. The original conjecture was previously disproved; this project does not claim priority for that disproof or global minimality of its counterexamples.

## Explicit counterexamples

| n | p | Verification |
|---:|---:|---|
| 69819 | 59 | Exact Python certificate |
| 72335 | 43 | Exact Python certificate |
| 130203 | 53 | Exact Python certificate and archived Lean R02 proof |
| 954316 | 101 | Exact Python certificate and archived Lean R02 proof |

For each case, there is a positive integer m with m and p²m in the set of subset products of {1,...,n}, but pm absent.

## Read and reproduce

- [Research directory and instructions](A060957/README.md)
- [Original research note](A060957/paper.md)
- [Supplement: smaller counterexamples](A060957/recent.md)
- [Complete Lean 4 proof project](A060957/lean/)
- [Archived Lean audit logs](A060957/lean/logs/)
- [Python verifier](A060957/verify.py) and [new examples](A060957/verify_recent.py)

Run the Python programs from the A060957 directory without Python -O. To reproduce the Lean proofs, see the formalization instructions below.

The Lean archive is a byte-for-byte copy of the supplied R02 source and logs. It does not certify the two newer examples or general asymptotic claims. Compilation logs record the earlier run; the compiler was not rerun during this upload. The exact Python verifiers were independently rerun during packaging.

## Prior work

[OEIS A060957](https://oeis.org/A060957); [Wentao Li's disproof](https://github.com/VictorLiwentao/lean-oeis-proofs/blob/3be119e75ba5b31f034dc0c0b249975d17def711/proofs/new-proofs/A060957/PROOF.md); [Sungsoo Na, Ang's conjecture on products of distinct integers fails for large primes](https://doi.org/10.5281/zenodo.23599288). The existing LaTeX demo file main.tex is retained as legacy material, not a research manuscript.
