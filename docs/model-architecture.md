# Model architecture

[Project overview](../README.md) · [Technical comparison with Mortal](mortal-comparison.md)

MahjongAI encodes the acting player's view once and scores a list of legal actions with a single shared policy head. The same state encoder supports a scalar value head for reinforcement learning. The diagram and initial sections describe the Baseline used in the reported PD2 and PPO experiments.

![Model diagram showing the tile CNN, honor projection, global MLP, and history embeddings feeding a four-layer Transformer, with separate concrete-policy and scalar value outputs.](../figures/concrete-model-architecture.svg)

## State representation

| Input | Shape per decision | Features |
| --- | --- | --- |
| Tile features | 34 base tile types × 19 channels | Own hand counts, discard and meld counts for each seat, red counts for those fields, and dora indicator counts |
| Global features | 17 scalars | Seat-relative scores and riichi status, round wind and number, relative dealer seat, honba and riichi deposits, draw count, and event/context flags |
| Current-hand history | Up to 192 events × 9 fields | Event type, relative actor and target, tile, discard flag, and up to four consumed tiles |

Seats are ordered relative to the acting player. Opponent draw events remain in the history with their tile identities hidden. The encoder only sees the acting player's concealed hand. The feature pipeline exposes normalized score and round information and public tile history.

Tile-channel values are divided by four. A single 1D CNN is applied independently with shared weights to the three nine-rank suits. A pointwise projection from 19 to 128 channels feeds four residual blocks. Each block has two width-3 convolutions, GELU between them, a residual addition, and layer normalization. A separate linear layer projects the seven honor types from 19 to 128 channels. Learned tile identity and token type embeddings are added to the tile tokens.

A two-layer 17 → 128 → 128 MLP with GELU produces the global token. Each history token sums embeddings for its fields, four consumed tiles, event position, and token type. The Transformer input is one global token, 34 tile tokens, then the history. Four pre-normalized encoder layers use width 128, four attention heads, a 512-wide GELU feed-forward sublayer, and dropout 0.1 in training mode. A final layer norm follows the stack. The key-padding mask excludes padded history positions. The policy reads the contextual global and tile tokens, and the critic reads the contextual global token.

## Unified concrete-action policy

The simulator and execution adapter supply the candidate list. Each candidate encodes an action kind, primary tile, relative target seat, discard mode, and four optional consumed-tile slots. Discard mode distinguishes tedashi (an existing hand tile) from tsumogiri (the just-drawn tile), alongside a sentinel for actions without a discard. Candidates preserve regular and red fives and the multiset of consumed tiles. Equivalent native copies share a candidate if their recorded action semantics coincide.

The scorer uses four 128-dimensional vectors per candidate:

1. The contextual global token.
2. The contextual token for the primary tile, or a learned null-tile vector.
3. The sum of contextual tokens for the consumed tiles.
4. An action embedding projected from the concatenation of the kind, primary tile, target, discard mode, and summed consumed-tile embeddings. The projection is 640 → 128 with GELU and layer norm.

The shared scorer is a 512 → 128 → 1 MLP with GELU. Red and regular fives use the same base-tile context and distinct action embedding IDs. It produces a logit for each listed legal action. Batch padding is set to negative infinity before probabilities, sampling, or greedy selection. The rule engine supplies legality upstream. The model's padding mask keeps padded candidates out of the legal-action distribution.

Riichi can be represented as a joint candidate with a specific discard. If the simulator exposes two events, the adapter obtains the legal declaration-discard options and executes the selected discard after declaration. PPO records that selection as one policy decision.

## Actor–critic and parameter count

| Component | Parameters |
| --- | ---: |
| Shared state encoder | 1,255,552 |
| Concrete-action embeddings, null tile, projection, and scorer | 160,385 |
| Linear value head (128 → 1) | 129 |
| **Total** | **1,416,066** |

The imitation model retains the value head with its parameters frozen. It trains 1,415,937 parameters with grouped supervision on the actor's probabilities. The PPO trainer unfreezes the value head and uses it to predict the return under the current policy. Actor and critic update the shared encoder. The policy uses a categorical distribution over legal candidates and PPO's clipped objective on sampled rollouts. This design supports both imitation initialization and independent runs from scratch. The reported scratch runs initialized the actor and encoder randomly and started the critic at zero.

Curriculum learning changes how rollout starting states are sampled. It reuses the same state encoder, concrete action scorer, and PPO value head. The curriculum runs in the report use score-change rewards within the hand. [Imitation learning](imitation-learning.md) · [Curriculum learning](curriculum-learning.md)

## Knowledge-Augmented Model

The Knowledge variant supplies rule-derived features computed from the acting player's hand, public events, and legal actions. These features describe hand progress, available improvement tiles, wait-dependent scores, furiten, and genbutsu. Unseen-tile counts represent tiles the player has yet to observe. They can include tiles in opponents' hands or the dead wall.

| Input or component | Baseline | Knowledge |
| --- | ---: | ---: |
| Tile features | 34 × 19 | 34 × 68 |
| Global features | 17 | 43 |
| Current-hand history | Up to 192 × 9 | Up to 192 × 9 |
| Features per legal candidate | 8 | 819 |
| Shared state encoder parameters | 1,255,552 | 1,271,424 |
| Concrete policy parameters | 160,385 | 264,193 |
| Value head parameters | 129 | 129 |
| **Total parameters** | **1,416,066** | **1,535,746** |

Four bias-free input projections feed the numbered-tile CNN, honor-tile projection, global MLP, and hidden layer of the action scorer. The Transformer remains 128 wide with four layers and four attention heads. The policy scores the same concrete legal candidates and uses the same masking rule. The original value head and training objectives apply to both variants.

Implementation checks covered the consistency of live and replay features, hand scoring, and the use of public information. The paired PD2-1K experiment measures learning curves, compute cost, and match performance across five seeds per variant. [PD2-1K comparison results](knowledge-pd2-results.md)
