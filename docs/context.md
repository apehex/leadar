# Context

## Project Goal

The goal of this project is to explore geospatial data in order to identify
unknown or unlabeled points of interest (POI), such as:

- archaeological sites
- underground cavities
- abandoned or forgotten infrastructures
- unusual terrain formations

The focus is not on classification alone, but on **discovering structured
anomalies** that deviate from the expected landscape.

---

## Core Idea

Instead of directly detecting "interesting places", the approach is:

1. learn the structure of known landscapes
2. explain the regular components (roads, buildings, vegetation, etc.)
3. identify residual patterns that:
   - are not explained by known classes
   - exhibit spatial coherence or structure

This is framed as:

> structured novelty detection on top of supervised landscape understanding

---

## Data Modalities

The project relies on multiple complementary sources:

- LiDAR point clouds (3D geometry)
- terrain models (DTM / DSM / CHM)
- orthophotos and satellite imagery
- vector maps (roads, buildings, parcels, etc.)
- geological and cave inventories
- historical imagery and maps

Each modality reveals different aspects of the landscape.

---

## Key Hypothesis

A meaningful POI is characterized by:

- geometric or spatial structure
- deviation from expected patterns
- persistence across space, scale, or modality

Therefore, detecting POI requires:

- modeling what is *normal*
- identifying *structured deviations*, not just noise

---

## Non-Goals

- not building a production-ready GIS system
- not optimizing for performance at early stages
- not relying solely on labeled datasets
- not restricting the project to LiDAR only

---

## Success Criteria

The project is successful if it can:

- highlight candidate areas that are:
  - unexplained by known datasets
  - spatially structured
- recover known POI as a sanity check
- produce interpretable outputs for human exploration

---

## Philosophy

This is an exploration-driven project.

Curiosity and discovery take priority over:
- benchmarks
- standard tasks
- immediate applicability

The objective is to build tools that:
- augment human exploration
- reveal hidden structure in geospatial data
