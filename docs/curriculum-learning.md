# Curriculum learning

[Project overview](../README.md) · [Pooled learning curves and other results](research-progress.md)

The two complete pilot trajectories study different training experiences. Both start the learner from scratch, use the same concrete actor–critic architecture, and continue from their own Update 200 model and optimizer. Episodes end at settlement of the starting hand and use score changes as rewards. The policies learn from their own rollout decisions and returns.

- **Win-to-win-and-call · three learning seats (Curriculum A).** The initial phase focuses on winning decisions. Its continuation includes both winning decisions and beneficial calls. Three seats use the learning policy, and one seat uses a fixed PD2-1K opponent.
- **Multi-skill-to-call-focused · four-seat self-play (Curriculum B).** The initial phase covers multiple basic skills. The continuation emphasizes calls. The policy learns in all four seats, and the continuation increases the optimizer's learning rate.

## Training phases and benchmark results

| Trajectory | Start → end checkpoint | Main training focus | Learning seats | Learning rate | Added learner decisions | Cumulative learner decisions | End greedy accuracy | End correct-action probability |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Win-to-win-and-call | Fresh (0) → 200 | Winning decisions | 3 + fixed opponent | 3 × 10⁻⁵ | 20,118 | 20,118 | 75.97% | 59.83% |
| Win-to-win-and-call | Own 200 → 400 | Winning and beneficial calling decisions | 3 + fixed opponent | 3 × 10⁻⁵ | 156,256 | 176,374 | 86.92% | 75.90% |
| Multi-skill-to-call-focused | Fresh (0) → 200 | Multiple basic skills | 4, self-play | 3 × 10⁻⁵ | 326,745 | 326,745 | 87.79% | 82.20% |
| Multi-skill-to-call-focused | Own 200 → 400 | Call-focused practice | 4, self-play | 1 × 10⁻⁴ | 372,618 | 699,363 | 81.80% | 77.67% |

Both untrained checkpoints scored 48.38% greedy accuracy and 31.01% correct-action probability on the fixed, provisional Basic Skill Benchmark. The figures use learner decisions, excluding decisions taken by the fixed opponent. The win-to-win-and-call continuation improved both pooled benchmark metrics. The multi-skill-to-call-focused continuation lowered both. Within each trajectory, checks excluding benchmark cases from the same source matches as training starts showed the same direction. [Learning curves](research-progress.md#basic-skill-benchmark-and-reinforcement-learning)

## Match evaluation

Each reported checkpoint and setting uses 100 full matches. Self-play evaluates the same greedy policy in all four seats. In each Mortal-S42 evaluation, one greedy learner rotates through the four seats against three greedy Mortal-S42 opponents. The Update 200 and 400 match comparisons for the four-seat trajectory use matched seeds. The self-play rates use all four seats, while the fixed-opponent rates below use the learner seat. Draw rates use hands.

| Trajectory and checkpoint | Evaluation | Average learner rank | Average learner final score | Win rate | Deal-in rate | Draw rate |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Win-to-win-and-call 400 | Greedy self-play | — | — | 14.21% | 8.36% | 44.84% |
| Multi-skill-to-call-focused 200 | Greedy self-play | — | — | 12.53% | 7.43% | 51.09% |
| Multi-skill-to-call-focused 400 | Greedy self-play | — | — | 14.06% | 9.23% | 43.77% |
| Multi-skill-to-call-focused 200 | Greedy vs. three Mortal-S42 | 3.40 | 12,857 | 7.02% | 16.49% | 18.44% |
| Multi-skill-to-call-focused 400 | Greedy vs. three Mortal-S42 | 3.44 | 11,937 | 6.80% | 18.56% | 17.44% |

A matched Update 200-to-400 Mortal-S42 comparison is available for the four-seat trajectory. Its later checkpoint finished slightly worse on average and dealt in more often in those matches. The self-play results describe play patterns among copies of one policy. Strength comparisons use the external opponent.

The two trajectories differ in starting-state distribution, the presence of a fixed opponent, learner exposure, and the continuation learning rate. They also differ from standard PPO in episode scope and rewards. Their curves are descriptive. A matched experiment would be needed to isolate the contribution of curriculum design.
