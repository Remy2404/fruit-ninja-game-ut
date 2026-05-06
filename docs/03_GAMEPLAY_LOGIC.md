# Gameplay Logic

## Source Files Used

| Area | Files |
|---|---|
| Main loop | `fruit-ninja-game/game/core/Game.ts`, `fruit-ninja-game/game/core/runGameplayFrame.ts` |
| Config | `fruit-ninja-game/game/config/ModeConfig.ts`, `ObjectConfig.ts`, `ThemeConfig.ts` |
| Entities | `fruit-ninja-game/game/entities/Fruit.ts`, `Bomb.ts` |
| Systems | `SpawnerSystem.ts`, `CollisionSystem.ts`, `ComboTracker.ts`, `RoundTimerSystem.ts`, `TimeControlSystem.ts`, `RiskObjectSpawner.ts`, `MemoryFadeSystem.ts`, `WaveMotionSystem.ts` |
| Rules | `game/rules/scoring.ts`, `precision.ts`, `timeControl.ts` |
| State | `fruit-ninja-game/store/useGameStore.ts`, `useAchievementStore.ts` |
| Tests | `tests/integration/*`, `tests/unit/*`, `tests/edge/*` |

## Game Start Rules

Source behavior:

| Rule | Source behavior |
|---|---|
| Initial status | Store starts at `menu`. |
| Start run | `resetGame()` sets status to `playing`. |
| Score | Reset to `0`. |
| Lives | Set from selected mode `startingLives`. |
| Timer | Set from selected mode `timerSeconds`. |
| Energy | Set from time-control max energy. |
| Counters | Sliced, missed, dodged, max combo, streak, and session start reset. |
| Game engine start hook | When status changes into `playing`, pools, spawner timers, wave motion, round timer, collision combo tracker, input, and juice splashes reset. |
| Audio | Start sound plays on game start. |

Recommended Unity behavior:

Use a `GameStateMachine` transition into `Playing` that calls a single `StartRun(GameModeConfig mode)` method. That method should reset session state, pools, timers, input buffers, FX, and UI through events.

## Fruit Spawn Rules

Source behavior from `SpawnerSystem.ts`:

| Rule | Source behavior |
|---|---|
| Spawn cadence | `spawnTimer += dt * 16.66`; wave spawns when timer reaches current interval. |
| Default interval | `1600 ms`. |
| Default minimum interval | `600 ms`. |
| Interval scaling | `baseIntervalMs - score * 3 - waveCount * 1`, clamped to minimum. |
| Group thresholds | Score 0 -> 1, 50 -> 2, 100 -> 3, 200 -> 4, 350 -> 5. |
| Group distribution | `ceil(random * random * maxGroupSize)`, clamped to at least 1. This biases toward small groups. |
| Spawn X | `screenWidth * 0.2 + random * (screenWidth * 0.6)`. |
| Spawn Y | `screenHeight + 60`. |
| Horizontal velocity | Pulls toward center plus random lateral variance. Default variance is `4`. |
| Vertical velocity | Calculated from gravity and target height, then scaled by a random range. |
| Target height range | Default `50%` to `85%` of screen height. |
| Launch scale range | Default `0.70` to `1.05`. |
| Weighted fruit choice | Fruit definitions have `weight`; source rolls against total weight. |
| Critical fruit | Each fruit has a `10%` critical chance at spawn. |
| Risk mode variants | Optional gold and cursed variants assigned by roll. |

Object weights from `ObjectConfig.ts`:

| Tier | Source fruits | Base score | Weight |
|---|---|---:|---:|
| Common | strawberry, cherry, grape, blueberry, raspberry, apple | 1 | 3 |
| Uncommon | orange, peach, plum, kiwi, lemon, lime, mango | 2 | 2 |
| Rare | watermelon, pineapple, coconut, banana, dragonfruit, starfruit, pomegranate | 3 | 1 |
| Songkran set | numAnsom, numKrok, numKum | 2 or 3 | 3 |

Recommended Unity behavior:

Use original fruit names and assets. Preserve weighted tiers and score tiers as behavior only. Store all values in `FruitConfig` and `SpawnConfig` ScriptableObjects.

## Bomb Spawn Rules

Source behavior:

| Rule | Source behavior |
|---|---|
| Bombs allowed | Controlled per mode by `bombs.allow`. |
| Bomb chance | `baseBombChance + score * scoreBombChanceScale + waveCount * waveBombChanceScale`, capped by `maxBombChance`. |
| Default chance | Starts at `0.15`, caps at `0.25`. |
| Per-wave decision | Source rolls once per wave. |
| Max bombs per wave | At most one bomb is placed into a random object slot. |
| Bomb radius | Default `38`; some themed modes use `44`. |
| Bomb spawn path | Same launch path as fruit. |

Mode overrides found:

| Mode | Bomb behavior |
|---|---|
| Classic | Bombs allowed, bomb ends game. |
| Arcade | Bombs allowed, bomb does not end game, score penalty `-10`, lower chance cap. |
| Zen | Bombs disabled. |
| Songkran | Bomb ends game, radius `44`. |
| Frenzy | Bomb penalty `-10`, no game over, lower chance cap. |
| Risk | Bomb ends game, risk fruit variants enabled. |
| Memory | Bomb ends game, object fade enabled. |
| Combo Master | Bomb penalty `-10`, no game over, combo-only scoring. |
| Tsunami | Bomb ends game, wave motion enabled. |
| Precision | Bomb ends game, precision scoring enabled. |
| Chaos | Bomb ends game, very fast spawn with lower bomb chance. |
| Time Freeze | Bomb ends game, slow-time energy enabled. |

Recommended Unity behavior:

MVP should implement classic instant-fail bombs, arcade score-penalty bombs, and zen no-bomb mode. Advanced modes can reuse the same config fields later.

## Fruit Movement Rules

Source behavior:

| Rule | Source behavior |
|---|---|
| Gravity | `0.25` in the Pixi game. |
| Movement | Euler-style update: velocity Y increases by gravity, position changes by velocity. |
| Rotation | Each object starts with random rotation and angular velocity. |
| Despawn | Fruit and bombs are released after falling below `rendererHeight + 150`. |
| Wave mode | Optional sine offset on X with amplitude `3`, frequency `0.003`. |
| Memory mode | Optional fade after `500 ms`, over `300 ms`. |

Recommended Unity behavior:

Use Unity units rather than source pixels, but keep equivalent shape: bottom launch, upward arc, gravity pull, random rotation, below-screen despawn margin, and optional mode modifiers.

## Slice Success Rules

Source behavior from `CollisionSystem.ts` and `PhysicsMath.ts`:

| Rule | Source behavior |
|---|---|
| Swipe input | Collision consumes pending interpolated swipe segments. |
| Fruit hit | Line segment to circle test against `fruit.radius + 12`. |
| Bomb hit | Line segment to circle test against `bomb.radius - 4`. |
| Multi-fruit slicing | A segment can slice multiple active fruits. |
| Slice order | Fruits are processed before bombs for each segment. |
| Sliced fruit | Marked `isSliced`, FX and scoring run, then fruit is released to pool. |
| Sliced bomb | Explosion, feedback, combo reset, streak reset, bomb penalty, then bomb released. |
| Abort | If bomb causes game over, remaining gameplay phases abort. |

Not found in source. Recommended Unity behavior:

Define a minimum swipe segment length for valid slicing. Source zero-length segments do not slice and the line-circle helper can produce undefined math when segment length is zero. Unity should guard this explicitly.

## Score Rules

Source behavior from `scoring.ts` and `useGameStore.ts`:

| Rule | Source behavior |
|---|---|
| Base score | Fruit config base score is `1`, `2`, or `3`. |
| Critical | `10%` critical chance; critical multiplier is `5`. |
| Precision | Optional mode multiplier: perfect `2.5`, center `1.5`, edge `0.5`, otherwise `1`. |
| Streak | Slices within `3000 ms` increase streak. |
| Streak multiplier | Streak 3+ -> `1.5x`, 5+ -> `2x`, 8+ -> `3x`. |
| Mode multiplier | Default `1`; frenzy `1.5`; chaos `2`. |
| Risk variants | Gold adds `+5`; cursed adds `-10` before streak and mode multiplier. |
| Score clamp | Score cannot go below `0`. |
| Extra life | Life modes gain 1 life every `100` positive score milestone, max `5`. |
| Combo-only mode | Fruit slices show feedback but add `0`; only combo bonus scores. |

Score formula found:

```txt
criticalBase = isCritical ? baseScore * criticalMultiplier : baseScore
precisionAdjusted = criticalBase * precisionMultiplier
preMultiplier = precisionAdjusted + variantModifier
finalPoints = round(preMultiplier * streakMultiplier * modeMultiplier)
```

Recommended Unity behavior:

Keep scoring in a pure `ScoreService` with unit tests for normal, critical, precision, streak, risk, penalties, combo-only, and score floor cases.

## Combo Rules

Source behavior:

| Rule | Source behavior |
|---|---|
| Combo tracker | Stores unique fruit IDs in a `Set`. |
| Minimum slices | Default combo requires `3` fruit. |
| Resolve window | Default `250 ms` after last slice or swipe end. |
| Normal combo bonus | `count * 2`. |
| Combo-only bonus | `count * 5`. |
| Max combo | Store tracks highest combo count. |
| Bomb effect | Bomb resets combo tracker. |

Source tests cover combo window resolution and a long-held pointer exploit regression.

Recommended Unity behavior:

Use a `HashSet` of sliced object IDs for each combo window. Resolve on swipe end or idle timeout, not by raw frame count.

## Lives Rules

Source behavior:

| Rule | Source behavior |
|---|---|
| Starting lives | Mode-specific. Classic and most survival modes start at `3`. |
| Miss cost | Controlled by `misses.costsLife`. |
| Life loss | Missed fruit decrements lives only while status is `playing`. |
| Zero lives | Ends game with reason `lives`. |
| No-life modes | Arcade, zen, frenzy, combo master have `0` lives and misses do not cost lives. |
| Extra life | In life modes, positive score crossing each 100-point boundary adds a life up to 5. |

Recommended Unity behavior:

Do not show lives in modes with `startingLives == 0`. Unit-test missed fruit in both life and no-life modes.

## Missed Fruit Rules

Source behavior:

| Rule | Source behavior |
|---|---|
| Despawn threshold | Fruit below `rendererHeight + 150`. |
| Unsliced missed fruit | Increments `fruitsMissed`. |
| Miss audio | Plays only if the mode charges lives for misses. |
| Sliced fruit below screen | Released without miss penalty. |

Recommended Unity behavior:

Use a below-camera despawn zone. Count a miss only once per unsliced fruit.

## Bomb Penalty Rules

Source behavior:

| Rule | Source behavior |
|---|---|
| Instant-fail modes | Bomb hit ends game with reason `bomb`. |
| Penalty modes | Bomb hit clears all active fruit and applies score penalty if nonzero. |
| Penalty amount | Arcade, frenzy, combo master use `-10`. |
| Score floor | Store clamps score to `0`. |
| Feedback | Explosion, bomb audio, screen shake, flash, and vibration where supported. |
| Bomb dodge | Bomb below screen increments `bombsDodged`. |

Recommended Unity behavior:

Keep hazard behavior in config. Tests must verify instant-fail and penalty variants.

## Difficulty Scaling

Source behavior:

| Scaling system | Default behavior |
|---|---|
| Spawn interval | Starts at `1600 ms`, clamps to `600 ms`. |
| Interval reduction | `3 ms` per score point plus `1 ms` per wave. |
| Group size | Max group rises at scores `50`, `100`, `200`, `350`. |
| Bomb chance | Starts at `0.15`, rises by `0.001` per score and per wave, caps at `0.25`. |
| Group distribution | Biased toward small groups even at high score. |
| Mode overrides | Some modes alter interval, min interval, bomb chance, object set, timer, score multiplier, or special mechanics. |

Recommended Unity behavior:

Represent difficulty with tunable curves or threshold arrays in ScriptableObjects. Avoid scattering constants through MonoBehaviours.

## Game Over Rules

Source behavior:

| End reason | Trigger |
|---|---|
| `lives` | Lives reach zero. |
| `bomb` | Bomb hit in instant-fail mode. |
| `timeout` | Timed mode reaches zero seconds. |

When ending:

| Rule | Source behavior |
|---|---|
| Status | Set to `gameover`. |
| Best score | Persist best score for current mode if score is higher. |
| Energy | Energy active flag false and time scale reset to `1`. |
| Audio | Game over audio plays when engine observes transition from playing to game over. |

Recommended Unity behavior:

Centralize end-game behavior in `GameStateMachine.EndRun(reason)`. It should be idempotent.

## Restart Rules

Source behavior:

| Restart action | Source behavior |
|---|---|
| Menu mode card | Sets mode, then calls `resetGame()`. |
| Pause restart | Calls `resetGame()`. |
| Game over try again | Calls `resetGame()`. |
| Route autostart | Optional web route query calls `resetGame()`. |

Recommended Unity behavior:

Restart should reuse the current selected mode, clear all active objects and FX, reset input, reset timers, reset score/lives/counters, and start a fresh session.

## Bugs And Fragile Logic Found

| Issue | Evidence | Unity recommendation |
|---|---|---|
| Copyrighted branding in source UI and metadata | `MainMenu.tsx`, `app/layout.tsx`, `app/play/page.tsx`, landing components. | Replace all branding and copy. |
| Source docs are not always current | `docs/game-design-document.md` mentions pool sizes that differ from code. | Treat code and tests as source of truth. |
| Input gating relies partly on UI overlay | `InputSystem.ts` does not check game status on pointer events. | Add explicit `InputGate` tied to game state. |
| Zero-length swipe not guarded | `lineToCircleIntersection` divides by segment length squared. | Reject or handle zero-length segments before hit tests. |
| Randomness is unseeded | Spawning and variants use `Math.random()`. | Use injectable RNG for tests and deterministic debug runs. |
| Asset ownership unclear | Assets and audio are present but ownership is not documented. | Mark reference assets `REPLACE REQUIRED` unless confirmed. |
| Init failure has weak UI handling | `GameCanvas.tsx` catches init errors with `console.error`. | Add visible loading and error states in Unity. |

