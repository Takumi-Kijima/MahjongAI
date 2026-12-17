# Baseline and Knowledge-Augmented PD2-1K

[Project overview](../README.md) · [Model architecture](model-architecture.md)

Both variants trained from random initialization on the same PD2-1K games and teacher targets. They used the same five seeds, with matching optimization order within each seed pair. Each run completed five epochs and 2,955,650 optimized decisions. All tables show the mean and sample standard deviation across the five seeds.

## Training and validation

| Epoch 5 metric | Baseline | Knowledge |
| --- | ---: | ---: |
| Training grouped KL | 0.0628 ± 0.0007 | 0.0422 ± 0.0011 |
| Validation grouped KL | 0.0596 ± 0.0007 | 0.0396 ± 0.0005 |
| Teacher group agreement | 87.46% ± 0.23% | 89.51% ± 0.15% |
| Concrete argmax agreement | 87.45% ± 0.24% | 89.50% ± 0.14% |

Training KL averages the online loss over the final epoch. Teacher group agreement compares the highest-probability group with the teacher’s highest-probability group. Concrete argmax agreement first picks the highest-probability legal move and then maps it to its teacher group.

## Basic Skill Benchmark

The primary analysis uses the 1,258 cases whose originating games are absent from the training data. Greedy accuracy scores the highest-probability legal move against the accepted answers. Correct-action probability sums the policy mass on all accepted answers.

| Category | Decisions | Baseline accuracy | Knowledge accuracy | Baseline correct-action probability | Knowledge correct-action probability |
| --- | ---: | ---: | ---: | ---: | ---: |
| Overall | 1,258 | 99.90% ± 0.07% | 100.00% ± 0.00% | 94.27% ± 0.16% | 96.16% ± 0.20% |
| B01 | 375 | 100.00% ± 0.00% | 100.00% ± 0.00% | 95.52% ± 0.46% | 95.47% ± 0.39% |
| B02 | 104 | 100.00% ± 0.00% | 100.00% ± 0.00% | 96.94% ± 0.36% | 96.83% ± 0.42% |
| B03 | 109 | 99.08% ± 0.92% | 100.00% ± 0.00% | 81.62% ± 1.13% | 92.30% ± 0.26% |
| B04 | 330 | 100.00% ± 0.00% | 100.00% ± 0.00% | 98.63% ± 0.17% | 98.95% ± 0.10% |
| B05 | 235 | 100.00% ± 0.00% | 100.00% ± 0.00% | 94.87% ± 0.59% | 96.99% ± 0.44% |
| B06 | 105 | 99.81% ± 0.43% | 100.00% ± 0.00% | 85.29% ± 0.84% | 91.30% ± 1.09% |

![Learning curves through all 19 checkpoints plotted against optimized decisions.](../figures/knowledge-pd2-by-decisions.png)

![Learning curves plotted against elapsed training time over the common observed time range.](../figures/knowledge-pd2-by-time.png)

The decision axis counts repeated exposure across epochs. The time axis starts after epoch-zero evaluation and ends at the earliest finishing seed. Its values are interpolated between recorded checkpoints. Both figures use a symmetric-log horizontal scale to show early learning.

## Greedy matches against Mortal-S42

Each final model played 1,000 matches against three Mortal-S42 opponents. All models used the same seeds and played 250 matches in each seat.

| Learner metric | Baseline | Knowledge |
| --- | ---: | ---: |
| Average rank | 2.694 ± 0.034 | 2.630 ± 0.034 |
| First place | 19.72% ± 0.80% | 20.76% ± 1.05% |
| Second place | 22.30% ± 1.56% | 24.22% ± 0.59% |
| Third place | 26.84% ± 0.68% | 26.32% ± 1.06% |
| Fourth place | 31.14% ± 1.51% | 28.70% ± 1.59% |
| Average final points | 22,547 ± 508 | 23,757 ± 370 |
| Win rate | 20.37% ± 0.59% | 20.95% ± 0.60% |
| Deal-in rate | 14.71% ± 0.76% | 13.84% ± 0.31% |
| Open-call rate | 27.08% ± 2.35% | 27.33% ± 1.55% |
| Riichi rate | 18.35% ± 0.61% | 17.64% ± 1.63% |
| Dama win rate per seat-round | 2.60% ± 0.16% | 3.20% ± 0.43% |
| Dama share of winning claims | 12.77% ± 0.89% | 15.27% ± 2.06% |
| Average win points | 6,614 ± 192 | 6,607 ± 240 |

Win, deal-in, open-call and riichi rates use learner seat-rounds. Average win points use winning claims.

## Compute measurements

| Metric | Baseline | Knowledge |
| --- | ---: | ---: |
| Dataset feature replay (minutes) | 1.56 ± 0.02 | 14.05 ± 0.41 |
| Time to final weights (minutes) | 8.15 ± 0.01 | 11.01 ± 4.44 |
| GPU job time (minutes) | 10.57 ± 0.17 | 26.23 ± 4.16 |
| CUDA training-region time (minutes) | 7.85 ± 0.01 | 10.63 ± 4.42 |
| Peak allocated GPU memory (MiB) | 1,053.04 ± 0.87 | 1,059.49 ± 0.89 |
| Peak reserved GPU memory (MiB) | 1,462.40 ± 20.17 | 1,483.20 ± 37.86 |

Training used NVIDIA L40S GPUs on shared nodes. GPU job time includes dataset preparation, validation, and checkpointing. The CUDA-event interval spans each optimization region. GPU memory peaks are from the training process.

## PD2-10K extension (December 17, 2026)

The knowledge-augmented model was also trained using 10,000 teacher games. The final Knowledge PD2-10K run completed 29,687,210 optimized decisions. The 10K comparison uses one model seed per condition and is preliminary; the 1K reference is the five-seed mean reported above.

| Metric | Baseline PD2-10K | Knowledge PD2-10K | Knowledge PD2-1K (mean) |
| --- | ---: | ---: | ---: |
| Training KL | 0.01981 | 0.01613 | 0.04218 |
| Validation KL | 0.01515 | 0.01297 | 0.03961 |
| Teacher group agreement | 93.97% | 94.27% | 89.51% |
| Concrete argmax agreement | 93.94% | 94.22% | 89.50% |
| Basic benchmark accuracy (all 1,269 cases) | 100.00% | 100.00% | 100.00% |
| Correct-action probability (all 1,269 cases) | 96.72% | 96.82% | 96.15% |
| Average rank vs. Mortal-S42 | 2.610 | 2.547 | 2.630 |
| Average final points | 23,494.3 | 24,494.8 | 23,757.5 |
| Win rate | 20.38% | 20.95% | 20.95% |
| Deal-in rate | 13.49% | 12.47% | 13.84% |
| Measured training-loop time (minutes) | 86.16 | 85.06 | 10.63 |

Both 10K variants scored 100% accuracy on the common 1,127 benchmark cases whose source games were excluded from training. The match evaluation used 1,000 games per model against three Mortal-S42 opponents, with common game seeds and balanced seats.

The Knowledge PD2-10K L40S job took 95 minutes 23 seconds, with peak allocated GPU memory of 1,059.51 MiB and peak reserved memory of 1,560 MiB. Comparable peak memory measurements for the earlier 10K baseline are unavailable. Training-loop time excludes feature preparation and should not be interpreted as total pipeline cost.

These preliminary results suggest improved imitation fidelity and match performance with knowledge features at the larger data scale. The rank difference of 0.063 and deal-in-rate difference of 1.02 percentage points are descriptive; statistical significance and robustness across training seeds have not yet been established.
