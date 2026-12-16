# Disproof of Problem 1.47 (`arXiv:0906.2621`) in Pure Lean 4

[![Verify Lean 4](https://github.com/sntntHb/ordered-groups-problem-1-47-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/ordered-groups-problem-1-47-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25264769.svg)](https://doi.org/10.5281/zenodo.25264769)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234957-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4957)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This directory contains a complete, self-contained disproof and Lean 4 formalization of **Problem 1.47** from:

> V. V. Bludov, A. M. W. Glass, V. M. Kopytov, and N. Ya. Medvedev, *Unsolved Problems in Ordered and Orderable Groups*, [arXiv:0906.2621](https://arxiv.org/abs/0906.2621) (2009), originally posed by V. I. Pshenichnov.

## Problem Statement

> **Problem 1.47.** Let a $t\ell$-group contain two closed normal $t\ell$-subgroups and be $\ell$-isomorphic to their direct sum. Is the group topologically isomorphic to their direct sum?

Here a $t\ell$-group (defined in Problem 1.44 of the same paper) is a lattice-ordered group ($\ell$-group) equipped with a topology making both the group operations and the lattice operations continuous.

## Resolution

**Answer: No.**

Let $F = \bigoplus_{n \in \mathbb{N}} \mathbb{Z}$ be the abelian $\ell$-group of finitely supported integer sequences under pointwise addition and pointwise lattice order, and let $G = F \oplus F$. Equip $G$ with the linear group topology whose neighborhood basis at $(0, 0)$ is the decreasing chain of $\ell$-subgroups
$$U_k = \{ (a, b) \in G \mid (\forall n < k,\; a(n) = b(n) = 0) \;\land\; (\forall n \ge k,\; a(n) = b(n)) \} \qquad (k \in \mathbb{N}).$$
Then:
1. $G$ is a Hausdorff $t\ell$-group whose partial order relation $\le \subseteq G \times G$ is closed.
2. $A = F \times \{0\}$ and $B = \{0\} \times F$ are closed normal $t\ell$-subgroups (indeed $\ell$-ideals) of $G$, and $G$ is $\ell$-isomorphic to $A \oplus B$.
3. Since $U_0 \cap A = U_0 \cap B = \{(0, 0)\}$, both $A$ and $B$ carry the discrete subspace topology, so the topological direct sum $A \oplus B$ is discrete.
4. $G$ is not discrete, because $(e_k, e_k) \in U_k \setminus \{(0, 0)\}$ for every $k \in \mathbb{N}$.
5. Consequently, $G$ is not homeomorphic—and in particular not topologically isomorphic—to $A \oplus B$.

## Files

| File | Description |
| :--- | :--- |
| `Problem147.lean` | Standalone `Init`-only Lean 4 (`v4.36.0`) formalization (923 lines) |
| `lean-toolchain` | Specifies `leanprover/lean4:v4.36.0` |
| `verify_all.py` | Portable stdlib-only Python verification and static audit script |
| `REPORT.md` | Full mathematical report, literature audit, and verification details |

## Verification

```bash
lean Problem147.lean
python3 verify_all.py
```

Both `Problem147.problem_1_47_disproved` and `Problem147.no_top_lgroup_iso` depend only on the standard Lean axioms `[propext, Classical.choice, Quot.sound]`.
