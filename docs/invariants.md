# Invariants

This document defines hard constraints that should remain stable across the project.

---

## Data Invariants

- all spatial data must be expressed in a consistent coordinate system
- transformations between coordinate systems must be explicit
- raw data should never be overwritten
- preprocessing steps must be reproducible

---

## Modeling Invariants

- models must operate on spatially localized data (tiles or patches)
- outputs must be interpretable in geographic space
- no model should rely on implicit global ordering of points
- predictions must be traceable back to input data

---

## Experimentation Invariants

- experiments must be reproducible from configuration alone
- results must be comparable across runs
- randomness must be controlled where possible

---

## Evaluation Invariants

- evaluation must include qualitative inspection (visualization)
- quantitative metrics alone are insufficient
- outputs must be human-interpretable

---

## Documentation Invariants

- assumptions must be stated explicitly
- decisions must be recorded when they impact structure
- context must reflect the current understanding of the problem

---

## Scope Invariants

- the project remains research-oriented
- infrastructure complexity must remain minimal
- simplicity is preferred over generality

---

## Failure Handling

- failure cases must be logged and analyzed
- unexpected behaviors are treated as signals, not bugs
