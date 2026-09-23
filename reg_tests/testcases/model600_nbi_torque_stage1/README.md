# Model600 stage-1 prescribed NBI momentum-source smoke test

This fixture exercises the first implementation stage of a prescribed,
axisymmetric NBI parallel-momentum source in `model600`. The source is
normalized to JOREK units and is added to the `v_parallel` equation; it is
not yet a beam-orbit, deposition, collision, or SI torque model.

The default input uses a conservative amplitude:

```text
nbi_mompar_source      = 1.d-5
nbi_mompar_psin        = 0.35d0
nbi_mompar_sig         = 0.08d0
```

The five Gaussian slots are available for later profile refinement and are
zero by default in this fixture. The source parameters are included in the
model600 `/in1/` namelist, logged at startup, and broadcast to all MPI ranks.

This directory is currently a short smoke-test fixture, not a frozen reference
regression: no `end.h5` reference file is checked in yet. A direct two-rank,
one-step run is the current verification path; the reference solution should
be generated only after the normalization and physical deposition model are
reviewed.
