# Public Replication & Formal Proof Package — Van der Waerden Symmetries $W(r, 3)$

This repository contains the complete, self-contained mathematical replication package (explicit `SAT` coloring certificates, textbook DIMACS `.cnf` generators, and `drat-trim`-verified formal `.drat` UNSAT proofs) accompanying the paper:

> **Oriented Point Symmetries, Block-Permutation Zippers, and the Reflection-Symmetry Gap in Van der Waerden Numbers $W(r, 3)$**
> *Author: Rodrigue ROLAND — ORCID: [0009-0007-1319-7083](https://orcid.org/0009-0007-1319-7083)*

## Contents

- `public_verify_all.py` — **Zero-dependency Python 3 verification suite** (standard library only). Independently checks from first principles:
  1. All 34 maximal `SAT` certificates across every conjugacy class $\pi \in S_r$ ($r \in \{2, 3, 4, 5\}$, both odd and even lengths): exact length, color alphabet $\{1, \dots, r\}$, absence of monochromatic 3-term arithmetic progressions, exact oriented point symmetry $C[N - 1 - x] = \pi(C[x])$ for $0 \le x < \lfloor N / 2 \rfloor$, and centralizer WLOG orbit compatibility.
  2. Reference structural certificates for $W(5, 3) > 170$ and $W(6, 3) > 225$ (including the mod-3 residue-class 4-color palette decomposition).
  3. Clause-for-clause regeneration of every public `.cnf` formula from its 40-line textbook specification, followed by formal proof verification via Marijn Heule's `drat-trim` (`s VERIFIED`).
- `tpdw_complete_table_r2_to_r5.json` — Complete exact odd and even thresholds $(M_{\text{odd}}, M_{\text{even}})$ and maximal `SAT` coloring strings across all conjugacy classes of $S_2, S_3, S_4, S_5$.
- `universal_s5_zipper_p1_to_85_unsat.json` — Exhaustive impossibility summary for all 7 conjugacy classes of $S_5$ block-permutation zippers $C[x] = \sigma^{\lfloor x/p \rfloor}(B[x \bmod p])$ ($1 \le p \le 85$) at $N = 171$.
- `certificates/` — Standalone JSON certificates for $W(5, 3) > 170$ and $W(6, 3) > 225$.
- `formal_drat_proofs/` — Textbook public `.cnf` files and monolithic `.drat` refutation proofs (`formal_drat_manifest.json`).
- `OEIS_SUBMISSIONS.md` — Ready-to-submit OEIS sequence definitions and cross-references (cf. OEIS A135415).
- `PAPER_ORIENTED_SYMMETRIES_AND_ZIPPERS_VDW.md` & `PAPER_ORIENTED_SYMMETRIES_AND_ZIPPERS_VDW.tex` — Full mathematical manuscript (Markdown and LaTeX).

## Quick Verification

1. **Verify all combinatorial `SAT` certificates and WLOG centralizer orbits (instant, `< 1s`):**
   ```bash
   python public_verify_all.py --skip-drat
   ```

2. **Compile official `drat-trim` and verify all formal `UNSAT` `.drat` proofs:**
   ```bash
   curl -sLO https://raw.githubusercontent.com/marijnheule/drat-trim/master/drat-trim.c
   gcc -O3 drat-trim.c -o drat-trim
   python public_verify_all.py --drat-trim ./drat-trim
   ```

> **Note on large DRAT files:** Five multi-hundred-MB non-involutive \ = 5\ \.drat\ proof files (> 100 MB each) are omitted from this GitHub mirror due to GitHub's 100 MB per-file limit; their exact public \.cnf\ formulas are included in \ormal_drat_proofs/\ and all 32 other \.drat\ proofs (< 95 MB) are included directly.

