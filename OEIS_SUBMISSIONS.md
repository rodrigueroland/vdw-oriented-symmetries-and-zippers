# Candidate OEIS Submissions — Oriented Point-Symmetric Van der Waerden Numbers

**Author:** Rodrigue ROLAND — ORCID: [0009-0007-1319-7083](https://orcid.org/0009-0007-1319-7083)

All terms below are backed by explicit `SAT` witness colorings and `drat-trim`-verified `DRAT` refutations
in `formal_drat_proofs/` (cross-referenced with classical $W(r, 3)$ in **OEIS A135415**: `3, 9, 27, 76`).

---

## Proposal 1 — Palindromic Van der Waerden Thresholds $\text{pdw}(r, 3)$ ($\pi = \text{id}$, $r = 1..5$)

- **NAME:** Least positive integer $N$ such that no palindromic $r$-coloring of $\{1, \dots, N\}$ ($C(N+1-x) = C(x)$) avoids monochromatic 3-term arithmetic progressions (Wait-threshold convention matching A135415; maximal valid lengths are $N-1$, supplemented by parity thresholds).
- **NOTE ON PARITY:** Because a central sub-interval of $\{1, \dots, N\}$ preserves palindromic symmetry if and only if $N \equiv M \pmod 2$, $\text{pdw}(r, 3)$ splits naturally into odd and even thresholds $(M_{\text{odd}} + 2, M_{\text{even}} + 2)$; the maximum valid palindromic length is $\max(M_{\text{odd}}, M_{\text{even}})$:
  - **Maximal valid palindromic length ($r = 1..5$):** `2, 8, 26, 62, 118`
  - **Least $N$ such that all lengths $\ge N$ fail ($\max + 1$, $r = 1..5$):** `3, 9, 27, 63, 119`
  - **Maximal valid ODD palindromic length ($r = 1..5$):** `1, 5, 11, 39, 65`
  - **Maximal valid EVEN palindromic length ($r = 1..5$):** `2, 8, 26, 62, 118`
- **COMMENTS:**
  - For $r = 1, 2, 3$, $\max(M_{\text{odd}}, M_{\text{even}}) + 1 = 3, 9, 27$ coincides with $W(r, 3)$ (A135415), whereas already at $r = 4$ strict palindromic symmetry ($\pi = \text{id}$) peaks at $62 < 75 = W(4, 3) - 1$, and at $r = 5$ it peaks at $118 < 170 \le W(5, 3) - 1$.

---

## Proposal 2 — Generalized Oriented Point-Symmetric Van der Waerden Numbers $\max_{\pi \in S_r} \text{opdw}_\pi(r, 3)$ ($r = 1..5$)

- **NAME:** Maximum length $N$ of a 3-AP-free $r$-coloring of $\{1, \dots, N\}$ admitting an oriented point symmetry $C(N + 1 - x) = \pi(C(x))$ ($1 \le x \le \lfloor N/2 \rfloor$) for some permutation $\pi \in S_r$ (and corresponding threshold $+1$).
- **DATA (maximal valid length, $r = 1..5$):** `2, 8, 26, 75, 125`
- **DATA (threshold $+1$, $r = 1..5$):** `3, 9, 27, 76, 126`
- **DATA (restricted to involutions $\pi^2 = \mathrm{id}$, maximal valid length, $r = 1..5$):** `2, 8, 26, 75, 125` (`+1`: `3, 9, 27, 76, 126`)
- **COMMENTS:**
  - For $r = 1, 2, 3, 4$, $\max_{\pi \in S_r} \text{opdw}_\pi(r, 3) + 1 = 3, 9, 27, 76 = W(r, 3)$ (every exact Van der Waerden number $W(r, 3)$ for $r \le 4$ is attained at the boundary $W(r, 3) - 1$ by an involutive twisted-palindromic coloring!).
  - **Reflection-Symmetry Gap at $r = 5$:** At $r = 5$, $\max_{\pi \in S_5} \text{opdw}_\pi(5, 3) = 125$ (attained by the single-transposition involution $\pi = (1\,2)(3)(4)(5)$), strictly below $W(5, 3) - 1 \ge 170$ by at least $45$ integers.

---

## Proposal 3 — Finite Sequence / Triangle of Maximal Lengths Across Conjugacy Classes of $S_r$ ($r = 2..5$)

| $r$ | Partition of $r$ | Representative $\pi$ | Order | $M_{\text{odd}}(\pi)$ | $M_{\text{even}}(\pi)$ | $\max(M_{\text{odd}}, M_{\text{even}})$ |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: |
| 2 | `[1,1]` | `$id = (1)(2)$` | 1 | **5** | **8** | **8** |
| 2 | `[2]` | `$(1 2)$` | 2 | **7** | **8** | **8** |
| 3 | `[1,1,1]` | `$id = (1)(2)(3)$` | 1 | **11** | **26** | **26** |
| 3 | `[2,1]` | `$(1 2)(3)$` | 2 | **23** | **24** | **24** |
| 3 | `[3]` | `$(1 2 3)$` | 3 | **17** | **16** | **17** |
| 4 | `[1,1,1,1]` | `$id = (1)(2)(3)(4)$` | 1 | **39** | **62** | **62** |
| 4 | `[2,1,1]` | `$(1 2)(3)(4)$` | 2 | **65** | **62** | **65** |
| 4 | `[2,2]` | `$(1 2)(3 4)$` | 2 | **75** | **74** | **75** |
| 4 | `[3,1]` | `$(1 2 3)(4)$` | 3 | **47** | **46** | **47** |
| 4 | `[4]` | `$(1 2 3 4)$` | 4 | **41** | **38** | **41** |
| 5 | `[1,1,1,1,1]` | `$id = (1)(2)(3)(4)(5)$` | 1 | **65** | **118** | **118** |
| 5 | `[2,1,1,1]` | `$(1 2)(3)(4)(5)$` | 2 | **125** | **120** | **125** |
| 5 | `[2,2,1]` | `$(1 2)(3 4)(5)$` | 2 | **123** | **122** | **123** |
| 5 | `[3,1,1]` | `$(1 2 3)(4)(5)$` | 3 | **95** | **92** | **95** |
| 5 | `[3,2]` | `$(1 2 3)(4 5)$` | 6 | **95** | **92** | **95** |
| 5 | `[4,1]` | `$(1 2 3 4)(5)$` | 4 | **93** | **92** | **93** |
| 5 | `[5]` | `$(1 2 3 4 5)$` | 5 | **81** | **82** | **82** |

- **CROSSREFS:** Cf. A135415 ($W(r, 3)$), A005346 ($W(2, k)$).
