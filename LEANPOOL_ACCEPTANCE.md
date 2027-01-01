# LeanPool acceptance and owner parity

[LeanPool PR #1805](https://github.com/LeanPool/lean-pool/pull/1805) merged January 1, 2027 at 00:09:25 UTC, [immutable accepted source](https://github.com/LeanPool/lean-pool/tree/50beef3b90bb9e42dc3f5c15256694c21a6e97a2/LeanPool/C19Backflow).

- [Accepted project card](https://github.com/LeanPool/lean-pool/blob/50beef3b90bb9e42dc3f5c15256694c21a6e97a2/LeanPool/projects/periodic-quantum-backflow.yaml)
- [Corrected exact accepted head b33760b](https://github.com/LeanPool/lean-pool/commit/b33760bd49d94b87887ebb2f670a310a2de01ac4)
- [Submitted owner pin](https://github.com/gpartin/LeanBackflowDerivation/tree/225819fe5fc9dd135dbb5fd5e8354d73c33a2ad9)
- [Published preprint v1.1 and historical owner proof](https://doi.org/10.5281/zenodo.25770393), [295f968](https://github.com/gpartin/LeanBackflowDerivation/tree/295f968139b947175e52c32c5e420bd67a734324)

The accepted formal scope is a periodic free transverse first variation. Maintainer Vasily Ilin requested an explicit stability hypothesis `StableBand h` for the native action derivative and both `StableBand h` and `0 ≤ w ≤ 1` for the weighted regional readout error. The corrected project card, formalization summary and entry document state these conditions; the maintainer approved the correction without any changed proof statements. The readout difference compares phase charge against the spatial intensity multiplied by the slow-mode root's imaginary part divided by h. The fixed specimen step and the open interval of weights for the separate finite-tick result remain unchanged.

The owner backport retains its pinned dependency APIs (including `LeanGauge.Matter.nativeArea`) and existing statements. Three compatible proof-maintenance changes narrow existing simplification lists in `Intensity`, `Persistence`, and `WeightedIntensity`, following the accepted port, without new dependencies. No generated LeanPool imports, challenge scaffold or unrelated helper reorganization is required.

The original preprints v1.0/v1.1, DOI records, historical owner pins, manuscript and figure bytes are unchanged. LeanPool acceptance is formal mathematical verification, not peer review, continuum infinite-line backflow, nonlinear electron dynamics, a Born-density identification or experimental confirmation.
