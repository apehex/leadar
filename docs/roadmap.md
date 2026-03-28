# Roadmap

This roadmap is exploratory and iterative.

The objective is to progressively move from data understanding
to structured anomaly detection.

---

## Phase 0 - Context and Data Familiarization

Goal:
- understand data formats, coverage, and limitations

Tasks:
- download sample LiDAR tiles
- inspect LAS/LAZ structure
- visualize point clouds
- load vector datasets (roads, buildings)
- align coordinate systems

Deliverables:
- scripts to load and visualize data
- notes on data characteristics

---

## Phase 1 - Basic Processing Pipeline

Goal:
- build a minimal reproducible pipeline

Tasks:
- tile-based data loader
- feature extraction (height, intensity, etc.)
- simple visualization tools
- baseline preprocessing

Deliverables:
- dataset abstraction
- reproducible preprocessing pipeline

---

## Phase 2 - Supervised Baseline (Known Structure)

Goal:
- learn to model regular landscape elements

Tasks:
- generate weak labels from vector data
- train simple model (semantic classification)
- evaluate predictions visually

Extensions:
- introduce distance-based losses (SDF)
- test multi-scale inputs

Deliverables:
- baseline model
- qualitative evaluation plots

---

## Phase 3 - Representation Learning

Goal:
- learn features beyond labeled data

Tasks:
- implement self-supervised tasks:
  - reconstruction
  - masking
  - cross-modal prediction
- evaluate learned embeddings

Deliverables:
- pretrained encoder
- visualization of latent space

---

## Phase 4 - Anomaly Detection

Goal:
- identify unexplained regions

Tasks:
- compute anomaly scores:
  - reconstruction error
  - uncertainty
  - model disagreement
- generate anomaly maps

Deliverables:
- anomaly heatmaps
- candidate region extraction

---

## Phase 5 - Structured Anomaly Ranking

Goal:
- filter meaningful POI candidates

Tasks:
- cluster anomaly regions
- compute structural metrics:
  - size
  - shape
  - symmetry
  - persistence
- rank candidates

Deliverables:
- ranked list of candidate POI
- visualization overlays

---

## Phase 6 - Multi-Modal Integration

Goal:
- improve robustness and confidence

Tasks:
- combine LiDAR, imagery, and vector data
- detect cross-modal inconsistencies
- refine anomaly scores

Deliverables:
- multi-modal anomaly detection
- improved ranking

---

## Phase 7 - Validation and Exploration

Goal:
- validate usefulness of results

Tasks:
- compare with known inventories
- inspect top candidates manually
- document interesting findings

Deliverables:
- case studies
- visual reports

---

## Long-Term Directions

- vectorized output generation
- temporal analysis (historical data)
- active learning with human feedback
- interactive exploration tools

---

## Guiding Principles

- prioritize insight over performance
- keep iterations small and fast
- validate assumptions early
- embrace unexpected results
