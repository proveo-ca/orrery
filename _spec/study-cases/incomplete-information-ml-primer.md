# Machine learning for incomplete-information games

*Abstract:* An engine-first primer on building, training, evaluating, and deploying a learned
opponent for a game with simultaneous planning and incomplete information.
*URL:* [OpenSpiel](https://arxiv.org/abs/1908.09453), [Expert Iteration](https://arxiv.org/abs/1705.08439),
[Statistical reporting in deep reinforcement learning](https://arxiv.org/abs/2108.13264).

Expected background is state machines and basic probability. Work through the sections to define a
valid observation and action contract, choose a training objective, and test a frozen policy against
an actual comparator. The StarChess worked case reports measured results from two planner changes.

## Start with the game engine

At the beginning of each decision window, freeze one authoritative parent state. Derive each
player's observation from that parent and their authorized history. For example, each player in a
fogged grid game sees their own resources and currently visible cells. A remembered sighting has a
last-seen time. Keep known-empty cells, unknown cells, and remembered sightings distinct.

```text
turn-open parent + each player's authorized history
    → separate observations → separate proposed queues
    → atomic admission and debit → joint settlement
    → authoritative outcome and replay events
```

Validate each proposed queue against the engine rules and the complete resource vector. Stage
actions and debits before publishing them. A failed check rejects the whole queue and leaves the
ledger intact. Where players have separate budgets, validate them independently from the common
parent. The engine then merges admitted queues in a defined order, assigns event identifiers, and
resolves their interaction. A legal intent can still fail to take effect during settlement. A
player's plan and its resource debit become observable only through the game's disclosure rules.
[Execution contract](auditable-policy-learning.md#execution-contract-a-policy-proposes-the-host-authorizes)

Replay the actual ordered events from a known parent. Match recorded inputs to decision windows,
including explicit empty queues. The engine may emit several events within one turn without
opening another planning window. Validate the outcome and final turn after decoding. A game-rule
turn limit can produce a terminal outcome. An importer that exceeds a record-size bound should
report an import failure before writing an incomplete game. Count settled turns separately from
frames, including in Review. A separate training importer may retain validated prefix examples
when rules drift prevents replay of a whole game. Record the divergence and distinguish the label
from a verified terminal outcome. Test a decisive finish at the import boundary and a record above it.

### Test the information available to planning

Fix the observation history and random stream, then vary hidden units, resources, the opposing
queue, and any future replay data. Require the same memory, candidates, ordering, features,
scores, legality masks, and decision. Include a visible change as a positive control. A policy
that receives an allowlisted view can still infer private facts from an authoritative candidate
filter or rejection detail. Keep model-facing eligibility and diagnostic feedback within the
recipient's knowledge. Check actual legality at admission.
[Information boundary](auditable-policy-learning.md#information-boundary-unknown-is-not-false)

## Build a baseline and bound its search

Start with a deterministic heuristic baseline. List the intents and combinations that the
candidate generator can produce. A ranker can learn to prefer a promotion plan only if that plan
appears in the candidate set and the supplied features can distinguish it. Measure coverage of
important plan families, the effects of each quota, duplicate keys, and work before pruning.
[Candidate quotas and feature scope](auditable-policy-learning-decisions.md#2-candidate-quotas-coverage-policy-and-work-accounting)

A staged search scores inexpensive candidate groups, keeps a bounded shortlist, and spends more
time on their plausible replies. Pin tie-breaking and compare with an exhaustive small fixture to
see which plans pruning loses. A factored policy can propose action components when enumeration
becomes expensive. It still needs a way to build and validate complete queues. A learned leaf value
can replace the hand-weighted evaluator while the rest of the search stays fixed.

Simultaneous search considers joint actions and player-specific information. A bounded search can
sample hidden states conditional on authorized evidence and average scores across plausible
replies. Keep the simulated opponent within its own observation. Examine the selected action across
samples. A policy that chooses a different first action for each hidden state would require knowing
which state is real. The same issue can arise at later choices even if the first action is shared.
Use an information-set method when this materially affects the policy. Compare approximation
quality at the same planning budget.
[OpenSpiel](https://arxiv.org/abs/1908.09453)

An external engine built for a different game can serve as a scoring adapter. Define how each
candidate projects into its input format, whose perspective the score uses, and when the projection
must decline. A sequential engine may need a synthetic side to move and may reject positions
admitted by the source game. Record projection refusals and evaluation coverage. Keep the
source game's settlement and outcome authoritative. An evaluator native to the source observation
can represent private-information beliefs and economy or resource rules explicitly.

### A shortcut under fog

You have one move. The **detour** earns 1 point. The **shortcut** earns 3 points if clear and
loses 1 point if guarded. Both actions are available from the observation. You hear an alarm or
silence before choosing. The engine knows whether there is a guard.

Imagine eight equally likely cases before hearing the clue. Each card represents one case.

| Clue | Cases consistent with the clue | Chance of a guard |
| --- | --- | --- |
| Silence | 🟦 guard · ⬜ clear · ⬜ clear · ⬜ clear | $1/4$ |
| Alarm | 🟦 guard · 🟦 guard · 🟦 guard · ⬜ clear | $3/4$ |

Let $p$ be the chance of a guard after the clue. The shortcut's expected return is
$3(1-p)-p = 3-4p$. Silence gives it 2 expected points, so take the shortcut. An alarm lowers
it to 0, so take the detour. The lines cross at $p=1/2$, where the two plans score 1 point each.

![The shortcut's expected return falls from 3 to −1 and crosses the detour at a 50% chance of a guard](6-post-training/shortcut-expectation.svg)
[Chart source](6-post-training/shortcut-expectation.vega.json)

Hold the clue fixed and flip the hidden guard. The planner should return the same ranking.
The actual reward can change at settlement. An authorized clue can change the ranking.

## Match the learning method to the objective

| Method | Training signal and decision | Evidence to check |
| --- | --- | --- |
| Imitation | Learn a fixed teacher's or human cohort's move distribution. Use when agreement with that behavior is the goal. | Held-out agreement by cohort and observation type. For strength claims, play the resulting policy. [Maia](https://arxiv.org/abs/2006.01855) |
| Search distillation | Fit a fast proposer to a bounded search's preferred candidates or distribution. Collect states reached by the learner when the teacher's trajectories give poor coverage. | Candidate recall, agreement with the search, and head-to-head strength and latency under the deployment clock. [Expert Iteration](https://arxiv.org/abs/1705.08439) · [DAgger](https://arxiv.org/abs/1011.0686) |
| Outcome value | Predict terminal return from authorized features at a leaf. Freeze the policy while testing a new value fit. | Hold out entire games and openings. Check predictive loss and test actual plan selection with and without the new leaf. [AlphaZero](https://arxiv.org/abs/1712.01815) |
| Self-play | Generate new experience against the same policy or a pool of frozen versions and baselines. Select outcomes, search targets, or rewards as the update signal. | Diverse games, actual parameter updates, and fresh comparisons against frozen external baselines. [AlphaZero](https://arxiv.org/abs/1712.01815) |
| Reinforcement learning from human feedback | Collect human ratings or comparisons of plans or trajectories. Use the inferred reward or feedback in a reinforcement-learning update. | Show the judgments, the reward or update that uses them, retained checks for game strength, and held-out tests for the preference objective. [Deep reinforcement learning from human preferences](https://arxiv.org/abs/1706.03741) |

Follow the training decision tree from the engine and candidate checks to the evidence you can
train on. Search records, game results, move demonstrations, and human comparisons supply
different labels.

![Training decision tree from engine and candidate checks to imitation, preference learning, or strength experiments](6-post-training/policy-training-choice.svg)
[PlantUML activity source](6-post-training/policy-training-choice.puml)

Anchor the first trial to a shipped heuristic. Qualify a bounded search before paying to train a
surrogate. Then test the proposer and value changes separately. In a three-way ladder, play each
challenger against the baseline and against the other challenger. A surrogate can improve on the
baseline and still lose to its search teacher. Use the observed strength and latency to select
which version to ship. Keep the last qualified artifact if a follow-up misses its predeclared gate.

Self-play supplies experience once the engine, observations, and opponents produce useful
trajectories. Split by opening family or starting configuration and keep separate seeds for
environment, opponent, and policy randomness. Ensure the dataset contains more than repeat runs
of the same opening. Run a small learning curve before scaling to detect saturation or
regression. Record the reward, perspective, and target. Terminal win, draw, and loss can train a
value head. Shaping with material or resources changes the objective and warrants its own ablation.
Training can read terminal outcomes as labels. Runtime inference reads authorized features from the
decision window. [Statistical reporting in deep reinforcement learning](https://arxiv.org/abs/2108.13264)

A human play trial can assess the experience of a qualified opponent and gather candidate training
examples. Maia's published objective is predicting human chess moves at different ratings.
Imitation, terminal-outcome training, and preference optimization answer different questions.
Use method names for the actual update that produced the released weights. [Maia](https://arxiv.org/abs/2006.01855) ·
[Deep reinforcement learning from human preferences](https://arxiv.org/abs/1706.03741)

### One weight changes the decision

Use $x=+1$ for silence and $x=-1$ for alarm. A one-weight ranker predicts the shortcut's
advantage over the detour as $wx$. It takes the shortcut when that margin is positive.
Use the expected advantage from the previous example as the teacher's label.

For silence the label is $+1$. Start at $w=-1$, so the prediction is $-1$ and the ranker
chooses the detour. The squared loss divided by two is $(wx-1)^2/2=2$. At $x=+1$ the
loss slope in $w$ is $w-1=-2$. With a step size of $3/4$, subtract the slope times the step
size to get $w'=-1-(3/4)(-2)=+1/2$.

| Weight | Predicted margin in silence | Predicted margin under alarm |
| --- | --- | --- |
| $-1$ | $-1$ → detour | $+1$ → shortcut |
| $+1/2$ | $+1/2$ → shortcut | $-1/2$ → detour |

The update changes the choice in both contexts. Try adding the same observation score to both
plans. Their score difference stays fixed. To reverse the order of these two plans, the
observation must affect their scores differently.
[Gradient descent lesson](https://www.3blue1brown.com/lessons/gradient-descent)

## Qualify the frozen opponent

Reserve a held-out panel of distinct openings and initial resource configurations. Play each
opening twice with colors exchanged. Separate warm-up games from rated games. Predeclare the
schedule, comparable clocks, eligibility criteria, decision threshold, and treatment of draws.
One illustrative superiority gate requires every pair to complete with zero disallowed fallbacks
and the lower bound of the paired Elo interval to exceed zero. Use a fresh panel for confirmation
after tuning a model, adapter, or clock. [Fishtest FAQ](https://github.com/official-stockfish/fishtest/wiki/Fishtest-FAQ) ·
[Statistical reporting in deep reinforcement learning](https://arxiv.org/abs/2108.13264)

Account for every scheduled game with an authoritative win, draw, loss, or a distinct incomplete or
ineligible status. For a complete eligible head-to-head panel, score wins as one, draws as one
half, and losses as zero. With mean score $s$, the logistic Elo estimate is
$400\log_{10}(s/(1-s))$ for $0<s<1$. Resample opening pairs as units for an interval
when pairs are independently sampled. A raw resample can land at 0 or 1, especially for all-loss
or all-win panels. Predeclare how the interval handles endpoint scores. Defer promotion when
the method cannot supply a valid lower bound. Adjust for multiple comparisons when one experiment
tests several superiority claims.
Keep pair counts, relative score, and planning latency together. The estimate applies to the
entrants, opening distribution, and budget under test. [Fishtest FAQ](https://github.com/official-stockfish/fishtest/wiki/Fishtest-FAQ) ·
[Statistical reporting in deep reinforcement learning](https://arxiv.org/abs/2108.13264)

Give each planner the same elapsed time budget from observation through candidate generation,
feature encoding, search, runtime or process I/O, and final choice. Track complete decision latency
and any separately measured startup. Predeclare minimum comparator exposure. For an engine feed,
an example criterion requires each pair to include a turn where the real engine's scores for two
distinct valid projections contribute to ranking. Measure how often this occurs across all turns.
Apply the exposure rule to the scheduled panel. If it fails, report the panel and withhold the
strength claim so the comparison cannot depend on a selected subset of exposed openings.
Count replies that arrive too late, projection failures, adapter failures, and fallback uses.
Reject stale responses before they can reach another turn. A product can use heuristic fallback for
playability. Track that route separately when attributing strength to the learned policy.

Freeze the rules, observation and feature order, candidate generator and tie-breaking, model
bytes, training data identity, recipe, runtime, comparator executable and options, and the
evaluation protocol. Keep expected trial IDs, timings, eligibility decisions, outcome, and
replay identity together. Export wins, draws, and losses from the actual executions. Validate
replay decoding against the settled game. Digests establish byte identity against known inputs.
Reproduction also requires access to those inputs, and independent execution tests the result.
[W3C PROV](https://www.w3.org/TR/prov-overview/) ·
[Reproducibility and provenance](auditable-policy-learning.md#reproducibility-and-provenance-freeze-more-than-a-seed)

### Two openings, four games

Suppose the incumbent and challenger finish these games. Each row uses one held-out opening and
the results are from the challenger's perspective.

| Opening | Challenger in first seat | Challenger in second seat | Score |
| --- | --- | --- | --- |
| A | Win | Loss | $1+0=1$ |
| B | Win | Draw | $1+1/2=1.5$ |

The challenger scores $2.5/4=62.5\%$, or about $+89$ Elo before uncertainty. For a
hand-check of pair resampling, draw two rows with replacement. Drawing A twice gives a 50%
score. Drawing B twice gives 75%. The four-game fixture checks arithmetic.
Promotion uses the predeclared sample size and confidence interval.

If the second game on B times out, B is an incomplete pair. A gate that requires all pairs
to finish keeps the incumbent. Follow the same gates for any eligibility or exposure failure.

![Promotion decision tree checks panel eligibility, the point estimate, and the confidence lower bound](6-post-training/paired-policy-promotion.svg)
[PlantUML activity source](6-post-training/paired-policy-promotion.puml)

## Worked case with two StarChess reinforcements

StarChess admits both players' queues from the same planning window and resolves them together.
Before-move gas actions (`B`) can deploy a blocker or advance a Marine. Classical actions (`C`)
resolve attacks and movement. After-move gas actions (`F`) can use the resulting position.
The engine applies Command Center checks at turn-open and decides the outcome. Each player
receives its own fog-filtered view of the events. The planner retains a legally witnessed
sighting after the unit leaves view and uses it to estimate possible locations.
[Turn resolution](https://github.com/proveo-ca/chess-coach/blob/84369c126ec74d72600ae967a2811d087b3b77ef/packages/starchess-core/src/resolve/submit-turn.ts) ·
[Observation history](https://github.com/proveo-ca/chess-coach/blob/84369c126ec74d72600ae967a2811d087b3b77ef/packages/starchess-ml/src/observation-history.ts)

### Reinforcement 1 applies tutorial tactics

Human play exposed missed tutorial decisions. The combined profile avoids visible hostile mines,
offers a gas step followed by a capture when a Marine can remove a threat to its Command Center,
and values a Hoverbike mine on a plausible Tank approach. In the one-hit-point defense fixture,
the useful gas action takes a higher-value Hoverbike and preserves the last hit point. The
fixtures grade the settled result and check that hidden-mine variants give the same plan.
[Tutorial fixture tests](https://github.com/proveo-ca/chess-coach/blob/798b115803c610b77e0edade3a2c8bf4cfd4a52b/tooling/ml/series/tutorial-curriculum.test.ts) ·
[Hidden-mine test](https://github.com/proveo-ca/chess-coach/blob/798b115803c610b77e0edade3a2c8bf4cfd4a52b/packages/starchess-ml/tests/planning-profiles.test.ts)

### Reinforcement 2 defends a remembered promotion route

A Marine briefly appeared on `g6` during resolution and disappeared into fog on `g7`. The
next planning input carried `g7` as its possible location. The defending side had two minerals
and one gas. A one-mineral Marine deployed on `f8` could shield the Command Center on `e8` from
the promoted BattleShip on `g8`. The ordinary proposals omitted that legal back-rank deploy.
The existing search preferred the shield when given the option.

The second profile adds the affordable shield and a mine-and-hop option for a Hoverbike
already on the runner's route. One fixture stages the bike on `g7`. It drops a mine and hops
away, and the Marine's following advance triggers the mine before it can promote. The search
compares holding and advancing through the same following turn-open. Chromium also verifies
that the live worker deploys the shield and preserves the Command Center's hit points.
[Promotion defense tests](https://github.com/proveo-ca/chess-coach/blob/84369c126ec74d72600ae967a2811d087b3b77ef/packages/starchess-ml/tests/promotion-defense.test.ts) ·
[Browser test](https://github.com/proveo-ca/chess-coach/blob/84369c126ec74d72600ae967a2811d087b3b77ef/apps/e2e/tests/starchess/starchess-ml-opponent.spec.ts)

### Paired Elo results

Both trials used the same frozen Float64 weights. The planner changed which actions it offered
and how it evaluated their consequences. The headless ladder played each fresh opening twice
with swapped colors and gave each planner 500 ms per decision after constructing its recipient
observation. It resampled whole opening pairs for the 95% interval. All declared games finished
without fallback. The gate required a point estimate of at least +25 Elo and a lower bound above
zero. [Ladder implementation](https://github.com/proveo-ca/chess-coach/blob/84369c126ec74d72600ae967a2811d087b3b77ef/tooling/ml/series/tutorial-ladder.ts)

| Challenger | Incumbent | Opening pairs | Wins–draws–losses | Elo estimate | Paired 95% interval |
| --- | --- | --- | --- | --- | --- |
| Combined tutorial tactics | Historical frozen planner | 505 | 597–40–373 | +78.3 | +59.4 to +98.5 |
| Promotion defense | Combined tutorial tactics | 215 | 213–25–192 | +17.0 | −1.6 to +35.6 |

The combined tutorial profile cleared the gate. Promotion defense had a positive point
estimate and an inconclusive paired interval. The Executor explicitly enabled the measured
promotion-defense profile for human play. Single Player and Arena use that profile with the
same frozen checkpoint. [Qualification and release record](https://github.com/proveo-ca/chess-coach/blob/84369c126ec74d72600ae967a2811d087b3b77ef/_spec/ml-tutorial-curriculum.puml)

## Deploy the same planner

| Option | Use and release condition |
| --- | --- |
| CPU worker | Run a compact numeric scorer off the UI thread. Check fixed-input parity, memory and startup cost, and live decision latency. [HTML Workers](https://html.spec.whatwg.org/multipage/workers.html) |
| Custom WebGPU | Compile the numeric scoring path as a shader where batching or matrix operations justify device overhead. WGSL offers `f32` and optional `f16`. Porting a Float64 artifact needs a precision choice and validation of scores, tie behavior, and selected queues. [WGSL](https://www.w3.org/TR/WGSL/) |
| WebLLM | Use the WebLLM runtime when the model has a compatible compiled graph, parameters, and inference interface. For a custom numeric planner, qualify the required model integration and prove it uses the intended weights in live play. [WebLLM](https://github.com/mlc-ai/web-llm) |

A worker isolates scheduling and can run either CPU or GPU code. Bind each request and response to
the match and decision window. On resume, reconstruct authorized memory and re-plan from the
current turn parent. Exercise expired plans, early submission, worker failure, and restoration
from a saved match. A saved opponent label should identify the configured policy. Per-turn
provenance should show which planner actually selected the queue.
[HTML Workers](https://html.spec.whatwg.org/multipage/workers.html)

Verify GPU paths at three boundaries. At build time, capture the model and binary or shader
artifact, backend target, and numeric format. On the execution host, verify the actual driver and
device exposed to the runtime, including container GPU access or browser adapter capabilities as
applicable. In a real game context, run known inputs, verify the intended artifact and backend
actually execute, compare decisions against a reference, and check latency and fallback. Start the
browser check from the endpoint and profile used for play. A development server listening on a port
establishes reachability within that environment. A WebGPU adapter or container device listing
establishes availability. Actual inference and selected queues supply the execution evidence.
[WebLLM](https://github.com/mlc-ai/web-llm) · [CUDA compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/index.html) ·
[Docker GPU access](https://docs.docker.com/engine/containers/resource_constraints/)

## Exercises and assurance limits

| Exercise | Expected evidence |
| --- | --- |
| Change a concealed piece and the unseen opponent queue while keeping authorized history fixed. | Decision traces agree. A visible change affects the intended feature or candidate. |
| Make the final action in a queued plan exceed one resource balance. | Rejection preserves the previous queue and every balance. Both players planned from the same parent. |
| Replay a decisive game with an extra settlement event and a record that exceeds the parser bound. | Settlement preserves the correct turn count. The decisive replay preserves the terminal result. The oversized record reports failure without an imported prefix. |
| Remove a candidate family from search and fit the same value model. | Coverage exposes the missing family. The model's scores can only change the ranking of supplied candidates. |
| Plan a color-paired tournament and make one feed reply arrive after its deadline. | The reply cannot affect later requests. The schedule accounts for both games. The gate reflects the declared exposure and failure criteria. |
| Run the same frozen fixture on a CPU worker and the target GPU runtime, then resume a game. | Artifact identity, near-tie decisions, selected queues, and runtime provenance are visible. The resumed match uses the current parent's authorized history. |

Each exercise supports a finite contract claim. A comparable-play strength claim needs the paired
evaluation. A human preference claim needs human judgments. A browser deployment claim needs an
actual game under the target runtime. Continue with the execution and training contracts in
[Auditable Policy Learning](auditable-policy-learning.md) and experiment alternatives in the
[decision workbook](auditable-policy-learning-decisions.md).

## Reading map

### Official documentation and project references

- **OpenSpiel** walks through games, states, legal actions, and simultaneous moves.
  Use it to compare engine and player APIs. [OpenSpiel documentation](https://openspiel.readthedocs.io/en/latest/concepts.html)
- **Maia** publishes rating-targeted models and code for predicting human moves. Start here for
  a concrete imitation baseline. [Maia project repository](https://github.com/CSSLab/maia-chess)
- **Stockfish** documents the UCI commands for engine startup, position scoring, and stopping a
  search. Fishtest groups two-game outcomes in a pentanomial model.
  [UCI protocol](https://official-stockfish.github.io/docs/stockfish-wiki/UCI-Protocol-and-Stockfish-Commands.html) · [Fishtest Mathematics](https://github.com/official-stockfish/fishtest/wiki/Fishtest-Mathematics)
- **Browser deployment** starts with how workers run, what shader precision WGSL provides,
  and what model artifacts WebLLM expects. [HTML Workers](https://html.spec.whatwg.org/multipage/workers.html) · [WGSL](https://www.w3.org/TR/WGSL/) · [WebLLM documentation](https://webllm.mlc.ai/docs/)

### Papers by problem

- **Represent a game.** OpenSpiel describes how one framework represents imperfect information and
  simultaneous moves. [Lanctot et al., OpenSpiel](https://arxiv.org/abs/1908.09453)
- **Predict a person’s move.** Maia measures move-prediction accuracy by rating level.
  [McIlroy-Young et al., Aligning Superhuman AI with Human Behavior](https://arxiv.org/abs/2006.01855)
- **Learn from a search teacher.** Expert Iteration uses tree search to improve targets for an apprentice.
  DAgger addresses the change in visited states when the learner makes its own decisions.
  [Anthony et al., Thinking Fast and Slow with Deep Learning and Tree Search](https://arxiv.org/abs/1705.08439) · [Ross et al., DAgger](https://arxiv.org/abs/1011.0686)
- **Learn from played games.** AlphaZero trains policy and value from self-play.
  [Silver et al., Mastering Chess and Shogi by Self-Play](https://arxiv.org/abs/1712.01815)
- **Learn a preference reward.** Christiano et al. use human comparisons of short behavior segments.
  [Deep Reinforcement Learning from Human Preferences](https://arxiv.org/abs/1706.03741)
- **Report uncertainty.** Agarwal et al. discuss how small samples can change conclusions and show
  uncertainty-aware reporting. [Deep Reinforcement Learning at the Edge of the Statistical Precipice](https://arxiv.org/abs/2108.13264)

### Visual lessons

- Revisit the alarm cards as regions of a probability diagram. [3Blue1Brown on Bayes’ theorem](https://www.3blue1brown.com/lessons/bayes-theorem)
- Trace the one-weight example on a parabola before moving to many parameters.
  [3Blue1Brown on gradient descent](https://www.3blue1brown.com/lessons/gradient-descent)
