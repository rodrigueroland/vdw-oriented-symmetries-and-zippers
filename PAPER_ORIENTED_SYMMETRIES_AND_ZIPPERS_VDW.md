# Oriented Point Symmetries, Block-Permutation Zippers, and the Reflection-Symmetry Gap in Van der Waerden Numbers $W(r, 3)$

**Author:** Rodrigue ROLAND — ORCID: [0009-0007-1319-7083](https://orcid.org/0009-0007-1319-7083)

## Abstract

Let $W(r, 3)$ denote the least positive integer $N$ such that every $r$-coloring of $\{1, \dots, N\}$ contains a monochromatic 3-term arithmetic progression (3-AP). While $W(2, 3) = 9$, $W(3, 3) = 27$, and $W(4, 3) = 76$ are known exactly, the best known lower bounds for $r = 5$ and $r = 6$ remain $W(5, 3) > 170$ (Herwig, Heule, van Lambalgen, and van Maaren, 2007) and $W(6, 3) > 225$. Motivated by symmetry-breaking paradigms in Ramsey theory, we introduce **oriented point-symmetric colorings** satisfying $C(N + 1 - x) = \pi(C(x))$ for all $1 \le x \le \lfloor N / 2 \rfloor$, where $\pi \in S_r$ is an arbitrary color permutation (not necessarily an involution). We prove that central sub-interval inheritance of the same parity holds unconditionally for all $\pi \in S_r$, and we determine the exact odd and even maximal valid lengths $(M_{\text{odd}}(\pi), M_{\text{even}}(\pi))$ across **all 17 conjugacy classes** of $S_2, S_3, S_4$, and $S_5$ (covering all $5! = 120$ permutations of $S_5$).

Our classification uncovers two sharp structural phenomena. First (**The Reflection-Symmetry Gap at $r = 5$**): whereas for $r \in \{2, 3, 4\}$ involutive twisted-palindromic colorings attain the global Van der Waerden maximum $\max_{\pi \in S_r} M(\pi) = W(r, 3) - 1 \in \{8, 26, 75\}$, at $r = 5$ **every** oriented point symmetry $\pi \in S_5$ terminates at $N \le 125$ (with all non-involutive classes terminating at $N \le 95$), creating a gap of at least $45$ integers below $W(5, 3) - 1 \ge 170$. Second (**Universal $S_5$ Block-Permutation Zipper Impossibility at $N = 171$**): generalizing cyclic shift-zippers to arbitrary permutations $\sigma \in S_5$, we prove that for all 7 conjugacy classes of $\sigma \in S_5$ and every block period $1 \le p \le 85 = \lfloor 171 / 2 \rfloor$, no 3-AP-free 5-coloring of $\{1, \dots, 171\}$ of the form $C(x) = \sigma^{\lfloor (x-1)/p \rfloor}(B((x-1) \bmod p))$ exists. Finally, we give a clean mod-3 residue-class palette decomposition explaining $W(6, 3) > 225 = 3(W(4, 3) - 1)$ and its barrier at $N = 226$. Every lower bound is accompanied by an explicit witness string, and every upper bound in the oriented point-symmetry classification (together with representative zipper instances) is certified by a textbook DIMACS `.cnf` encoding and a formal `DRAT` refutation verified by `drat-trim`.

---

## 1. Introduction

By Van der Waerden's theorem (1927), for every pair of positive integers $(r, k)$ there exists a minimal integer $W(r, k)$ such that every $r$-coloring $C : \{1, \dots, N\} \to \{1, \dots, r\}$ with $N \ge W(r, k)$ contains a monochromatic $k$-term arithmetic progression $(a, a + d, \dots, a + (k-1)d)$ ($d \ge 1$). For 3-term progressions ($k = 3$), only three non-trivial values are known exactly:

$$W(2, 3) = 9 \;\text{(Chv\'atal, 1970)}, \qquad W(3, 3) = 27 \;\text{(Brown, 1974)}, \qquad W(4, 3) = 76 \;\text{(Beeler--O'Neil, 1979)}.$$

For $r = 5$, Herwig, Heule, van Lambalgen, and van Maaren (2007) established $W(5, 3) > 170$ via a structured cyclic block-permutation template of block size $p = 17$ driven by a 5-cycle $\sigma \in S_5$. Nearly two decades later, whether $W(5, 3) = 171$ or $W(5, 3) > 171$ remains open. In computational Ramsey theory, nearly all record lower bounds rely on two families of structured ans\"atze:
1. **Reflection / Point Symmetries** (palindromic and twisted-palindromic colorings), and
2. **Translational / Block-Permutation Zippers** $C(x) = \sigma^{\lfloor (x-1)/p \rfloor}(B((x-1) \bmod p))$.

A natural question is whether extending point symmetry or block-permutation zippers from cyclic shifts or involutions to **arbitrary permutations** in the symmetric group $S_5$ can reach $N = 171$. In this paper we resolve both questions in the negative across all $5! = 120$ permutations of $S_5$, while establishing the complete exact threshold table for $r \in \{2, 3, 4, 5\}$.

---

## 2. Oriented Point Symmetries and Central Sub-Interval Inheritance

### Definition 2.1 (Oriented Point Symmetry)
Let $r \ge 2$, $N \ge 1$, and $\pi \in S_r$. An $r$-coloring $C : \{1, \dots, N\} \to \{1, \dots, r\}$ is **$\pi$-oriented point-symmetric** if

$$C(N + 1 - x) = \pi(C(x)) \qquad \text{for all } 1 \le x \le \lfloor N / 2 \rfloor.$$

Notice that this definition maps the strict left half $\{1, \dots, \lfloor N/2 \rfloor\}$ onto the strict right half $\{\lceil (N+2)/2 \rceil, \dots, N\}$ without requiring $\pi^2 = \text{id}$. When $N = 2R + 1$ is odd, the midpoint $x_{\text{mid}} = R + 1$ satisfies $1 \le x_{\text{mid}} \le \lfloor N/2 \rfloor$ falsely (`R + 1 > R`), so $C(R + 1) \in \{1, \dots, r\}$ is unconstrained by the symmetry equation itself (unlike unoriented reflection $C(N+1-x)=\pi(C(x))$ for all $x$, which would restrict $C(R+1)$ to fixed points of $\pi$). Thus $\lceil N / 2 \rceil$ independent color choices completely specify $C$.

### Lemma 2.2 (Conjugacy Invariance)
*If $\pi' = \tau \pi \tau^{-1}$ for some $\tau \in S_r$, then $C$ is a 3-AP-free $\pi$-oriented point-symmetric coloring of $\{1, \dots, N\}$ if and only if $C' = \tau \circ C$ is a 3-AP-free $\pi'$-oriented point-symmetric coloring of $\{1, \dots, N\}$.*

*Proof.* Since $\tau$ is a bijection on colors, $C'$ is 3-AP-free iff $C$ is 3-AP-free. For every $1 \le x \le \lfloor N/2 \rfloor$,
$C'(N + 1 - x) = \tau(C(N + 1 - x)) = \tau(\pi(C(x))) = (\tau \pi \tau^{-1})(\tau(C(x))) = \pi'(C'(x))$. $\square$

Consequently, the existence of a 3-AP-free $\pi$-oriented point-symmetric coloring of length $N$ depends only on the **conjugacy class** (cycle partition) of $\pi$ in $S_r$.

### Lemma 2.3 (Central Sub-Interval Inheritance for Arbitrary $\pi \in S_r$)
*Let $\pi \in S_r$ be ANY permutation (involutive or non-involutive), and suppose $C : \{1, \dots, N\} \to \{1, \dots, r\}$ is a 3-AP-free $\pi$-oriented point-symmetric coloring. For every positive integer $M \le N$ with $M \equiv N \pmod 2$, the central sub-interval coloring $I : \{1, \dots, M\} \to \{1, \dots, r\}$ defined by $I(j) = C\bigl(\frac{N - M}{2} + j\bigr)$ is also 3-AP-free and $\pi$-oriented point-symmetric.*

*Proof.* Write $s = (N - M)/2 \ge 0$. Since $I$ is a contiguous translation of $C$, $I$ is 3-AP-free. Now let $1 \le j \le \lfloor M / 2 \rfloor$. Then $x = s + j$ satisfies

$$1 \le x = \frac{N - M}{2} + j \le \frac{N - M}{2} + \Bigl\lfloor \frac{M}{2} \Bigr\rfloor = \Bigl\lfloor \frac{N}{2} \Bigr\rfloor$$

(because $N - M = 2s$ is even!). Hence $x$ lies **strictly inside the left half** $\{1, \dots, \lfloor N/2 \rfloor\}$ of $C$, while $s + (M + 1 - j) = N + 1 - (s + j) = N + 1 - x$. Therefore,

$$I(M + 1 - j) = C(N + 1 - x) = \pi(C(x)) = \pi(I(j))$$

for all $1 \le j \le \lfloor M / 2 \rfloor$, without ever needing $\pi^2 = \text{id}$! $\square$

By Lemma 2.3, for every $\pi \in S_r$, satisfiability on odd lengths (resp. even lengths) is **monotone decreasing**: if length $M_0$ is unsatisfiable, then **every** $N \ge M_0$ of the same parity is unsatisfiable! Thus each conjugacy class $[\pi] \subset S_r$ is completely characterized by two exact integers:
- $M_{\text{odd}}(\pi) = \max\{N \text{ odd} : \exists\text{ 3-AP-free } \pi\text{-oriented coloring of } \{1,\dots,N\}\}$ (with all odd $N \ge M_{\text{odd}}(\pi) + 2$ unsatisfiable),
- $M_{\text{even}}(\pi) = \max\{N \text{ even} : \exists\text{ 3-AP-free } \pi\text{-oriented coloring of } \{1,\dots,N\}\}$ (with all even $N \ge M_{\text{even}}(\pi) + 2$ unsatisfiable),
and overall maximum valid length $M(\pi) = \max(M_{\text{odd}}(\pi), M_{\text{even}}(\pi))$.

---

## 3. Complete Classification for $S_2, S_3, S_4, S_5$ and the $r = 5$ Reflection-Symmetry Gap

### Table 1 — Exact Oriented Point-Symmetry Thresholds Across All Conjugacy Classes of $S_2, S_3, S_4$

| Colors $r$ | $W(r,3)-1$ | Partition | Representative $\pi$ | Order | Centralizer $C_{S_r}(\pi)$ | $M_{\text{odd}}(\pi)$ (UNSAT $\ge$) | $M_{\text{even}}(\pi)$ (UNSAT $\ge$) | $M(\pi) = \max$ | Gap to $W(r,3)-1$ |
| :---: | :---: | :---: | :--- | :---: | :--- | :---: | :---: | :---: | :---: |
| 2 | 8 | `[1,1]` | `$id = (1)(2)$` | 1 | S_2 (order 2) | **5** (7) | **8** (10) | **8** | 0 |
| 2 | 8 | `[2]` | `$(1 2)$` | 2 | Z_2 (order 2) | **7** (9) | **8** (10) | **8** | 0 |
| 3 | 26 | `[1,1,1]` | `$id = (1)(2)(3)$` | 1 | S_3 (order 6) | **11** (13) | **26** (28) | **26** | 0 |
| 3 | 26 | `[2,1]` | `$(1 2)(3)$` | 2 | Z_2 (order 2) | **23** (25) | **24** (26) | **24** | 2 |
| 3 | 26 | `[3]` | `$(1 2 3)$` | 3 | Z_3 (order 3) | **17** (19) | **16** (18) | **17** | 9 |
| 4 | 75 | `[1,1,1,1]` | `$id = (1)(2)(3)(4)$` | 1 | S_4 (order 24) | **39** (41) | **62** (64) | **62** | 13 |
| 4 | 75 | `[2,1,1]` | `$(1 2)(3)(4)$` | 2 | Z_2 x S_2 (order 4) | **65** (67) | **62** (64) | **65** | 10 |
| 4 | 75 | `[2,2]` | `$(1 2)(3 4)$` | 2 | D_4 (order 8) | **75** (77) | **74** (76) | **75** | 0 |
| 4 | 75 | `[3,1]` | `$(1 2 3)(4)$` | 3 | Z_3 (order 3) | **47** (49) | **46** (48) | **47** | 28 |
| 4 | 75 | `[4]` | `$(1 2 3 4)$` | 4 | Z_4 (order 4) | **41** (43) | **38** (40) | **41** | 34 |

### Table 2 — Exact Oriented Point-Symmetry Thresholds Across All 7 Conjugacy Classes of $S_5$ ($120/120$ Permutations)

| Class | Partition | Representative $\pi \in S_5$ | Order | Involutive? | Centralizer $C_{S_5}(\pi)$ | $M_{\text{odd}}(\pi)$ (UNSAT $\ge$) | $M_{\text{even}}(\pi)$ (UNSAT $\ge$) | $M(\pi) = \max$ | Gap to $170$ |
| :---: | :---: | :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: |
| `pi0` | `[1,1,1,1,1]` | `$id = (1)(2)(3)(4)(5)$` | 1 | Yes | S_5 (order 120) | **65** (67) | **118** (120) | **118** | **+52** |
| `pi2` | `[2,1,1,1]` | `$(1 2)(3)(4)(5)$` | 2 | Yes | Z_2 x S_3 (order 12) | **125** (127) | **120** (122) | **125** | **+45** |
| `pi1` | `[2,2,1]` | `$(1 2)(3 4)(5)$` | 2 | Yes | D_4 (order 8) | **123** (125) | **122** (124) | **123** | **+47** |
| `pi3` | `[3,1,1]` | `$(1 2 3)(4)(5)$` | 3 | No | Z_3 x S_2 (order 6) | **95** (97) | **92** (94) | **95** | **+75** |
| `pi6` | `[3,2]` | `$(1 2 3)(4 5)$` | 6 | No | Z_3 x Z_2 (order 6) | **95** (97) | **92** (94) | **95** | **+75** |
| `pi4` | `[4,1]` | `$(1 2 3 4)(5)$` | 4 | No | Z_4 (order 4) | **93** (95) | **92** (94) | **93** | **+77** |
| `pi5` | `[5]` | `$(1 2 3 4 5)$` | 5 | No | Z_5 (order 5) | **81** (83) | **82** (84) | **82** | **+88** |

### Theorem 3.1 (The $r = 5$ Reflection-Symmetry Gap Theorem)
1. *For $r \in \{2, 3, 4\}$, $\max_{\pi \in S_r} M(\pi) = W(r, 3) - 1 \in \{8, 26, 75\}$: in every known exact case, an involutive reflection-symmetric coloring achieves the global Van der Waerden maximum.*
2. *For $r = 5$, across all $5! = 120$ permutations $\pi \in S_5$, the maximum length of a 3-AP-free $\pi$-oriented point-symmetric coloring is*

$$\max_{\pi \in S_5} M(\pi) = 125 \qquad \text{(attained by the single transposition } \pi = (1\,2)(3)(4)(5)\text{)},$$

*whereas all non-involutive permutations ($\pi^2 \ne \text{id}$, orders $3, 4, 5, 6$) satisfy $M(\pi) \le 95$. In particular, no oriented point-symmetric 5-coloring exists for any $N \ge 126$ (including $N = 171$ and $N = 172$), leaving a symmetry gap of at least $170 - 125 = 45$ integers below $W(5, 3) - 1 \ge 170$.*

### Remark 3.2 (Why Non-Involutive Cycles Collapse Strictly Earlier)
Tables 1 and 2 reveal a striking monotonicity: higher-order cycles ($\ell \ge 3$) systematically terminate much earlier than 2-cycle involutions (e.g., at $r = 4$: $M((1\,2)(3\,4)) = 75 > M((1\,2)(3)(4)) = 65 > M((1\,2\,3)(4)) = 47 > M((1\,2\,3\,4)) = 41$). The structural reason lies in **cross-half 3-AP coupling**:
- A left-heavy 3-AP $(x_1, x_2, N + 1 - x_3)$ ($1 \le x_1 < x_2, x_3 \le \lfloor N/2 \rfloor$) of color $c$ forbids $C(x_1) = C(x_2) = c$ simultaneously with $C(x_3) = \pi^{-1}(c)$.
- A right-heavy 3-AP $(x_1, N + 1 - x_2, N + 1 - x_3)$ of color $c$ forbids $C(x_1) = c$ simultaneously with $C(x_2) = C(x_3) = \pi^{-1}(c)$ (equivalently, setting $c' = \pi^{-1}(c)$, forbids $C(x_2) = C(x_3) = c'$ simultaneously with $C(x_1) = \pi(c')$).
When $\pi^2 = \text{id}$ ($\pi = \pi^{-1}$), each 2-cycle $\{c, \pi(c)\}$ forms an isolated 2-color cross-half subsystem. When $\pi$ contains a cycle of length $\ell \ge 3$ ($\pi(c) \ne \pi^{-1}(c)$), left-heavy and right-heavy 3-APs link $c$ simultaneously to both $\pi^{-1}(c)$ and $\pi(c)$, chaining all $\ell$ colors into a rigid directed cycle across the midpoint.

---

## 4. Universal $S_5$ Block-Permutation Zippers ($1 \le p \le 85$ at $N = 171$)

### Definition 4.1 ($S_r$ Block-Permutation Zipper)
Given a block period $p \ge 1$, a permutation $\sigma \in S_r$, and a base block $B : \{0, \dots, p - 1\} \to \{1, \dots, r\}$, the **$(p, \sigma)$-block zipper** of length $N$ is the coloring $C : \{0, \dots, N - 1\} \to \{1, \dots, r\}$ defined by

$$C(x) = \sigma^{\lfloor x / p \rfloor}\bigl(B(x \bmod p)\bigr) \qquad (0 \le x < N).$$

When $\sigma = (1\,2\,3\,4\,5)$ is a 5-cycle and $p = 17$, this template yields all $68$ canonical solutions (fixing $B(0) = 1$) at $N = 170$ establishing $W(5, 3) > 170$ (Herwig et al., 2007); note that since $\sigma^5 = \text{id}$ and $5 \times 17 = 85$, every $p = 17$ solution has exact period $85$ ($C(x + 85) = C(x)$ for $0 \le x < 85$).

### Lemma 4.2 (Trivial Algebraic Barrier and Spatial-Reflection Automorphism)
1. *If $2 \cdot \text{ord}(\sigma) \cdot p \le N - 1$, then $(0,\; \text{ord}(\sigma) p,\; 2\,\text{ord}(\sigma) p)$ lies in $\{0, \dots, N - 1\}$ and satisfies $C(0) = C(\text{ord}(\sigma) p) = C(2\,\text{ord}(\sigma) p) = B(0)$, forcing a monochromatic 3-AP unconditionally.*
2. *Whenever $2p < N \le 3p$ (putting $k = N - 2p \in \{1, \dots, p\}$) and $\rho \in S_r$ is an involution satisfying $\rho \sigma \rho^{-1} = \sigma^{-1}$ (which exists for every $\sigma \in S_r$), spatial reversal $C'(x) = \rho(C(N - 1 - x))$ preserves the $(p, \sigma)$-zipper class via the exact base-block involution:*

$$B'(s) = (\rho \circ \sigma^2)(B(k - 1 - s)) \;\;(0 \le s < k), \qquad B'(s) = (\rho \circ \sigma)(B(p + k - 1 - s)) \;\;(k \le s < p),$$

*generating together with $C_{S_r}(\sigma)$ a symmetry group $G$ of order $2\,|C_{S_r}(\sigma)|$.*

### Theorem 4.3 (Universal $S_5$ Block-Zipper Impossibility at $N = 171$)
*For every permutation $\sigma \in S_5$ (all 7 conjugacy classes, orders $1, 2, 3, 4, 5, 6$) and every block period $1 \le p \le 85 = \lfloor 171 / 2 \rfloor$, there exists NO 3-AP-free 5-coloring of $\{0, \dots, 170\}$ ($N = 171$) of the $(p, \sigma)$-block-zipper form.*

### Table 3 — Exhaustive $S_5$ Block-Zipper Impossibility Summary at $N = 171$ ($1 \le p \le 85$)

| Class | Partition | Representative $\sigma \in S_5$ | $\text{ord}(\sigma)$ | Algebraic Kill $2\,\text{ord}(\sigma)p \le 170$ | Non-Trivial Range | Hardest $p$ | Hardest-$p$ Search Nodes | Verdict ($1 \le p \le 85$) |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `C1_id_11111` | `[1,1,1,1,1]` | `$id = (1)(2)(3)(4)(5)$` | 1 | $1 \le p \le 85$ | None (all trivial) | 0 | `0` | **100% UNSAT** |
| `C2_swap_2111` | `[2,1,1,1]` | `$(1 2)(3)(4)(5)$` | 2 | $1 \le p \le 42$ | $43 \dots 85$ | 85 | `267,795,436,543` | **100% UNSAT** |
| `C3_2swap_221` | `[2,2,1]` | `$(1 2)(3 4)(5)$` | 2 | $1 \le p \le 42$ | $43 \dots 85$ | 85 | `11,874,541,682` | **100% UNSAT** |
| `C4_3cyc_311` | `[3,1,1]` | `$(1 2 3)(4)(5)$` | 3 | $1 \le p \le 28$ | $29 \dots 85$ | 85 | `329,308,513,350` | **100% UNSAT** |
| `C5_4cyc_41` | `[4,1]` | `$(1 2 3 4)(5)$` | 4 | $1 \le p \le 21$ | $22 \dots 85$ | 85 | `144,702,191,847` | **100% UNSAT** |
| `C7_5cyc_5` | `[5]` | `$(1 2 3 4 5)$` | 5 | $1 \le p \le 17$ | $18 \dots 85$ | 85 | `31,695,114,676` | **100% UNSAT** |
| `C6_3x2_ord6` | `[3,2]` | `$(1 2 3)(4 5)$` | 6 | $1 \le p \le 14$ | $15 \dots 85$ | 85 | `9,966,425,518` | **100% UNSAT** |

---

## 5. Mod-3 Residue-Class Palette Resonance in $W(6, 3) > 225$

Inspecting the progression of known lower bounds for $W(r, 3) - 1$ ($r = 2..6$: `8, 26, 75, 170, 225`, cf. OEIS A135415), the ratio $(W(r, 3) - 1)/(W(r-1, 3) - 1)$ drops sharply from $26/8 = 3.25$, $75/26 = 2.88$, and $170/75 = 2.27$ down to $225/170 \approx 1.324$ at $r = 6$. Our verified 6-coloring of $\{1, \dots, 225\}$ (Appendix A.3) makes the algebraic origin of $225$ completely transparent:

### Proposition 5.1 (Mod-3 Residue-Class 4-Color Blow-Up)
*Partition the 6 colors $\{1, 2, 3, 4, 5, 6\}$ into three complementary pairs $P_0 = \{2, 6\}$, $P_1 = \{3, 4\}$, $P_2 = \{1, 5\}$, and assign to each residue class $m \in \{0, 1, 2\} \pmod 3$ the 4-color palette $\mathcal{A}_m = \{1, \dots, 6\} \setminus P_m$:*

$$\mathcal{A}_{1 \bmod 3} = \{1, 3, 4, 5\}, \qquad \mathcal{A}_{2 \bmod 3} = \{1, 2, 5, 6\}, \qquad \mathcal{A}_{0 \bmod 3} = \{2, 3, 4, 6\}.$$

*Then any 3-AP $(a, a + d, a + 2d)$ with $3 \nmid d$ visits all three residue classes $\{0, 1, 2\} \pmod 3$; since $\mathcal{A}_0 \cap \mathcal{A}_1 \cap \mathcal{A}_2 = \varnothing$, NO monochromatic 3-AP with $3 \nmid d$ can ever occur! Meanwhile, any 3-AP with $3 \mid d$ lies entirely inside a single residue class $m \pmod 3$, which is colored by the 4-color palette $\mathcal{A}_m$ ($|\mathcal{A}_m| = 4$). Since each residue class in $\{1, \dots, 225\}$ has size $225 / 3 = 75 = W(4, 3) - 1$, substituting any three valid 3-AP-free 4-colorings of $\{1, \dots, 75\}$ onto $\mathcal{A}_0, \mathcal{A}_1, \mathcal{A}_2$ yields an exact 3-AP-free 6-coloring of length*

$$N = 3\bigl(W(4, 3) - 1\bigr) = 3 \times 75 = 225.$$

*At $N = 226$, the first residue class $1 \bmod 3$ receives its $76$-th element, hitting $W(4, 3) = 76$ and forcing a monochromatic 3-AP inside every such mod-3 4-color palette decomposition.*

---

## 6. Formal `DRAT` Proof Verification & Zero-Trust Replication

To ensure that no theorem in Section 3 relies on unverified solver code, every `UNSAT` threshold $M_{\text{odd}}(\pi) + 2$ and $M_{\text{even}}(\pi) + 2$ across all 17 conjugacy classes of $S_2, S_3, S_4, S_5$ (together with representative zipper instances at $N = 171$) is encoded as a standalone textbook DIMACS `.cnf` formula over Boolean variables $x_{s, c}$ ($0 \le s < \lceil N/2 \rceil$, $1 \le c \le r$):
1. **At-least-one and pairwise at-most-one color clauses** on each independent left-half/midpoint slot $s$;
2. **3-AP exclusion clauses** $(\neg L(a, c) \lor \neg L(a+d, c) \lor \neg L(a+2d, c))$ for all $0 \le a < a + 2d < N$ and $1 \le c \le r$, where $L(y, c) = x_{y, c}$ for $y < \lceil N/2 \rceil$ and $L(y, c) = x_{N-1-y,\, \pi^{-1}(c)}$ for $y \ge \lceil N/2 \rceil$;
3. **Centralizer WLOG clauses** on the innermost slot $s_{\text{anc}} = \lceil N/2 \rceil - 1$ (and $s_{\text{anc}} - 1$) fixing an orbit representative under $C_{S_r}(\pi)$ (moreover, `public_verify_all.py` explicitly checks on every maximal `SAT` certificate that some $\tau \in C_{S_r}(\pi)$ maps the witness into the exact WLOG cone).

Each public `.cnf` is accompanied in `formal_drat_proofs/` by a monolithic `.drat` refutation proof verified (`s VERIFIED`) by Marijn Heule's `drat-trim` checker (37 formally verified `.drat` proofs in total).

---

## Appendix A — Explicit Maximal `SAT` Certificates

### A.1 Complete Table of 34 Maximal Oriented Point-Symmetric Colorings ($S_2, S_3, S_4, S_5$)

- **$r = 2$, `[1,1]`, $\pi = id = (1)(2)$ (order 1):**
  - Odd max $M_{\text{odd}} = 5$: `11211`
  - Even max $M_{\text{even}} = 8$: `12122121`
- **$r = 2$, `[2]`, $\pi = (1 2)$ (order 2):**
  - Odd max $M_{\text{odd}} = 7$: `1121122`
  - Even max $M_{\text{even}} = 8$: `11221122`
- **$r = 3$, `[1,1,1]`, $\pi = id = (1)(2)(3)$ (order 1):**
  - Odd max $M_{\text{odd}} = 11$: `11221312211`
  - Even max $M_{\text{even}} = 26$: `11232113132233223131123211`
- **$r = 3$, `[2,1]`, $\pi = (1 2)(3)$ (order 2):**
  - Odd max $M_{\text{odd}} = 23$: `11212233132113233112122`
  - Even max $M_{\text{even}} = 24$: `212313122323313112323121`
- **$r = 3$, `[3]`, $\pi = (1 2 3)$ (order 3):**
  - Odd max $M_{\text{odd}} = 17$: `11211323313122322`
  - Even max $M_{\text{even}} = 16$: `2112123311323223`
- **$r = 4$, `[1,1,1,1]`, $\pi = id = (1)(2)(3)(4)$ (order 1):**
  - Odd max $M_{\text{odd}} = 39$: `232212133113312122343221213311331212232`
  - Even max $M_{\text{even}} = 62$: `34421443321121132321132442443322334424423112323112112334412443`
- **$r = 4$, `[2,1,1]`, $\pi = (1 2)(3)(4)$ (order 2):**
  - Odd max $M_{\text{odd}} = 65$: `31311344241133224334341143221141124221134224343341133224144322323`
  - Even max $M_{\text{even}} = 62$: `22134341134341221122134342234344343114343211221124343224343211`
- **$r = 4$, `[2,2]`, $\pi = (1 2)(3 4)$ (order 2):**
  - Odd max $M_{\text{odd}} = 75$: `432441131334312231212411243442422331433244113133431223121241124344242233143`
  - Even max $M_{\text{even}} = 74$: `12311234332322441344233114144341224121231123433232244133423311414434122412`
- **$r = 4$, `[3,1]`, $\pi = (1 2 3)(4)$ (order 3):**
  - Odd max $M_{\text{odd}} = 47$: `44221244122321131344334241144121223133244323344`
  - Even max $M_{\text{even}} = 46$: `4232332341432141221413441242332423142413113134`
- **$r = 4$, `[4]`, $\pi = (1 2 3 4)$ (order 4):**
  - Odd max $M_{\text{odd}} = 41$: `13311332211242442234414331131322334422442`
  - Even max $M_{\text{even}} = 38$: `33113234231424224241313313124314342244`
- **$r = 5$, `[1,1,1,1,1]`, $\pi = id = (1)(2)(3)(4)(5)$ (order 1):**
  - Odd max $M_{\text{odd}} = 65$: `13112124432322334432324331121144544112113342323443322323442121131`
  - Even max $M_{\text{even}} = 118$: `3452424135335523415123414332124513153552521314425345443122112213445435244131252553513154212334143215143255335314242543`
- **$r = 5$, `[2,1,1,1]`, $\pi = (1 2)(3)(4)(5)$ (order 2):**
  - Odd max $M_{\text{odd}} = 125$: `12134543531213324435345432551512424424515511454353413321313521121532321332435345422552541441412525513454353441332123534543212`
  - Even max $M_{\text{even}} = 120$: `523452123122452114312325534344525443435513113422151142312553355123142252114322325534344515443435513123422154112312154315`
- **$r = 5$, `[2,2,1]`, $\pi = (1 2)(3 4)(5)$ (order 2):**
  - Odd max $M_{\text{odd}} = 123$: `435131143553412241142435215343225443433514343515521121245225314511531212215525434325443433511434521543132231123455432242543`
  - Even max $M_{\text{even}} = 122$: `55151121342235424253355131454414113225125233223125441335252343415154423351241144151251142232335324255445131354113421225255`
- **$r = 5$, `[3,1,1]`, $\pi = (1 2 3)(4)(5)$ (order 3):**
  - Odd max $M_{\text{odd}} = 95$: `43145451355221353312443421154344223253125255441124455353215313344145223414432115123355125454214`
  - Even max $M_{\text{even}} = 92$: `24554142235221535324224241124343341155331135544551221155224114143224343343151523351334245543`
- **$r = 5$, `[3,2]`, $\pi = (1 2 3)(4 5)$ (order 6):**
  - Odd max $M_{\text{odd}} = 95$: `41544154221151155425332212134221352534335345541325445141151434123351232331143544224223354255425`
  - Even max $M_{\text{even}} = 92$: `52125522312534344321424233113311455351411414554452522524144522112211353523155151432133443234`
- **$r = 5$, `[4,1]`, $\pi = (1 2 3 4)(5)$ (order 4):**
  - Odd max $M_{\text{odd}} = 93$: `522552244554423322434422134413113135533113511535225422445542422421142331141334431155113355335`
  - Even max $M_{\text{even}} = 92$: `44552442455225432442343221553131131553531133112244224545524224245523341431134153355131135511`
- **$r = 5$, `[5]`, $\pi = (1 2 3 4 5)$ (order 5):**
  - Odd max $M_{\text{odd}} = 81$: `411434114432425514114355325532322535532122341141334341134114522521135345522545225`
  - Even max $M_{\text{even}} = 82$: `2554554232532554414252431132113433414114125225254454223422453135255113413435115113`

### A.2 Reference Certificate for $W(5, 3) > 170$ ($N = 170$, Block Period $p = 17$, Exact Period $85$)

`11214533133412133223251442445232443343125535513435544542311411245411551534225223515221121453313341213322325144244523244334312553551343554454231141124541155153422522351522`

### A.3 Reference Certificate for $W(6, 3) > 225$ ($N = 225$, Mod-3 Palettes `[[1,3,4,5],[1,2,5,6],[2,3,4,6]]`)

`562114563322322456456114456114114322114456563563114456563456563322456456563322114322322563322563563114114456322413114563322322456456114456114114322114456563563114456563456563322456456563322114322322563322563563114114456322156`
