# Kahane’s Skew-Shape Block Conjecture, Exponential Transfers, and Diagonal Bounds for Order Polynomials

**Adam Tilèpe**

Lean 4 formalization accompanying the mathematical manuscript of the same title.

## Overview

This work proves Kahane’s block conjecture for every finite skew Young diagram, including disconnected diagrams. It develops a canonical block decomposition, two independent proof routes for the block identity, refinements by root values and ranks, a radial transfer identity, and geometric estimates for the coefficients of translated order polynomials. It also gives exact local and joint root probabilities through diagonal threshold walks and reversible signed constructions for symmetric transfers.

The repository contains the complete single-file Lean development of Sections 2–12 and Appendices A–B of the manuscript. Appendix C of the manuscript documents the verification, reproducibility, and correspondence between mathematical statements and Lean declarations.

## 1. Canonical blocks

Let $D=\lambda/\mu$ be a finite skew Young diagram, with rows increasing downwards and columns increasing to the right. Equip its cells with the coordinatewise partial order, and write $P_D$ for the resulting poset and $n=|D|$.

For an edge-connected skew subdiagram $C$, let $L(C)$ be its row-leftmost cells and $M(C)$ its column-bottommost cells. Their intersection consists of a unique southwest root $r(C)$. For distinct real cell labels $x(c)$, a block partition is valid when:

- Every block is a nonempty connected skew subdiagram.
- The labels on $L(C)\setminus\{r(C)\}$ are strictly smaller than the root label, and those on $M(C)\setminus\{r(C)\}$ are strictly larger.
- If $c\le d$ belong to distinct blocks, the root label of the block of $c$ is strictly greater than that of the block of $d$.

The root is excluded from both strict boundary inequalities. The canonical partition exists and is unique (Lemma 3.4). It is constructed by scanning from the bottom row upwards, and from left to right within each row. If $\alpha$ and $\beta$ are the assigned root values of the lower and left neighbours, using $-\infty$ and $+\infty$ when absent, the new value is

$$\rho(c)=\max\{\alpha,\min\{x(c),\beta\}\}.$$

A new root occurs precisely when $\alpha<x(c)<\beta$. The scan is antitone; its fibres are connected skew subdiagrams satisfying the validity conditions. Conversely, validity forces the scan. Restriction and gluing across ideals allow the canonical decomposition to be used in both proof routes.

## 2. Theorem A — Kahane’s conjecture

Let $\Omega(P_D;t)$ be the order polynomial, characterized at positive integers $m$ by counting weakly order-preserving maps $P_D\to[m]$. For a bijective labeling $\sigma:D\to[n]$, let $\widetilde{\mathrm{bl}}_D(\sigma)$ be its canonical block count. Then

$$n!\,\Omega(P_D;t)=\sum_{\sigma:D\overset{\sim}{\longrightarrow}[n]}t^{\widetilde{\mathrm{bl}}_D(\sigma)}.$$

This is an identity of polynomials, with the empty shape included. It resolves Conjecture 4.7 of Kahane’s preprint [arXiv:2607.11225](https://arxiv.org/abs/2607.11225), in the root-exclusion convention explained in Section 3 of the manuscript.

### First proof — continuous exponential transfer (Sections 4–5)

The proof works with matrices on the lattice of lower ideals of $P_D$. The zeta matrix $Z$ is supported on comparable pairs. Its powers count weak chains of ideals and recover the order polynomial. Strictly upper-triangular incidence matrices are nilpotent, so formal logarithms and exponentials are finite.

For an ideal difference $S=J\setminus I$, the connected-block generator has entry $A_z[I,J]=z^{h(S)-1}(1-z)^{\mathrm{col}(S)-1}$ when $S$ is nonempty and connected, and zero otherwise. Here $h(S)$ and $\mathrm{col}(S)$ count occupied rows and columns. This density comes directly from the independent uniform labels and the two boundary inequalities. The interval transfer identities imply that the generators $A_z$ commute pairwise.

For bounded measurable $f:[0,1]\to\mathbb R$, let $F_f[I,J]$ be the expected product of $f$ over the canonical root labels of $J\setminus I$ (zero off comparable pairs). The ordered-root expansion, uniqueness of the canonical partition, and restriction/gluing give an integral over decreasing root values. Commutation permits symmetrization over the cube, whose permutation chambers cover it up to a null set. Fubini gives the factorial factors and hence the root-weight transfer identity

$$F_f=\exp\left(\int_0^1 f(z)A_z\,dz\right).$$

Normalization gives $F_1=Z$. Taking the constant weight $f=t$ yields $F_t=Z^t$; the relative ranks of independent continuous labels are uniformly distributed among the $n!$ bijective labelings. Extracting the full-diagram entry proves Theorem A. Lean uses Mathlib’s Lebesgue measure and Bochner integral on finite products of real intervals.

### Second proof — finite weighted colors (Section 7)

The independent finite proof uses weighted color transfers, their homogeneous factorization, and squarefree coefficient extraction. Squarefree monomials select distinct labels, giving rank-refined enumeration. Specializing the weights and comparing the resulting polynomial with the ideal-chain order polynomial proves the same block identity without the continuous exponential transfer, ordered-root integrals, or simplex symmetrization. The manuscript also proves agreement with the continuous rank formula.

Both routes share the canonical partition and geometric foundations; their independence concerns the subsequent arguments.

## 3. Root-value and rank refinements (Section 6)

The transfer identities give the distribution of extreme roots, joint generating polynomials for the numbers of roots in several intervals, and a Bernstein recovery formula for the full rank-refined polynomial. Thus the results retain more information than the total number of blocks.

## 4. Corollary B — radial transfer and bipolar extraction (Section 8)

Set $Y_z=(A_z+A_{1-z})/2$ and $r(u)=|2u-1|$. For bounded measurable $g:[0,1]\to\mathbb R$, the expected product of $g$ over the root radii, written as the ideal-lattice matrix $G_g^{\mathrm{rad}}$, satisfies

$$G_g^{\mathrm{rad}}=\exp\left(\int_0^1g(r)Y_{(1+r)/2}\,dr\right).$$

This follows by substitution in the root-weight transfer identity and also has a direct combinatorial proof. Proposition 8.1 establishes unique bipolar extraction under the stated distinctness conditions: remove the remaining block of greatest root radius, as a lower ideal if its root is above $1/2$ and as an upper ideal otherwise. The underlying partition is the canonical one. Summing over the two ends of the interval of ideals and symmetrizing the commuting generators gives the radial identity directly.

This does not assert a new intrinsically different symmetric partition on fixed unsigned labels.

## 5. Translated order polynomials and Theorem C (Sections 9–10)

Write $E_D(t)=\Omega(P_D;1+t)$ and $e_k(D)=[t^k]E_D(t)$. For independent uniform cell labels let $N_D$ be the number of canonical roots. Theorem A gives

$$E_D(t)=\mathbb E[(1+t)^{N_D}],\qquad e_k(D)=\mathbb E\binom{N_D}{k}.$$

In particular $e_1(D)=\sum_{c\in D}p(c)$, where $p(c)$ is the probability that $c$ is a root. For a nonempty connected diagram, let $D_d$ be the southwest-to-northeast diagonals, $w_d=|D_d|$, and $m=h(D)+\mathrm{col}(D)-1$.

A clipped one-threshold walk gives the exact root probabilities. If $C_d(i,k)$ counts binary words of length $d$ with $k$ ones producing state $i$ just before diagonal $d$, then for $c=(i,j)\in D_d$,

$$p(c)=\frac1{d+1}\sum_{k=0}^d\frac{C_d(i,k)}{\binom dk}.$$

The beta integral converts word counts into probabilities. The resulting dynamic program computes the linear coefficient in $O(nm)$ arithmetic operations for a connected shape (not a bit-complexity bound).

**Theorem C** establishes the local harmonic bound $p(c)\ge 1/(d+1)$ and the two-sided geometric estimate

$$\sum_{d=0}^{m-1}\frac{w_d}{d+1}\le e_1(D)\le m-\sum_{d=1}^{m-1}\frac{1+w_{d-1}-w_d}{d+1}.$$

The proof couples the one-threshold walks using common uniforms. Integer clipping is monotone and 1-Lipschitz, so each state is visited for at least one uniform spacing, whose expected length is $1/(d+1)$. The coupling is auxiliary; it is not claimed to be the joint threshold process of one cell labeling. The lower bound is an equality precisely for rectangles; for disconnected shapes the bounds add over components, with equality when every nonempty component is rectangular.

## 6. Theorem D — coefficientwise bounds (Sections 11–12)

For polynomials $P,Q$, write $P\preceq Q$ when $Q-P$ has nonnegative coefficients. For a nonempty connected diagram,

$$E_D(t)\preceq\prod_{d=0}^{m-1}\left(1+\frac{t}{w_d}\right)^{w_d}.$$

Consequently $0\le e_k(D)\le m^k/k!$. Multiply the corresponding upper bounds for disconnected diagrams.

Conditional on earlier diagonals, root indicators on the current diagonal are independent; their conditional probabilities sum to at most one. Maclaurin’s inequality bounds the elementary symmetric functions, and conditional expectation propagates the coefficientwise bound across diagonals. Independent boundary-record indicators also yield product lower bounds. If $a(c)$ counts row cells at or to the left of $c$ and $b(c)$ counts column cells at or below it, then

$$\prod_{c\in M(D)}(1+t/a(c))\preceq E_D(t),\qquad\prod_{c\in L(D)}(1+t/b(c))\preceq E_D(t).$$

The manuscript includes rectangular equality cases, universal extremes, examples, variance identities and Chernoff bounds.

## 7. Signed realizations and constructive block switching (Appendix A)

The signed construction attaches fair signs to independent uniform oriented labels. Effective root values are obtained by reflection about $1/2$ when the sign is negative. The appendix establishes the signed interval law, a rank-only obstruction in the unsigned setting, labeled transfers with graded cancellation, and reversible switches between neighboring blocks. Sorting the signed root labels by their effective values transports labels and produces locally valid blocks on an ideal chain. The normalized output law is a sum of restricted product measures over strict ideal chains, rather than conditioning on a placement admitting a cut. Its root-weight enumerator is the symmetric exponential transfer.

No braid coherence or new unique unsigned partition is asserted; the signs and label transport are essential to the stated reversible construction.

## 8. Coupled thresholds and exact joint probabilities (Appendix B)

Use $k$ ordered thresholds $0<z_1<\cdots<z_k<1$, with gaps $g_0=z_1$, $g_j=z_{j+1}-z_j$ for $1\le j<k$, and $g_k=1-z_k$. Walkers active at the same cell use one common fresh label. Ordinary transitions record its gap; marked transitions fix the label at an unmarked active threshold. The dynamic program tracks walker positions, the set of marked thresholds, and gap exponents $\mathbf a$.

Let $C_D^{(k)}(\mathbf a)$ count accepted marked trajectories with exponent vector $\mathbf a$ and put $Q_D^{(k)}(\mathbf g)=\sum_{\mathbf a}C_D^{(k)}(\mathbf a)\mathbf g^{\mathbf a}$. For a connected diagram and $1\le k\le n$, writing $\Delta_k$ for the ordered simplex defined above, Fubini and the Dirichlet integral give

```math
e_k(D)=\int_{\Delta_k}Q_D^{(k)}(\mathbf{g})\,d\mathbf{z}=\sum_{\mathbf{a}}C_D^{(k)}(\mathbf{a})\frac{a_0!\cdots a_k!}{(k+a_0+\cdots+a_k)!}.
```

For fixed $k$, the number of arithmetic operations is polynomial in $n$. The transfer computes joint root probabilities at specified cells by restricting marked transitions; disconnected components factor independently. The horizontal domino gives $E_D(t)=1+\frac32t+\frac12t^2$.

## 9. Lean formalization

The mathematical development is in [`Kahane_Formalisation.lean`](Kahane_Formalisation.lean). The file is organized by dependency, with headings and documentation identifying manuscript results. The table gives representative declaration names (without namespace prefixes), as documented in Appendix C.

| Manuscript | Representative Lean declarations |
| --- | --- |
| §2 — ideals and weak chains | `relativelyOrderConvex_eq_intervalCells`, `idealZeta_pow_eq_omega_interval` |
| §3 — canonical partition | `connected_skew_unique_southwest_root`, `canonical_median_scan_antitonicity`, `canonical_partition_exists_unique`, `canonical_blocks_restriction_gluing` |
| §4 — interval transfers | `tableau_transfer_matrices_commute`, `probabilityKernel_eq_intervalKernel`, `infinitesimal_kernel_real_identity`, `inverseTransfer_two_sided` |
| §5 — continuous proof | `ordered_root_integral_expansion`, `integral_cube_eq_factorial_simplex`, `exponential_root_weight_transfer`, `kahane_block_polynomial_identity` |
| §6 — root refinements | `extreme_root_rank_count_boundary_formula`, `joint_root_count_generating_polynomial`, `markedLift_eq_bernstein` |
| §7 — finite proof | `finite_color_transfer_factorization`, `squarefree_rank_enumeration`, `finite_color_block_identity`, `agreement_with_finite` |
| §8 — radial identity | `bipolar_extraction_exists_unique`, `radial_via_substitution`, `radial_transfer_bipolar_direct` |
| §9 — moments | `probabilistic_block_identity`, `translated_moments`, `skew_translated_order_poly_eq_kreweras` |
| §10 — Theorem C | `clipped_walk_law`, `clipped_walk_root_probability`, `arithmeticWalkLinearCoefficient_correct_and_bound`, `harmonic_geometric_bounds_components` |
| §11 — Theorem D and sharpness | `diagonal_coefficient_bound_components`, `boundary_record_bounds`, `rectangle_sharpness_connected`, `harmonic_equality_components` |
| §12 — examples | `variance_identity`, `chernoff_bound`, `example12_table1_coefficients` |
| Intrinsic identity and checks | `validPartition_blockCount_eq`, `kahane_identity_validPartitions`, `rootWeightExpectation_one`, `square22_block_histogram_direct` |
| Appendix A | `gradedCancellationBySize`, `blockSwitch_ordered_twoBlockSwitch_natural`, `rootOrder_global_equiv_natural`, `signedRealization_normalized_global_complete_law`, `signedRealization_signed_full_shape_exponential` |
| Appendix B | `markedTransfer_DP_eq_trajectory_histogram`, `markedTransfer_simplex_integral_via_fubini`, `markedTransfer_prescribed_roots_joint_probability`, `arithmeticPrescribedMarkedMoment_correct_and_bound`, `disconnectedArithmeticPrescribedMoment_correct` |

## 10. Verification and reproducibility

The following results are reported in Appendix C of the manuscript for the supplied Lean file:

| Check | Result |
| --- | ---: |
| Source lines | 104,633 |
| Local declarations audited with `Lean.collectAxioms` | 10,394 |
| Theorems (including auxiliary theorems) | 8,217 |
| Local dependency graph edges | 80,056 |
| Compilation errors / warnings | 0 / 0 |
| Local axioms or dependencies on `sorryAx` | None |
| Kernel replay with `leanchecker` | Successful |

Every audited declaration depends on at most the standard axioms `propext`, `Classical.choice`, and `Quot.sound`. Counts refer to Lean declarations rather than the numbered results of the paper. The dependency audit confirms that the finite proof does not depend on the continuous block identity, ordered-root expansion, exponential root-weight transfer or factorial simplex identity. The direct radial proof does not depend on the substitution proof or the continuous exponential transfer. The two-by-two square is also independently enumerated, with block-count histogram $(4,10,8,2)$.

Kernel replay rechecks the compiled module using Lean’s kernel; it is not an independent kernel implementation. Formal verification establishes the precise Lean statements, whose correspondence with the manuscript is documented in Appendix C. The mathematical proofs in the paper remain self-contained.

### Requirements

- Lean toolchain: `leanprover/lean4:v4.35.0-rc4` (Lean commit `c29b6dda4f7c20e3eeaa717c4e565663c5cfa364`).
- Mathlib commit: `1f414401f69059aa7eead47b53ee40bd38455eeb`.
- The checked-in `lake-manifest.json` locks the dependency revisions.
- Git and [Elan](https://github.com/leanprover/elan) (Lean toolchain manager), with `lake` available in the shell.

### Build and kernel replay

Clone this repository and run the following from its root:

```bash
lake exe cache get
lake build +Kahane_Formalisation
lake env leanchecker Kahane_Formalisation
```

The Mathlib cache avoids rebuilding all of Mathlib from source. The toolchain and dependency revisions are pinned; do not run `lake update` unless you intend to change the dependency environment. On the documented Apple Silicon clean-project run with the Mathlib cache, the build took about 267 seconds, elaboration and the exhaustive audit about 426 seconds, and kernel replay about 75 seconds. Actual times depend on the machine.

Check the exact source file against its SHA-256 digest:

```bash
# macOS
shasum -a 256 -c SHA256SUMS
# Linux
sha256sum -c SHA256SUMS
```

The verification statistics above document the manuscript's exhaustive audit. The build and replay commands reproduce the compilation and kernel replay; they do not themselves regenerate the full declaration and dependency audit reports.

## 11. Citation

Adam Tilèpe. *Kahane’s Skew-Shape Block Conjecture, Exponential Transfers, and Diagonal Bounds for Order Polynomials*. December 6, 2026.

The original conjecture and the mathematical background are cited in the manuscript’s bibliography.
