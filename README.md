# Quantum backflow at native C19 ticks

This Lean development exhibits two-mode quantum backflow on the free transverse
tangent branch of the unchanged C19 action. It uses the quantum speed-limit
development's periodic packet synthesis, Wigner's positive-frequency root, and
C19Core's oriented matter bond current.

The two occupied modes each carry positive current through every plane when
prepared alone. Their coherent superposition carries negative current across a
fixed plane. The theorem certifies both cuts of the periodic slab and connects
the signed flux to its change in staggered matter phase charge. All fluxes and
charges are stated per transverse site.

## Main declarations

| Declaration | Result |
| --- | --- |
| `full_action_derivative` | Under `StableBand h`, the two-mode line is a matter first variation of the reciprocal centered update. The regulator first variation is zero on this free branch. |
| `plane_flux_is_action_flux` | The scalar current equals the oriented C19 face-and-edge bond flux across the plane. |
| `forward_modes_at_tick` | Both occupied modes have positive individual current at every tick. |
| `backflow_weight_iff` | The initial current reverses precisely when the fast-mode weight lies strictly between `sqrt(2) / 2` and `1`. |
| `compact_interval_backflow` | At step size `1 / 1000000`, the right-cut signed transfer is at most `-N h / 8` and slab charge rises by at least `N h` for every `N ≤ 16`. |
| `weighted_regional_readout_error` | Under `StableBand h` and `0 ≤ w ≤ 1`, bounds the four-slice difference between weighted staggered phase charge and weighted spatial intensity scaled by the slow-mode root's imaginary part divided by `h`, at every tick. |
| `weighted_both_effects` | Every mode weight strictly between `799/1000` and `801/1000` has negative right-cut current through tick 16 and rising regional spatial intensity on the first tick. |

The regional observable is the native staggered phase charge. The result concerns
an exact periodic free tangent history. It leaves open an infinite-line
continuum backflow bound, a Born-density identification, and nonlinear
finite-amplitude backflow with regulator response.

The same packet also has conserved total spatial intensity, exactly 41/25 in
the spatial average. At the first committed tick, Lean proves that its
four-slice regional intensity and normalized regional intensity both rise
while the selected plane current is negative. This is an independent spatial
intensity statement for one finite tick. The phase-charge transfer theorem
continues through sixteen ticks.

The weighted packet is also proved to satisfy the same native recurrence and
action-derived tangent equation. Its amplitude interval is open, so the
backflow result is not tied to the single weight `4/5`. An exact readout
identity and a uniform regional error bound quantify how the native
time-link phase charge differs from spatial intensity.

## Verification

Run `python verify.py` with the pinned Lean toolchain. The script builds every
owner module and checks all compiled declarations against the standard Lean
axiom allowlist. The sign bounds come from exact character identities and
analytic estimates, without trajectory simulation.

The continuum precedent is A. J. Bracken and G. F. Melloy,
[Probability backflow and a new dimensionless quantum number](https://doi.org/10.1088/0305-4470/27/6/040),
J. Phys. A **27** (1994), 2197–2211.

## Research preprint

- [Published preprint v1.1](https://doi.org/10.5281/zenodo.25770393), [previous v1.0](https://doi.org/10.5281/zenodo.25767443), and [concept DOI](https://doi.org/10.5281/zenodo.25767442).
- [Manuscript archive](paper/README.md) and [exact owner-verified source](https://github.com/gpartin/LeanBackflowDerivation/tree/295f968139b947175e52c32c5e420bd67a734324).
- At publication the preprint reported owner-verified mathematics, not LeanPool acceptance. [LeanPool #1805](https://github.com/LeanPool/lean-pool/pull/1805) was merged January 1, 2027 UTC at [50beef3](https://github.com/LeanPool/lean-pool/commit/50beef3b90bb9e42dc3f5c15256694c21a6e97a2). See [accepted scope and owner parity](LEANPOOL_ACCEPTANCE.md). Formal acceptance is not peer review or experimental confirmation.
