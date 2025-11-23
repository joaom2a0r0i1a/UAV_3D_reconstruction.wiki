# System Overview

This framework introduces a unified approach to UAV exploration that:

- **Considers the UAVs Kinodynamic model and constraints in the planning process**
- **Uses TSDF/ESDF online mapping**
- **Performs Exploration gain computation**
- **Executes Online replanning and safe execution**

The core system runs in a receding-horizon loop:

**(1) Observe → (2) Update Map → (3) Sample Motions → (4) Evaluate Gains → (5) Execute Next Segment**

Both KRH-NBVP and KAEP maintain:
- **A continuously updated trajectory tree**
- **A local KRRT for rapid exploration steps**
- **A global KRRT (KAEP only) to escape local minima and achieve global coverage**
- **A Voxblox server for mapping, collision checking, and visibility estimation**
- **A camera model to compute expected information gain**