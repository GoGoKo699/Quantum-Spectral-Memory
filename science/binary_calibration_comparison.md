# Binary calibration at the boundary of the spectral model

[Quantum-Memory-Calibration](https://github.com/GoGoKo699/Quantum-Memory-Calibration) asks how much pre-storage profile information an encoder and decoder need. [Inhomogeneous-Collective-Memory](https://github.com/GoGoKo699/Inhomogeneous-Collective-Memory) supplies the common X/Z field model and its spin-sector encoding. This repository supplies the [Schur-channel comparison](spectral_law.md#lemma-2-a-converse-for-arbitrary-encoding-and-classical-records) used in the [joint proof](https://github.com/GoGoKo699/Quantum-Memory-Calibration/blob/main/science/binary_collective_memory.md).

## Recovering a Schur comparison

For known dephasing generators, the entire hold is a Schur channel in the common eigenbasis. With both collective X and Z fields, those generators generally have a nonzero commutator. Condition instead on the pair of one-spin unitaries $`U_a,U_b`$ produced by the same fields for the two known positive coupling values. Each spin sees the unitary for its class. Averaging uniformly over independent class labels at fixed rotations gives the tensor power of the single-spin mixture $`(\operatorname{Ad}_{U_a}+\operatorname{Ad}_{U_b})/2`$.

In the eigenbasis of the relative rotation $`U_a^\dagger U_b`$, the one-spin mixture is dephasing followed by an output unitary. Its off-diagonal magnitude is $`\lambda=|\operatorname{tr}(U_a^\dagger U_b)|/2`$. The positive Schur comparison bounds the conditional channel by $`(1+\lambda)^n`$ times an entanglement-breaking channel. The common-field diffusion gives positive probability to neighborhoods with arbitrarily small $`\lambda`$ at every fixed positive time. This supplies the lower bound on the calibration budget for vanishing error. Revealing the labels on a subset of spins and taking a multiplicity code in each revealed class attains the same rate, $`Q_{XZ}(b)=Q_Z(b)=\min\{b,1\}`$ for $`b`$ bits per spin. The [joint rate proof](https://github.com/GoGoKo699/Quantum-Memory-Calibration/blob/main/science/binary_collective_memory.md#exact-rate-with-vanishing-error) treats both hard alphabet size and conditional mutual information.

## Exact finite comparisons

The benchmark removes the X field at the same hold time and Z noise strength. The table uses coupling values $`1,\sqrt{2}`$.

| Promise and resource | Z-only | Collective X/Z |
| --- | ---: | ---: |
| Supplied profile $`(1,1,\sqrt{2},\sqrt{2})`$ · largest exact payload dimension | 4 | 1 |
| Either $`123\mid456`$ or $`124\mid356`$ with one shared message · largest exact payload dimension | 5 | 2 |
| Same two-profile promise · fixed-length calibration bits to store two exact qubits | 0 | 1 |
| Every binary six-spin profile · minimum message alphabet for one exact qubit | 3 | 8 |

For four spins, the Z-only weight spaces have dimension two in each class. The two-spin rotation representation has one singlet and one triplet with multiplicity one, so the X/Z memory has exact dimension one. For the six-spin swap, the common endpoint decoder preserves a qubit by matching the cross-profile overlaps in two distinct pair-spin sectors. The joint interaction algebra alone would give no common passive logical qubit. Over the full six-spin family, the optimal alphabets require two and three fixed-length bits, respectively. See the [swap proof and decoder](https://github.com/GoGoKo699/Quantum-Memory-Calibration/blob/main/science/binary_collective_memory.md#one-message-for-two-six-spin-assignments) and the [full-family finite certificate](https://github.com/GoGoKo699/Quantum-Memory-Calibration/blob/main/science/binary_collective_memory.md#full-six-spin-promise-eight-messages-for-one-exact-qubit).

[Scientific account](README.md) · [Watrous bridge](../learning/anchor.md#from-gaussian-phases-to-binary-calibration)
