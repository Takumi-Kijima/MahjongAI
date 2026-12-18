# Distillation from Miai B and H

Research update, December 18, 2026. [Project overview](../README.md)

MahjongAI integrates the policy output of the official [Mikiri v2612 inference engine](https://github.com/nanomena/mikiri/releases/tag/v2612) (Miai Mahjong by nanomena, [project site](https://riichi.miai.moe/)). The engine was integrated with the existing concrete-action representation and checked against the evaluation environment's rules, including riichi and discard combinations and red-tile choices.

## Completed imitation and match evaluations

Each Miai teacher was distilled into the same compact Knowledge-Augmented architecture using 1K and 10K self-play training sets. Each teacher's validation split was held fixed between the two data sizes. These experiments used one training seed per condition. Miai provides a masked action policy distribution, and the teacher and student probabilities are compared over concrete legal actions. Prior Mortal-S42 PD2 experiments instead use grouped targets derived from Q values. Cross-teacher KL and agreement also depend on the visited states and target distribution.

| Teacher | Training size | Validation KL | Teacher agreement |
| --- | ---: | ---: | ---: |
| Miai B | 1K | 0.3754 | 77.07% |
| Miai B | 10K | 0.1964 | 84.66% |
| Miai H | 1K | 0.4209 | 75.65% |
| Miai H | 10K | 0.2106 | 84.67% |

The following evaluations used the same 1,000-game schedule, with one greedy model rotating through the four seats against three Mortal-S42 opponents.

| Policy | Mean rank | Win rate | Deal-in rate |
| --- | ---: | ---: | ---: |
| Miai B original | 2.387 | 21.41% | 11.10% |
| Miai H original | 2.369 | 21.03% | 9.69% |
| Knowledge, Miai B 1K | 2.615 | 20.06% | 12.07% |
| Knowledge, Miai H 1K | 2.550 | 20.22% | 11.20% |
| Knowledge, Miai B 10K | 2.532 | 20.03% | 12.05% |
| Knowledge, Miai H 10K | 2.514 | 20.40% | 11.25% |

Both 10K students reached 100% greedy accuracy on the provisional fixed basic-skill cohort. Those scores characterize the fixed cohort. Strategic performance is evaluated separately. The single-seed imitation runs and finite match evaluations limit conclusions about general improvement or differences between teachers.


### Completed fixed-policy critic comparison

Both critic architectures were trained on the same frozen-policy self-play data and evaluated on independent held-out games. The validation target is the Monte Carlo return under the PPO reward convention, expressed in units of 10,000 points. The actor and shared encoder tensors were unchanged, and the observed-input actor logits were bitwise identical after fitting.

| Critic | Validation MSE | MAE (points) | RMSE (points) | Explained variance | Pearson correlation |
| --- | ---: | ---: | ---: | ---: | ---: |
| Training-mean constant | 9.6328 | 26,520 | 31,037 | 0.0000 | — |
| Random linear | 9.6031 | 26,417 | 30,989 | 0.0037 | 0.0612 |
| Random MLP | 9.6340 | 26,524 | 31,039 | -0.0001 | -0.0127 |
| Fitted linear (epoch 19) | 8.0947 | 22,619 | 28,451 | 0.1597 | 0.3998 |
| Fitted MLP (epoch 2) | 8.0909 | 22,537 | 28,444 | 0.1602 | 0.4006 |

Both fitted heads reduced held-out error relative to the constant and initial heads. The MLP achieved the smallest validation MSE and was selected for the paired PPO runs. Its numerical advantage over the fitted linear head was small, and PPO results are pending.

### Completed extended match evaluation

The B and H 10K students each completed 10,000 greedy games against three Mortal-S42 opponents, using the same game seeds and balanced seating. The original 1,000 games were retained and 9,000 games were added per student.

| Policy | Mean rank | 95% confidence interval |
| --- | ---: | ---: |
| Knowledge, Miai B 10K | 2.4912 | [2.4693, 2.5130] |
| Knowledge, Miai H 10K | 2.5053 | [2.4838, 2.5260] |
| Paired difference (H − B) | +0.0141 | [−0.0126, +0.0410] |

Intervals use 10,000 nonparametric bootstrap resamples of matched games. Lower rank is better. The paired interval includes zero, so this evaluation does not establish a difference between the students in mean rank. The comparison concerns these two trained checkpoints.

## Ongoing work

A separate actor-critic study starts with the final Miai H Knowledge 10K policy. Following the completed critic comparison, the selected MLP architecture is used in paired four-seat PPO runs that differ in whether the critic has been pretrained. The study will evaluate held-out return prediction, learning stability, fixed basic-skill metrics and greedy match performance. These experiments are underway, and improvement from critic warm-up remains an empirical question.

The Miai weights, derived weights, teacher data and internal training materials are kept in the research environment. The [Miai Model License 1.0](https://github.com/nanomena/mikiri/releases/download/v2612/MODEL-LICENSE.txt) applies to the original and derivative weights.
