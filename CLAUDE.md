# CLAUDE.md

Guidance for working in this repository (added by the replication, not by the authors).

## What it is

Code of "Robust Self-Reconfiguration for Fault-Tolerant Control of Modular Aerial Robot Systems" (ICRA 2025): Python
scripts that compute the controllability margin (CM) of drones docked in a rectangle and plan how to move a failed unit to
a better place, and two CoppeliaSim 4.6 scenes. No package, no tests, no dependency list (numpy, scipy, matplotlib, imageio).

## Run

Settings are edited in the files; run from `Algorithm/`, because images are written to the current folder.

- `Algorithm1_Find_Optimal_Reconfiguration.py`: M, N (lines 225, 226), failed rotors (229). Uses `CM1.py`.
- `Algorithm3_Plan_Disassembly_Assembly_Sequence.py`: `case` (line 14). Uses `CM.py`, `quadrotor_graph.py`,
  `single_arrangement.py` (one unit at a time) and `regular_arrangement.py` (groups of units, no CM computed).
- `minn_controllability.py` (Algorithm 2 of the paper) is a stub; the search for the smallest subassembly is not released.

## Things to know

- `CM.py` uses 0.825 kg per unit and `CM1.py` 0.925 kg. The numbers of the paper need 0.925 kg.
- `CM1.py` ignores M and N (six fixed positions, 0.265 m apart along the long side) and its status codes (0 = healthy, 5 = failed)
  are not those of `Algorithm1` (0 = failed, 1 = healthy). The version of commit 5bace5d fits `Algorithm1`.
- `Algorithm1` keeps the configuration with the lowest CM (line 205), not the highest.
- Negative CM values only have a meaningful sign: `acai()` returns minus the smallest absolute value over all planes.

## Docker

`docker build -t osrr/ruihuangnus__mars-reconfig:demo .` and `docker run --rm osrr/ruihuangnus__mars-reconfig:demo` (CPU only, 1 to 2 minutes).

- `docker/demo/run_demo.py`: runs the released scripts in copies, compares with README GIFs and paper, prints the result line.
- `docker/demo/cm_check.py`: independent CM (facets, linear program, convex hull).
- `docker/demo/extra.py`: information on the differences (mass, spacing, all plans, baseline subassemblies).
- `docker/demo/CM1_5bace5d.py`: the authors' earlier `CM1.py`, unchanged, for comparison.
Simulation (optional): `docker/sim/Dockerfile` runs the two scenes headless in CoppeliaSim Edu 4.10. It builds only with
`--build-arg ACCEPT_COPPELIASIM_EDU_LICENSE=yes`; read the terms first and never publish that image. `run_scene.sh full|partial` runs a
scene, `pose_logger.lua` (add-on, ours) records the poses and stops the run, `analyse.py` checks sequence, shape and flight.
