# From time-ordered paths to optical contractions

The [Bartlett–Rudolph–Spekkens bridge](BARTLETT_RUDOLPH_SPEKKENS_BRIDGE.md) supplies the reference-frame tools for the optical receiver. For the walk companion, read Balázs Endre Szigeti, Gábor Homa, Zoltán Zimborás and Norbert Barankai, *Short-time behavior of continuous-time quantum walks on graphs*, Phys. Rev. A **100**, 062320 (2019). Use the pinned [arXiv version](https://arxiv.org/abs/1905.03914v2).

| Read | Work out |
| --- | --- |
| [Szigeti et al., §II.1](https://arxiv.org/html/1905.03914v2#S2.SS1) | Write the ordered hopping integrals from a source site to a target. Replace each scalar hopping factor by an SU(2) transport and keep the product ordered along the walk. Graph distance still gives the earliest possible arrival. |
| [Szigeti et al., §III.4](https://arxiv.org/html/1905.03914v2#S3.SS4) | Move a known scalar site potential into the phases of the hopping edges. Show that a time-dependent unitary conjugation keeps the hopping norm and hence the uniform bound on the expansion tail. |
| [Optical threshold](../science/threshold.md), [receiver](../science/receiver.md) | Follow an internal index through the station-local permutations. The trace closes over the same eight-edge walk, then the receiver reads it through a product of local signs. |

## Worked check

Mark two peripheral sites on opposite triangles. List the unique three-hop path and the two four-hop detours. Reverse one detour and join it to the other. The resulting closed walk uses every triangle edge plus the bridge in both directions. Its trace depends on both rotation axes, while either loop trace alone is fixed.

In the walker calculation the internal state $`I_2/2`$ and site measurement turn the detours' interference into $`\tfrac12\operatorname{tr}(A^\dagger B)`$. In the photon calculation, start at the same point on the closed walk and assign one bin per edge. Match the two adjacent bins at each station occurrence. The same ordered product appears in the trace of the polarization matrices. [Walk companion](../science/driven-walk.md) · [Eight-photon walkthrough](WALKTHROUGH.md)

As a check on the counting, split the three-hop time simplex at the bridge hop. The bridge-time density is proportional to $`x(1-x)`$, which is unchanged under $`x\mapsto1-x`$. The flip is odd under this reflection, so the cubic coefficient vanishes. The detour weights are interchanged by reflection, so their integrals have opposite signs. This is the step that changes the small-time shot law. In the optical exercise, the corresponding resource question is how many photons must arrive before the local frame can renew. [Drive optimization](https://github.com/GoGoKo699/Quantum-Flux-Observability/blob/main/science/relative-axis-drive.md)
