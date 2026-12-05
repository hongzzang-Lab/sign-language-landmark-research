# Research Stages & Methods

Public research stages and previously presented feature representations.

- **KCI · Application — Published (2026):** Emergency sign language interpretation
- **[CICS'26 · Representation](cics-2026.md) — Official program SS07-07:** Feature combinations and robustness to input corruption
- **IPIU-oriented · Reliability — Ongoing:** Landmark reliability under incomplete observations
- **Future · Adaptation — Exploratory:** Robust landmark-based recognition

## Feature representations

The investigated landmark input uses **51 landmarks** (9 upper-body landmarks and 21 landmarks per hand), each with xyz coordinates.

- **153D:** 51 × 3 landmark coordinates
- **306D:** 153D positions + 153D temporal differences
- **317D:** 306D augmented with selected relative-distance and palm-normal geometry
- **347D:** Additional hand/finger-angle geometry

These are project-specific representations rather than universal sign-language-recognition standards.

[Back to README](../README.md) · [CICS'26 research](cics-2026.md) · [Research Flow](research-flow.md)
