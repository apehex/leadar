# Decisions

Record of important design choices.

---

## D-001: Focus on anomaly discovery over direct classification

Instead of directly predicting POI, the project focuses on:

- modeling known landscape structure
- detecting structured residuals

Rationale:
- POI labels are incomplete or unavailable
- anomalies are more general than predefined classes

---

## D-002: Multi-modal data is required

The project integrates:

- LiDAR
- imagery
- vector maps
- terrain models

Rationale:
- no single modality captures all relevant structure
- cross-modal disagreement is a strong signal

---

## D-003: Use continuous geometric signals when possible

Prefer:
- distance fields
- vector fields
- reconstruction losses

Over:
- hard classification labels

Rationale:
- smoother optimization
- better handling of ambiguity
- more geometric information

---

## D-004: Human-in-the-loop evaluation

Outputs are intended to be:
- inspected
- interpreted
- validated manually

Rationale:
- ground truth is incomplete
- discovery is subjective

---

## D-005: Start with simple baselines

Before using advanced models:

- implement simple pipelines
- validate data and assumptions

Rationale:
- reduce complexity early
- identify failure modes quickly

---

## D-006: Avoid premature vector prediction

Initial models will not directly output vector geometries.

Instead:
- predict point-wise or raster fields
- derive vector representations via post-processing

Rationale:
- stability
- easier training
- better debugging
