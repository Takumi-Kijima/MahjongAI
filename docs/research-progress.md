# MahjongAI research progress

Experiments reported for December 4–12, 2026 · [Project overview](../README.md)

See the [model architecture](model-architecture.md), [Mortal comparison](mortal-comparison.md), [imitation experiments](imitation-learning.md), and [curriculum phase and match tables](curriculum-learning.md).

## Basic Skill Benchmark and reinforcement learning

The plots show pooled pilot scores across saved checkpoints. The untrained policies shared 48.38% greedy accuracy and 31.01% correct-action probability. The plotted standard PPO trajectory starts with its first learned checkpoint at 145,321 decisions. The x-axis counts learner decisions actually made during reinforcement learning. Greedy accuracy is the fraction of positions where the policy's highest-scoring legal action is accepted. Correct-action probability is the mean probability mass assigned to accepted actions.

![Two learning curves showing pooled greedy accuracy and correct-action probability against cumulative learner decisions for standard PPO, win-to-win-and-call with three learning seats, and multi-skill-to-call-focused four-seat self-play.](../figures/basic-skill-benchmark-progress.png)

| Evaluated run | Checkpoint | Greedy accuracy | Correct-action probability |
| --- | ---: | ---: | ---: |
| Standard PPO from scratch | 745 | 71.87% | 63.62% |
| Win-to-win-and-call | 200 → 400 | 75.97% → 86.92% | 59.83% → 75.90% |
| Multi-skill-to-call-focused | 200 → 400 | 87.79% → 81.80% | 82.20% → 77.67% |

Win-to-win-and-call uses three learning seats and a fixed opponent. Multi-skill-to-call-focused trains all four seats in self-play. For each curriculum run, excluding evaluation cases derived from source matches that supplied its training starts preserved the direction of both aggregate changes. The two curriculum runs and standard PPO differ in training conditions and evaluation cadence. These curves describe performance under their respective training protocols. The Advanced Strategic Decision Benchmark remains a research direction, with validated aggregate scores pending.

## Actor–critic diagnostic

In a held-out evaluation for the win-to-win-and-call trajectory, the critic's estimates at update 200 had Pearson correlation 0.325 with immediate settlement scores. At update 400, the correlation was 0.351 while error increased.

| Win-to-win-and-call | Mean absolute error | Root mean squared error | Pearson correlation |
| --- | ---: | ---: | ---: |
| Update 200 | 3,471 points | 4,656 points | 0.325 |
| Update 400 | 5,071 points | 6,385 points | 0.351 |

The critic estimates the current policy's expected return. This comparison measures agreement with immediate settlement scores. Calibration against the policy's returns is a separate question.

## Greedy evaluation against Mortal-S42

One learner played against three Mortal-S42 agents. The learner rotated evenly through the four seats. Comparisons within each group use the same match seeds and seat schedule. Average rank is the learner's mean final placement, where 1 is best. Win and deal-in rates use learner seat-hands. PD2 denotes grouped policy distillation.

| Evaluation group | Learner policy | Matches | Average rank | Average final score | Win rate | Deal-in rate |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Imitation reference | PD2-1K | 1,000 | 2.668 | 22,918.7 | 21.05% | 14.98% |
| Standard RL from scratch | Update 586 | 1,000 | 3.733 | 6,440.4 | 6.50% | 26.54% |
| Standard RL from scratch | Update 745 | 1,000 | 3.673 | 7,452.7 | 6.65% | 25.66% |
| Multi-skill-to-call-focused | Update 200 | 100 | 3.40 | 12,857 | 7.02% | 16.49% |
| Multi-skill-to-call-focused | Update 400 | 100 | 3.44 | 11,937 | 6.80% | 18.56% |

A separate 1,000-game-per-mode evaluation of the larger PD2-10K imitation model measured an average rank of 2.610 with greedy action selection and 3.092 with stochastic selection. Validation top-1 teacher-group agreement was 93.97%. These figures characterize that imitation experiment.

## Greedy self-play and replay inspection

In the multi-skill-to-call-focused trajectory’s paired 100-game self-play evaluations, win rate moved from 12.53% to 14.06%, deal-in rate from 7.43% to 9.23%, and draw rate from 51.09% to 43.77%. Win and deal-in rates use seat-hands and draw rate uses hands. Because all four seats use the same policy in a self-play run, these statistics characterize behavior within that run. The fixed-opponent results above provide the direct comparison against Mortal-S42.

Complete offline replay galleries were verified for self-play and fixed-opponent evaluations. The viewer supports event-by-event inspection from each seat of a finished match.

## Future research: Population-based self-play

**Planned (December 17, 2026); not yet implemented or evaluated.** Shared-policy self-play may produce common strategic weaknesses and limit exposure to diverse opponents. We plan to investigate competitive coevolution, in which independently learning policies discover and respond to each other's weaknesses. The hypothesis is that this interaction may encourage strategic diversity and robustness without explicitly assigning different rewards or play styles to the agents.

Candidate comparisons:

- Single shared-policy self-play (control).
- One learning policy with a pool of historical checkpoints.
- Two independently learning policies.
- Four independently learning policies.
- Multiple learning policies with a pool of historical checkpoints.

Each independent learner would maintain its own actor, critic, and optimizer. Initial policies may be copies of the same imitation-trained checkpoint or different trained policies. Reward definitions should be held constant in the primary comparison. Rollout policies should remain fixed during each collection phase, and each PPO update should use the corresponding learner's own on-policy experience.

Evaluation would include external opponents such as Mortal-S42, cross-play across four-player policy combinations and balanced seats, behavioral diversity, non-transitive strategic relationships, performance against historical policies, and learning stability. Comparisons should account for total learner decisions, per-policy experience, and computational cost. Strategic diversity and improved strength are hypotheses, not established outcomes.

Relevant frameworks include fictitious self-play, policy-space response oracles (PSRO), league training, and competitive coevolution. The broader question is whether population-based training improves learning in multiplayer imperfect-information games. This direction is separate from the current critic-pretraining and curriculum-learning experiments.
