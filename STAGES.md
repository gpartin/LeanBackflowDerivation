# Backflow proof stages

1. Prepare one periodic C19 free transverse packet on an eight-site axial
   quotient, constant across each transverse plane. Use only two right-going
   modes of the same positive-frequency branch. Connect the explicit two-mode
   formula to the existing native packet recurrence and its reciprocal-field
   first variation.
2. Reduce the directed C19 flux to the scalar axial link current, with the
   face and edge weights counted exactly. Prove the centered time-link
   continuity identity and the regional balance with both periodic cuts.
3. Certify inward transport through the right boundary over a finite
   interval, and distinguish the other boundary explicitly. Show that
   each occupied mode by itself has a strictly positive forward current.
   Treat spatial intensity and native matter phase charge as separate
   observables unless a further identity is proved.
4. Use the native Fourier Parseval identity to prove exact, positive total
   spatial intensity at every tick. Derive the spatial interference term on
   the same four-slice region, then prove its normalized intensity rises on
   the first tick while the action current points backward.
5. Bound the difference between the staggered phase charge and the positive
   spatial intensity using the exact two-root residual at each site and in the
   four-slice region. This is a readout comparison, not an identification of
   the two densities.
6. Generalize the mode weight around 4/5 and certify an open interval with
   persistent backward current and regional transfer across the existing
   sixteen-tick observation window. Prove the regional spatial intensity
   increases on the first committed tick throughout the same interval.

Stages 5 and 6 are now kernel-checked in `ReadoutBridge`, `Amplitude`, and
`WeightedIntensity`. The readout comparison bounds the difference between
staggered phase charge and spatial intensity at every site and across the
four-slice region. For every weight strictly between 799/1000 and 801/1000,
the native right-cut current is negative through tick 16. The spatial
intensity increase is certified for the first tick; no monotone intensity
claim is made for the whole interval.

The closest reused declarations for stages 5 and 6 are
`C19SpeedLimit.synthesis_parseval` and `packet_native_step` at
`b1d48f215dc5f649bb2c41dc993bbb6c33948c09`, `C19Wigner.root_eq_exp`
at `85913c3715a2ef8f3e4dcc72bae81f32d5b13ca2`, and
`LeanGauge.Matter.cross` and `flux` from C19Core
`c4cc12f3c6b4e99cc7c6a2ce7bc9d0134d7729b7`. The existing project
theorems `Backflow.compact_interval_backflow`, `backflow_weight_iff`, and
`total_intensity_exact` are the compiled consumer applications. The new
implications are a quantitative density comparison and a non-singleton
weight window for the same signed current and committed history. The
workspace discovery command ran against the local provider inventory;
public refresh is unavailable while GitHub DNS fails.

The observable is a per-transverse-site current and regional time-link
matter charge on a periodic free transverse tangent sector. C19Core is
unchanged. No force, interaction, numerical trajectory, or continuum
backflow constant is an input.

The provider pins are C19Core `c4cc12f3c6b4e99cc7c6a2ce7bc9d0134d7729b7`,
LeanQuantumSpeedLimitDerivation `b1d48f215dc5f649bb2c41dc993bbb6c33948c09`,
LeanWignerDerivation `85913c3715a2ef8f3e4dcc72bae81f32d7b13ca2`, and
LeanEhrenfestDerivation `049346ea26f5c6586df445a10e1ab30d898239d9`.
Use the periodic packet and C19 flux, rather than assuming that a negative
Wigner value already proves a directional charge transfer. The Wigner root
has positive temporal phase. Right-going spatial characters use the
corresponding negative exponent. The odd-period Wigner marginals are
outside this explicit eight-site preparation.

The discovery sweep over 105 owner, archived and mirrored repositories did
not find an existing backflow proof. The new-project preflight covers the
current checkout inventory. The owner-specific command is gated by two
other unregistered checkout names in C19Workspace.
