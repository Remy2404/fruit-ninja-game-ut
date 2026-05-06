# Testing And Verification

## Codebase Analysis Verification

| Check | Status | Notes |
|---|---|---|
| Read repo instructions | REVIEW | Read root `AGENTS.md` and source `fruit-ninja-game/AGENTS.md`. |
| Read mandatory project docs | REVIEW | Target `docs` folder was empty before this pass. Source reference docs were read. |
| Inspect source structure | REVIEW | Inspected `app`, `components`, `game`, `store`, `tests`, `public`, and `src` in `fruit-ninja-game`. |
| Inspect game loop | REVIEW | `Game.ts` and `runGameplayFrame.ts`. |
| Inspect spawning | REVIEW | `SpawnerSystem.ts`, `ModeConfig.ts`, `ObjectConfig.ts`, source spawn math doc. |
| Inspect input and slicing | REVIEW | `InputSystem.ts`, `CollisionSystem.ts`, `PhysicsMath.ts`, input and high-speed swipe tests. |
| Inspect scoring and combo | REVIEW | `scoring.ts`, `ComboTracker.ts`, `useGameStore.ts`, scoring and combo tests. |
| Inspect UI flow | REVIEW | Main menu, HUD, pause, game over, overlay, route bootstrap. |
| Inspect assets and audio | REVIEW | Listed `public/assets`, `public/sounds`, `src/sounds`, and `src/soundData`. |
| Inspect fragile logic | REVIEW | Logged blockers and recommendations in planning docs. |

## Unity Compile Verification

Run after Unity implementation begins:

| Test | Expected result |
|---|---|
| Open project in Unity `6000.3.10f1` | Project opens without package errors. |
| Reimport assets | No missing scripts, broken prefabs, or import errors. |
| Compile scripts | No C# compiler errors. |
| Enter play mode | No major console errors. |
| Build player smoke | Desktop development build completes. |
| Mobile build smoke | Android or iOS build compiles after mobile scope starts. |

## Play Mode Tests

| Test | Expected result |
|---|---|
| Game starts | Starting a mode enters `Playing`, clears previous objects, resets score, lives, timer, combo, input, and FX. |
| Main loop runs | Spawner, input, collision, movement, timer, and UI update only when appropriate. |
| Pause blocks gameplay | Spawning, movement, timer, slicing, scoring, and energy drain stop while paused. |
| Resume restores gameplay | Existing run continues without resetting score or lives. |
| Game over blocks gameplay | No new score or slices after game over. |
| Restart resets game | Restart clears pools and session state and starts current mode fresh. |
| Main menu return clears run | Active objects and FX do not persist into menu. |

## Input Tests

| Test | Expected result |
|---|---|
| Mouse swipe slices fruit | Dragging through fruit slices it once and awards score. |
| Touch swipe slices fruit | Touch movement slices fruit on device or touch simulator. |
| Very short swipe | Does not crash and follows documented minimum-length behavior. |
| Very fast swipe | Interpolation prevents skipping fruit between samples. |
| Swipe outside screen | Swipe ends cleanly when pointer leaves or cancels. |
| Multiple fruits in one swipe | All intersected fruits slice and combo can resolve. |
| Bomb and fruit in same swipe | Follows documented order and scoring/penalty behavior. |
| Input while paused | No slice trail, collision, scoring, or energy drain. |
| Input after game over | No slice trail, collision, scoring, or energy drain. |
| Multi-touch | Extra touches are ignored or handled according to MVP design. |

## Gameplay Tests

| Test | Expected result |
|---|---|
| Fruits spawn | Fruit waves spawn from below screen within configured X range and arc upward. |
| Bombs spawn | Bombs spawn only when mode allows. |
| One bomb per wave | A wave contains at most one bomb. |
| Weighted fruit selection | Spawn selection approximately follows configured weights in deterministic/statistical test. |
| Difficulty interval | Spawn interval decreases with score and wave count and clamps at minimum. |
| Group thresholds | Max group size rises at configured score thresholds. |
| Fruit movement | Gravity and rotation update consistently. |
| Fruit despawn | Fruit below despawn zone returns to pool. |
| Missed fruit reduces lives | In life modes, unsliced fruit miss decrements lives. |
| Missed fruit no life mode | In timed/no-life modes, missed fruit does not decrement lives. |
| Lives game over | Reaching zero lives triggers game over reason `lives`. |
| Bomb game over | Bomb hit in instant-fail mode triggers game over reason `bomb`. |
| Bomb penalty | Bomb hit in penalty mode subtracts score, clears active fruit if configured, and does not end game. |
| Timer timeout | Timed mode reaches zero and ends with timeout reason. |
| Score increases | Fruit slice adds expected score. |
| Score floor | Negative penalties cannot reduce score below zero. |
| Critical scoring | Critical fruit applies configured multiplier. |
| Streak multiplier | Rapid slices within the configured window apply multiplier thresholds. |
| Combo works | 3-plus fruit in combo window adds combo bonus. |
| Combo exploit regression | Long-held stale slices cannot combine across old windows. |
| Extra life | Life modes award life at configured score milestones up to max. |
| Object pooling works | Active objects are reused and pool exhaustion behavior is defined. |

## UI Tests

| Test | Expected result |
|---|---|
| Main menu loads | Original game title, mode buttons, settings, and best scores display. |
| Mode select starts game | Selecting a mode starts gameplay with that mode config. |
| HUD score display | Score updates after slices and penalties. |
| HUD lives display | Lives appear only in life modes. |
| HUD timer display | Timer appears only in timed modes. |
| HUD combo display | Streak/combo UI appears and clears correctly. |
| Pause button | Opens pause overlay and blocks gameplay. |
| Resume button | Returns to gameplay. |
| Restart button | Resets current run. |
| Game over screen | Shows end reason, score, best score, stats, and buttons. |
| Button states | Default, hover on desktop, pressed, disabled, loading, error, and empty states work where relevant. |
| Safe area | HUD and buttons avoid notches and system bars. |
| Reduced motion | Motion and shake can be reduced. |

## FX And Audio Tests

| Test | Expected result |
|---|---|
| Slice trail | Trail appears during swipe, fades quickly, and does not persist after end. |
| Fruit halves | Sliced fruit creates two halves with directional push. |
| Juice particles | Fruit slice emits fruit-colored particles from pool. |
| Splash decals | Short-lived splashes fade and reuse ring buffer. |
| Floating text | Score, combo, critical, precision, and penalty text appears and releases. |
| Bomb explosion | Bomb hit spawns explosion, flash, shake, and haptics where supported. |
| Slice fruit audio | Plays owned slice sound with pitch variation. |
| Combo audio | Plays combo event. |
| Bomb hit audio | Plays hazard sound and respects sound toggle. |
| Fruit missed audio | Plays miss event in modes where miss matters. |
| Game over audio | Plays once on game-over transition. |
| Button click audio | Plays on UI actions and respects sound toggle. |

## Performance Tests

| Test | Target |
|---|---|
| Gameplay FPS | Stable 60 FPS target on desktop and acceptable mobile target. |
| Allocations | No avoidable per-frame managed allocations in input, spawn, movement, collision, or FX hot paths. |
| Pool stress | High spawn and slice rate does not crash and optional FX drops gracefully if capped. |
| Particle stress | Explosion plus juice bursts stay within budget. |
| Mobile thermals | Extended play does not cause severe frame drops. |
| Resize/orientation | Camera, UI, and spawn bounds update without broken layout. |
| Load time | Game scene loads without long blank screen. |

## Mobile Tests

| Test | Expected result |
|---|---|
| Touch input works | Touch swipes slice fruit reliably. |
| Safe area works | HUD and buttons avoid notches and system bars. |
| Orientation behavior | Approved orientation is locked or layout adapts correctly. |
| Haptics | Hazard haptics trigger only on supported devices and never crash. |
| Pause/resume app | App backgrounding pauses safely and resumes without corrupted state. |
| Small screens | UI does not overlap or clip. |
| Performance | Spawn, particles, and trail remain responsive. |

## Regression Tests From Source Behavior

| Regression | Source test reference | Unity test |
|---|---|---|
| Fast swipe interpolation | `tests/integration/input-system.test.ts`, `tests/edge/high-speed-swipe.test.ts` | Sparse samples across multiple fruits still slice all intersected fruit. |
| Combo stale state | `tests/unit/combo-tracker.test.ts`, `tests/edge/combo-exploit.test.ts` | Old slices cannot carry into a later combo window. |
| Bomb outcomes | `tests/integration/collision-system.test.ts` | Classic bomb ends game; arcade bomb subtracts score and keeps playing. |
| Risk scoring once | `tests/unit/scoring.test.ts`, `tests/integration/collision-system.test.ts` | Gold/cursed modifier applies exactly once. |
| Precision scoring | `tests/unit/precision.test.ts` | Center and edge cuts use correct multiplier. |
| Time control | `tests/unit/time-control.test.ts` | Energy drains/recharges by real time and restores scale. |
| Wave motion bounds | `tests/unit/wave-motion.test.ts` | Sine offset stays bounded around base X. |
| Pool exhaustion | `tests/edge/pool-exhaustion.test.ts` | Capped pools track exhaustion and fail/drop according to role. |
| Lifecycle cleanup | `tests/edge/game-canvas-lifecycle.test.tsx` | Mode changes and scene unloads destroy old runtime objects. |

## Minimum Required Tests

| Test | Required |
|---|---|
| Game starts | Yes |
| Fruits spawn | Yes |
| Bombs spawn | Yes |
| Swipe slices fruit | Yes |
| Score increases | Yes |
| Combo works | Yes |
| Missed fruit reduces lives | Yes |
| Bomb triggers penalty | Yes |
| Game over appears | Yes |
| Restart resets game | Yes |
| Pause blocks gameplay | Yes |
| No major console errors | Yes |
| Object pooling works | Yes |
| Mobile touch input works | Yes |

## Verification Before Marking DONE

| Gate | Requirement |
|---|---|
| Code review | No copied source code, branding, UI, images, or sounds. |
| Compile | Unity scripts compile cleanly. |
| Tests | Edit Mode and Play Mode suites pass. |
| Manual smoke | Start, play, pause, resume, game over, restart, main menu pass. |
| Mobile smoke | Touch slicing and safe area verified. |
| Performance | Pooling and FPS checked under stress. |
| Asset review | Every shipped asset has ownership or license documented. |
| Blocker review | No unresolved MVP blocker remains. |

