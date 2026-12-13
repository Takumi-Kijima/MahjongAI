# Imitation learning

[Project overview](../README.md) · [Model architecture](model-architecture.md)

PD2 distills the Mortal-S42 teacher into MahjongAI's concrete policy. The teacher's Q-values are converted to a probability distribution over legal labels with a softmax at temperature 2. A teacher label can correspond to several legal concrete actions. The student sums probability across each matching group and minimizes KL divergence from the teacher distribution to the grouped student distribution. For riichi, the target combines the declaration probability with the teacher's conditional discard probabilities. An available conditional kan choice is handled the same way. This supplies a target for each resolvable group and leaves the allocation within that group free.

PD2-1K and PD2-10K both trained for five epochs from random initialization, using the same architecture and validation set. One match is one hanchan. Aggregate counts describe the sizes of the splits.

## Training and validation

| Model | Training matches | Training decisions | Training decisions eligible per epoch | Validation matches | Validation decisions | Validation decisions with multiple teacher groups |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| PD2-1K | 1,000 | 619,906 | 591,130 | 128 | 81,791 | 78,046 |
| PD2-10K | 10,000 | 6,230,230 | 5,937,442 | 128 | 81,791 | 78,046 |

Training updates use decisions with more than one teacher group. Checkpoint selection minimizes grouped validation KL on that subset. Both reported checkpoints are from epoch 5. The table and plotted validation curves use the full validation set.

| Model | Training top-1 | Training KL | Validation KL | Validation group top-1 | Validation concrete argmax mapped to a teacher group |
| --- | --- | ---: | ---: | ---: | ---: |
| PD2-1K | Unlogged | 0.063888 | 0.062199 | 87.17% | 87.10% |
| PD2-10K | Unlogged | 0.019806 | 0.015153 | 93.97% | 93.94% |

Training KL is the eligible-minibatch mean recorded during optimization in epoch 5. Validation KL is evaluated after the epoch with frozen weights. Group top-1 first sums the student's concrete probabilities by teacher group, then compares the highest-mass group with the teacher's top group. The concrete argmax metric selects a concrete action first, then maps it to a teacher group. The training logs record KL and validation accuracy. Training top-1 values are unavailable in the logged runs.

![PD2-1K and PD2-10K learning curves for full-validation group agreement and grouped KL. Training KL is plotted on its optimization subset.](../figures/pd2-imitation-learning-curves.png)

Epoch 0 shows validation at initialization. The PD2-10K run also evaluated initial training KL on its eligible subset. Later training points summarize minibatches as the weights change within each epoch.

## Greedy and stochastic matches against Mortal-S42

Each row summarizes 1,000 games with one student and three Mortal-S42 opponents under the same rules, match seeds, and balanced student-seat schedule. Greedy selection takes the highest-scoring concrete action. Stochastic selection samples the student probabilities at evaluation temperature 1.0. The opponent setting is shared across the evaluations. Rank counts use games. Win and deal-in rates use student seat-hands.

| Student | Selection | Average rank | 1st | 2nd | 3rd | 4th | Average final score | Win rate | Deal-in rate |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| PD2-1K | Greedy | 2.668 | 204 | 231 | 258 | 307 | 22,918.7 | 21.05% | 14.98% |
| PD2-1K | Stochastic | 3.311 | 58 | 133 | 249 | 560 | 13,332.7 | 10.29% | 17.84% |
| PD2-10K | Greedy | 2.610 | 214 | 256 | 236 | 294 | 23,494.3 | 20.38% | 13.49% |
| PD2-10K | Stochastic | 3.092 | 88 | 180 | 284 | 448 | 16,482.5 | 12.54% | 14.71% |

PD2-10K had higher validation agreement and a better mean rank in both selection modes in these runs. Its greedy win rate was lower than PD2-1K's, alongside a lower deal-in rate. Imitation accuracy measures agreement with teacher preferences on logged decisions. Match outcomes measure performance after the student takes its own sequence of actions. [Reinforcement learning and aggregate results](research-progress.md)
