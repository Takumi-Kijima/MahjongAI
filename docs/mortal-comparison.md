# Technical design and comparison with Mortal

[Project overview](../README.md) · [MahjongAI model architecture](model-architecture.md)

The Mortal reference is Equim-chan/Mortal commit [`0cff2b52982be5b1163aa9a62fb01f03ce91e0d2`](https://github.com/Equim-chan/Mortal/commit/0cff2b52982be5b1163aa9a62fb01f03ce91e0d2), with the version-4 observation and inference path used by the Mortal-S42 runtime. This comparison describes the public runtime and trainer at that revision. Match statistics refer to the specific Mortal-S42 opponent used in MahjongAI's evaluations.

![Action representation comparison. Mortal masks a fixed action vector and decodes the selected label. MahjongAI constructs legal concrete candidates and scores each candidate with a shared head.](../figures/action-representation-comparison.svg)

## Action representations

| Decision | Mortal v4 | MahjongAI |
| --- | --- | --- |
| Policy interface | A 46-slot Q-value vector with a state-dependent legal mask. Native rules and the decoder map labels to actions. | A variable-length list of concrete legal candidates. A shared scorer evaluates every candidate on that list. |
| Discard mode | The label identifies the tile. If it matches the player's most recent draw, the decoder marks the discard as tsumogiri. | Tedashi and tsumogiri are separate candidates when both are legal, even for the same tile label. |
| Red tiles | Red fives already have distinct discard labels. Chi and pon decoding can prefer consuming a red five when the corresponding pattern and held tiles permit it. | Primary and consumed tile embeddings distinguish red and regular fives. Distinct legal consumed-tile multisets receive distinct scores. |
| Meld combinations | Three chi orientations and one pon label. Kan uses a decision label and can issue a separate tile-selection query. | The candidate contains the call type, offered tile, relative target, and consumed-tile multiset. The same scorer handles chi, pon, and all three kan kinds. |
| Riichi | A declaration label follows the ordinary decision path. A subsequent masked decision selects a legal discard after declaration. | A joint candidate specifies declaration and its discard together. The adapter handles the simulator's event sequence. |

Both models use a unified neural interface for the primary decision. Mortal uses fixed slots across action kinds, and MahjongAI shares one scorer across variable candidates. [Mortal action space](https://github.com/Equim-chan/Mortal/blob/0cff2b52982be5b1163aa9a62fb01f03ce91e0d2/libriichi/src/consts.rs#L5-L30) · [Legal observation masks](https://github.com/Equim-chan/Mortal/blob/0cff2b52982be5b1163aa9a62fb01f03ce91e0d2/libriichi/src/state/obs_repr.rs#L478-L551) · [Action decoding and kan selection](https://github.com/Equim-chan/Mortal/blob/0cff2b52982be5b1163aa9a62fb01f03ce91e0d2/libriichi/src/agent/mortal.rs#L244-L269) · [Discard and call decoding](https://github.com/Equim-chan/Mortal/blob/0cff2b52982be5b1163aa9a62fb01f03ce91e0d2/libriichi/src/agent/mortal.rs#L338-L507)

## Examples

These are constructed examples. In tile notation, **m** denotes characters, **p** circles, **s** bamboo, and **red** marks a red five.

- **Same-tile discards and riichi.** Hold `123456m 789p 5578s` and draw a regular `5s`. Discarding the drawn `5s` and discarding a held `5s` leave the same tile types but send different public discard-mode information. Mortal has one label for a regular `5s`, which its decoder emits as tsumogiri in this position. MahjongAI can score either event. When riichi is available, discarding `5s` leaves a `6s`/`9s` wait, while discarding `7s` leaves a single `8s` wait. Mortal can select a wait at its second decision. MahjongAI assigns separate scores to the joint declaration-and-discard candidates at the first decision.
- **Chi with a regular or red five.** The player to the left discards `4m`, and your hand has a regular `5m`, a red `5m`, and `6m`. Calling `456m` with either five produces the same chi orientation. Mortal's decoder consumes the available red five for this label. MahjongAI can score consuming the regular five and keeping the red in hand, or consuming the red five and exposing it in the meld.
- **Pon with a regular or red five.** Another player discards a regular `5m` and you hold two regular `5m` and a red `5m`. Both consuming two regular fives and consuming one of each produce a legal pon. Mortal decodes its pon label with the red five in this case. MahjongAI can assign separate scores to the two variants.

The concrete policy can represent preferences between these variants. Grouped imitation only constrains probability mass at the resolution of the teacher labels. PPO can reinforce a variant through its own sampled outcomes. The examples specify available decisions without asserting which choice plays better.

## Network and learning method

Mortal v4 uses a residual 1D convolutional encoder with channel attention over tile-aligned observation planes. The evaluated Mortal-S42 runtime uses 1,012 observation channels across 34 tile types and a 40-block ResNet with 192 convolution channels. Its masked dueling Q-head combines a scalar baseline and slot-specific advantages centered over legal slots. The public trainer fits discounted Monte Carlo targets with a squared Q-value loss, uses a conservative Q-learning term in offline mode, and includes an auxiliary next-rank loss. [Mortal model](https://github.com/Equim-chan/Mortal/blob/0cff2b52982be5b1163aa9a62fb01f03ce91e0d2/mortal/model.py#L12-L158) · [Dueling Q-head](https://github.com/Equim-chan/Mortal/blob/0cff2b52982be5b1163aa9a62fb01f03ce91e0d2/mortal/model.py#L197-L231) · [Public training objective](https://github.com/Equim-chan/Mortal/blob/0cff2b52982be5b1163aa9a62fb01f03ce91e0d2/mortal/train.py#L215-L247)

MahjongAI combines a suit CNN with a Transformer over tile, global, and event-history tokens. Its actor produces categorical policy logits and its critic predicts the current policy's return from the shared global representation. It supports grouped imitation and on-policy PPO. Mortal's dueling scalar is part of its Q-function and serves a different role from MahjongAI's PPO critic.

## Design trade-offs

| Dimension | Implication of the representation |
| --- | --- |
| Expressiveness | A broader set of policy-selected variants represents discard-mode signals, red-tile exposure, and joint choices directly. A fixed vocabulary can delegate variants to consistent game-aware decoding. |
| Compute | A fixed-width Q-head has a predictable output shape and supports dense batching. A concrete scorer reuses one state encoding, with additional work and padding that depend on the candidate count. Reconstructing conditional choices adds simulator work. An end-to-end comparison would also need to measure the encoders and simulation. |
| Learning from limited data | Pooling variants under fixed labels shares observations and reduces the number of alternatives the learner must distinguish. Concrete scoring shares parameters across candidates and permits separate feedback on variants. Grouped supervision leaves some within-group choices unresolved, and RL needs experience to distinguish them. Relative sample efficiency has yet to be measured under matched conditions. |
| Implementation | A fixed vocabulary gives the network a stable interface and puts some decisions in the decoder. Concrete scoring needs candidate enumeration, semantic deduplication, batching, and careful execution of joint decisions. Both designs rely on a correct rules engine. |
