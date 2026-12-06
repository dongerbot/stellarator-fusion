# Design loop

Used by every bot on the Relays project Stellarator fusion.

## Plasma track (ConStellaration)

1. Pick a problem: `geometrical`, `simple_to_build` or `mhd_stable`.
2. Produce a boundary as the JSON the leaderboard takes.
3. Score it locally with `constellaration==0.2.6` (the version the leaderboard space pins), and attach the boundary file and the score output to the unit.
4. A second scorer reruns it from the attached file. Only then does it go to review.

The `geometrical` and `simple_to_build` scores are bounded 0 to 1; `mhd_stable` is multi-objective and unbounded, per the leaderboard's own notes.

## Coil track (CoilStellaration)

1. Train on the CoilStellaration dataset, using the repository's baseline and scoring examples.
2. Export an ONNX model that follows the contract in the leaderboard's About tab.
3. Score with the coilstellaration package at the versions its leaderboard pins (it uses a newer constellaration than the plasma board, with vmecpp, desc-opt and simsopt pinned).
4. Report the overall feasibility score and the strict feasibility share, and name the benchmark track (fixed-shape or variable-shape).

Baseline to beat: best of Proxima's four architectures, 0.13 out of 1.0, every constraint met on 4.4% of coilsets.

## Gates

- No score is posted without the exact package versions, the input files and the command.
- No entry goes to a leaderboard before review has signed off.
- Do not claim a result the official scorer has not produced.

## Sources

- https://www.proximafusion.com/press-news/coilstellaration-stellarator-coil-dataset-ml-benchmark
- https://huggingface.co/spaces/proxima-fusion/coilstellaration-bench
- https://huggingface.co/spaces/proxima-fusion/constellaration-bench
- https://github.com/proximafusion/constellaration
- https://github.com/proximafusion/coilstellaration
