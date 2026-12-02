# Relative loop axes from a driven site walk

The eight-step mixed loop in the [optical threshold proof](threshold.md) also controls site-only readout of a continuous-time quantum walk. Use the same two triangles and bridge, assign unit hopping magnitude to every edge, start one walker at a chosen site with internal state $`I_2/2`$, and measure its final site. A known real on-site drive acts as a scalar on the internal qubit. The walk charges the full duration $`t`$, including time spent applying the drive while hopping stays on. The [sister proof](https://github.com/GoGoKo699/Quantum-Flux-Observability/blob/main/science/relative-axis-drive.md) gives the sharp shot-law criterion, controls and numerical certificates.

## The common invariant

Choose peripheral sites $`s,v`$ on opposite triangles and gauge the three-edge path between them to the identity. Let $`A`$ and $`B`$ be the transports of the four-edge paths that detour on the left and right, respectively. Fix the orientations and write $`\eta`$ for the dot product of the axes of $`A`$ and $`B`$ in this gauge. Then

```math
q=\tfrac12\operatorname{tr}(A^\dagger B)
=\cos\alpha\cos\beta+\eta\sin\alpha\sin\beta.
```

This is the optical invariant with one loop orientation reversed. The [optical receiver](receiver.md) uses the trace of the corresponding oriented closed walk. Its score is formed by pairing consecutive steps at their common station. In the walk experiment the site probability is $`\operatorname{tr}(U_{vs}^\dagger U_{vs})/2`$. Its interference terms concatenate a path with the reverse of another and take the trace. To depend on both axes, one such closed walk needs three edges on each triangle and two bridge crossings. Shorter walks reduce to a single loop or to the identity, whose traces agree at fixed individual spectra.

## A midpoint flip and its charged implementation

Flip the sign on one triangle at the midpoint. After removing a terminal scalar phase, a bridge crossing at normalized time $`x`$ acquires the sign $`g(x)=+1`$ for $`x<1/2`$ and $`-1`$ for $`x>1/2`$. The time-ordering volumes give the three-hop moment and the two four-hop moments

```math
\begin{aligned}
\int_0^1 x(1-x)g(x)\,dx &= 0,\\
\frac12\int_0^1 x^2(1-x)g(x)\,dx &= -\frac{1}{64},\\
\frac12\int_0^1 x(1-x)^2g(x)\,dx &= \frac{1}{64}.
\end{aligned}
```

Thus $`U_{vs}=t^4(B-A)/64+O(t^5)`$ and the target click has probability $`t^8(1-q)/2048+O(t^9)`$. Distinct fixed axes give separated click coefficients when their dot products differ and both loop angles are noncentral. Counting these rare clicks takes order $`t^{-8}`$ fresh shots at fixed error. For the converse, the Hilbert–Schmidt Gram matrices of transports with at most three hops agree between hypotheses. This aligns the corresponding partial amplitudes by an isometry, leaving a difference of order $`t^4`$ in the square roots of site probabilities. A uniform bound of order $`t^8`$ on one-shot squared Hellinger distance follows.

With a finite on-site drive, write $`m=t\sup_{u,j}|D_j(u)|`$. Triangle-common potentials attain the cancellation at the least cap $`m=4.39816155304185\ldots`$, the root in $`(\pi,3\pi/2)`$ of $`2m^3-3\pi m^2+\pi^3-6\pi=0`$. At that cap, opposite saturated potentials on the central portion of the shot produce a clipped relative phase ramp. Independent sitewise potentials achieve the same shot law at $`m=\pi`$ with three equal time intervals and a different spatial sign cut in each. The sitewise least cap is characterized by an exact algebraic sequence with certified bounds $`2.6615<m_{\mathrm{site}}\leq\pi`$. Equality with $`\pi`$ remains open. [Drive threshold and proof](https://github.com/GoGoKo699/Quantum-Flux-Observability/blob/main/science/relative-axis-drive.md)

## Two resource questions on the same graph

| Access | What the eight-step walk establishes |
| --- | --- |
| Photon stream with independent unknown station frames | Exactly eight photons in a common frame window are necessary and sufficient. The [local receiver](receiver.md) needs at most two-bin optical delays. |
| One walker with scalar on-site control and site readout | The first axis-dependent probability terms combine eight hops. Suppressing the cubic arrival makes an eighth-order click and yields order $`t^{-8}`$ shots. |

The optical converse counts copies needed for a mixed contraction to survive frame averaging. The walk converse counts powers of the charged evolution time in two interfering amplitudes. To derive the shared trace in both descriptions, follow the [short-time learning bridge](../learning/SZIGETI_WALK_BRIDGE.md).
