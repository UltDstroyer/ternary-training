# Ternary training

Experiments on how to train models whose weights are constrained to three values. This repo focuses on training behavior and reproducible comparisons. The recurrent architecture and its existing experiments live in [ternary-recurrent-lm](https://github.com/UltDstroyer/ternary-recurrent-lm).

## First experiment

Use one small model and compare three runs with the same architecture, data split, token budget, and seeds:

| Run | What changes |
| --- | --- |
| Full-precision control | Train and evaluate with full-precision weights. |
| Ternary from the start | Use ternary weights in the forward pass throughout training. |
| Delayed ternarization | Start training at full precision and introduce ternary weights after a fixed warmup. |

Record validation loss against training tokens and wall-clock time. Evaluate the final ternary runs using ternary weights, and record the seeds, hardware, and quantization settings alongside the results.

**Status:** Experiment design. Training code and results are pending.

Part of [ternary-models](https://github.com/UltDstroyer/ternary-models).
