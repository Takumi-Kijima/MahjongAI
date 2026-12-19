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

## Research roadmap: efficient reinforcement learning after distillation

**Updated December 17, 2026.** The main research question is how to improve a compact imitation-trained agent using limited additional experience and computational resources, rather than simply maximizing strength with unrestricted self-play.

### Current experimental status

Status reconciled with the December 18, 2026 experiment reports. For onboarding and artifact availability, see [reproducibility and implementation handoff](reproducibility.md).

- Knowledge PD2-10K is complete: preliminary average rank 2.547 against three Mortal-S42 opponents over 1,000 games. See the [PD2 comparison](knowledge-pd2-results.md) for results and the single-seed limitation.
- The frozen-policy linear and MLP critic comparison is complete; both fitted critics reduced held-out prediction error, and the MLP was chosen for paired PPO runs. The effect of warm-up on PPO remains to be tested. See the [Miai critic comparison](miai-distillation.md).
- Miai B/H integration, 1K and 10K distillation, the 1,000-game evaluations, and the paired 10,000-game student evaluation are complete. The extended match comparison did not establish a mean-rank difference between the two evaluated students. See the [Miai results](miai-distillation.md) for protocols and limitations.
- Miai provides masked policy probabilities, whereas Mortal PD2 uses a teacher distribution constructed from Q-values. Cross-teacher comparisons therefore also differ in the target distribution and potentially the distribution of visited states.

### 1. Critic architecture and warm-up

Compare linear, shallow MLP, raw global-feature, combined contextual/global-feature, and critic-specific Transformer architectures. Reuse held-out, game-disjoint rollouts for initial value prediction comparisons. Compare against simple score/rank/round baselines and report MSE, explained variance, calibration and errors by game stage.

Warm up the critic on returns from a fixed imitation-trained policy without changing its actor or shared encoder. Then compare otherwise identical PPO runs with and without critic warm-up. Improved return prediction alone does not establish improved policy learning.

Investigate centralized training with privileged critics that can access hidden hands and, in separately defined conditions, remaining wall information. Distinguish concealed tile composition from the exact future draw order. Compare scalar and joint four-player value predictions, with a zero-sum constraint only where the reward definition and synchronized targets justify it. Consider action-conditioned Q-critics and VRPO as later comparisons, rather than changing all components simultaneously.

### 2. Auxiliary prediction heads with privileged supervision

Train prediction heads from the actor's observable information and use simulator-only hidden information to generate supervised targets. No hidden hand or wall information should enter the deployed actor or prediction heads at inference time.

| Prediction | Candidate target |
| --- | --- |
| Tile-specific immediate deal-in danger | Legal ron eligibility for each relevant tile and opponent, including red-five variants, furiten and yaku conditions |
| Deal-in loss | Point loss conditional on a legal winning claim, with appropriate settlement rules |
| Opponent tenpai, shanten and waits | Actual opponent hand state |
| Opponent hand composition | Counts or distributions over concealed tiles |
| Live-wall belief | Actual remaining tile counts, with a precise definition of the wall and dead wall |
| Hand win/deal-in probability | Observed eventual hand outcome |
| Expected hand score change | Observed hand settlement / score-change distribution |
| Final placement | Four-class probability distribution; expected rank derived from it |
| Final score | Observed final score or its distribution |

The distinction between immediate ron eligibility and actual claim probability matters: a player may legally pass. The probability of at least one opponent claiming ron should not be computed by assuming independent opponents without validation. Labels should respect the legality and semantics of each hypothetical action, including red tiles and special winning situations.

Use tile tokens for danger and wall predictions, global tokens for state-level predictions, and action representations for action-conditioned outcome predictions. Compare simple linear/MLP heads before introducing a larger decoder. Hidden-state labels are available for many unchosen tile actions, but realized hand outcomes and final ranks are observed only for executed trajectories. Counterfactual outcome predictions need suitable additional rollouts or justified value estimation.

Compare (A) no auxiliary heads, (B) heads trained on detached/frozen actor representations, and (C) heads with gradients into the actor encoder. Cross these with ordinary versus privileged critics when feasible. This separates analysis functionality from representation-learning effects. Keep the RL reward unchanged in the primary comparison. Measure predictive calibration as well as policy strength, learning speed, and supervision-generation cost. Miai's Outcome Decoder is architectural inspiration, not evidence that its own actor is trained with these auxiliary losses.

### 3. Efficient curriculum-based fine-tuning

Start from a strong distilled checkpoint and use skill diagnostics to choose targeted training starts, including advanced strategic decisions where the basic benchmark is already near ceiling. Compare imitation only, ordinary self-play PPO, curriculum RL, and a curriculum/self-play combination, with matched starting policies and rewards. Keep curriculum-development data separate from final benchmark and match evaluation data.

Report actual learner decisions, environment steps, complete games, wall-clock and GPU time, data-generation cost, and inference cost. Account for teacher-data generation separately from incremental RL and do not claim total training savings relative to Miai without its original training budget. Evaluate fixed external opponents, held-out positions and learning stability across seeds. The proposed efficiency benefit is a hypothesis.

### 4. Evolutionary selection and strategic diversity

Extend the population-based self-play plan above with periodic selection: train four independent policies, evaluate them, and replace a poorly performing individual with a copy of a strong individual. Initially keep hyperparameters and rewards fixed, so selection can be distinguished from population-based hyperparameter optimization. Preserve old checkpoints, avoid selecting on noisy short match samples, and specify optimizer-state handling at replacement.

A second variant should preserve strong but behaviorally distinct policies: open-call-oriented, closed-hand-oriented, dama-oriented, offensive, defensive, and balanced styles. Quality-diversity or niche-based selection could retain strong representatives rather than allowing one lineage to dominate the population. Prefer initially using the same competitive reward for all agents rather than rewarding particular actions such as calling. Measure style on both common fixed positions and balanced matches; raw call and deal-in rates depend on opponents and game circumstances.

Compare shared-policy self-play, independent four-policy self-play, periodic replacement, and diversity-preserving selection. Historical-opponent pools and hyperparameter mutations can be separate later ablations. Account for both total experience and per-policy experience, and test generalization against fixed Mortal/Miai opponents and historical policies.

### 5. Rule- and reward-conditioned policies

Explore a single policy conditioned on explicit rule features and a reward vector, rather than separately training a model for every rule set. Candidate inputs include uma, oka, starting/return points, raw-score and rank reward weights, red-five counts, nagashi mangan, individual abortive-draw rules, multiple-ron handling, scoring conventions, continuation and termination rules.

First vary the reward definition while keeping the environment dynamics fixed. Then extend to actual rule changes only when the simulator, legal-action generation, scoring and knowledge features correctly implement them. Compare specialized policies, a shared conditioned policy, held-out rule/reward combinations and limited fine-tuning. Distinguish interpolation over reward weights from generalization to unseen game mechanics.

### Suggested execution order

1. Use the [completed Miai evaluations and distillation results](miai-distillation.md) as the starting reference for subsequent fine-tuning studies.
2. Build on the completed frozen-policy critic architecture comparison and evaluate ordinary PPO fine-tuning against the warm-up ablation.
3. Test privileged supervision and auxiliary prediction heads, and curriculum fine-tuning as separately controlled improvements.
4. Explore independent-policy populations, evolutionary replacement and quality-diversity.
5. Explore conditional rules and reward generalization.

This ordering is provisional. All proposed methods remain unvalidated unless explicitly identified as completed above. Pilot experiments may use one seed; substantive claims require multiple independent training seeds, uncertainty estimates and controlled comparisons. The project can use a common compact agent as an experimental platform while keeping benchmark, sample-efficiency and strategic-diversity research questions distinct.
