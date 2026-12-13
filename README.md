# Indoor Obstacle Depth Benchmark

A camera-based indoor obstacle detection benchmark using Depth Anything V2, MiDaS, classical machine learning and explicit steering rules. Developed for COMP1818 with AI assistance.

## Multi-room coursework benchmark

[Open the notebook in Colab](https://colab.research.google.com/github/suji2511/indoor-obstacle-depth-benchmark/blob/main/coursework/benchmark.ipynb)

The benchmark uses 15 NYU Depth V2 development scenes and 30 separate test scenes, with one image per scene and seed 1818. It evaluates distance estimates, near-obstacle masks and simulated steering decisions.

- Frozen Small and Base depth models, development-only inverse-depth calibration, and a 518-pixel Base comparison.
- RANSAC floor rejection, development-derived height constraints and lowest-plane selection.
- RGB rules, naive Bayes, logistic regression, decision trees, trivial baselines and Canny edges.
- Scene bootstrap confidence intervals, paired Wilcoxon tests with Holm adjustment, brightness and blur checks.

| Selected result | Value |
|---|---:|
| Base calibrated AbsRel, 322 pixels | 0.143 |
| Base calibrated AbsRel, 518 pixels | 0.128 |
| Base calibrated obstacle F1, 322 pixels | 0.660 |
| Base calibrated obstacle F1, 518 pixels | 0.725 |
| Base F1 after ordinary floor rejection | 0.476 |
| Base F1 with height constraint and lowest plane | 0.601 |

Floor rejection recovered part of its initial loss but remained below the calibrated detector without floor rejection. These are offline results on 30 rooms. The steering checks evaluate decisions from masks and do not establish collision avoidance on a physical robot.

## Files and reproduction

- [Notebook](coursework/benchmark.ipynb) — select a T4 GPU in Colab and run all cells. Dependencies and assets are retrieved by the notebook.
- [Final saved results](coursework/results) — CSV measurements, metadata, tables and direct Matplotlib PDF figures.
- [LaTeX report sources](coursework/report) — compile main.tex with the supplied class, bibliography and figures.

The final saved run took 70.07 seconds before packaging, including 40.48 seconds for inference. Median latency was 43.6 ms for Small on T4, 97.1 ms for Base at 322 pixels and 303.3 ms for Base at 518 pixels. MiDaS ran on CPU at 209.3 ms. Download and hardware conditions affect runtime. The notebook is saved with outputs cleared; the results directory contains the final executed measurements.

The dataset and pretrained checkpoints retain their original licences and are downloaded from their publishers. The source notebook links those resources. AI assistance covered code, debugging, figures, statistical analysis and report drafting, as described in the report declaration.

