# Input And Slicing

## Source Files Used

| Area | Files |
|---|---|
| Pointer input and trail | `fruit-ninja-game/game/systems/InputSystem.ts` |
| Collision resolution | `fruit-ninja-game/game/systems/CollisionSystem.ts` |
| Hit math | `fruit-ninja-game/game/utils/PhysicsMath.ts` |
| Game loop gating | `fruit-ninja-game/game/core/runGameplayFrame.ts`, `Game.ts` |
| Tests | `tests/integration/input-system.test.ts`, `tests/edge/high-speed-swipe.test.ts` |

## Mouse Input

Source behavior:

| Event | Behavior |
|---|---|
| `pointerdown` on canvas | Starts swipe, stores active pointer ID, clears previous trail and segments, records first point, captures pointer, plays whoosh. |
| `pointermove` on canvas | Records points only for the active pointer ID. |
| `pointerup` on window | Ends swipe, releases pointer capture, clears energy-active state. |
| `pointercancel` on window | Same as pointer up. |
| Context menu | Prevented on the game canvas wrapper. |

Recommended Unity behavior:

Use Unity Input System pointer position and press actions. Mouse should use the same `SlicePointer` path as touch.

## Touch Input

Source behavior:

| Rule | Source behavior |
|---|---|
| Input model | Browser pointer events cover touch and mouse. |
| Active pointer | Only one pointer ID is active. Extra pointer IDs are ignored until current pointer ends. |
| Touch scroll | `touchmove` is prevented on the game canvas wrapper. |
| Haptics | Bomb audio path triggers `navigator.vibrate` where supported. |

Recommended Unity behavior:

Support one active slice pointer for MVP. Ignore additional fingers or treat them as UI-only until multi-touch slicing is explicitly approved.

## Swipe Start

Source behavior:

| Step | Behavior |
|---|---|
| Validate pointer | If another pointer is active, ignore. |
| Start state | Set `isSwiping = true`. |
| Buffers | Clear trail points and pending segments. |
| Energy | Set energy active for time-freeze mode. |
| Capture | Request pointer capture on canvas. |
| First point | Convert client coordinates to canvas coordinates and store. |
| Audio | Play pitch-shifted whoosh. |

Recommended Unity behavior:

Start a swipe only when `InputGate` allows gameplay input. Store first point but do not run hit detection until at least one valid segment exists.

## Swipe Update

Source behavior:

| Step | Behavior |
|---|---|
| Pointer ID check | Ignore moves from non-active pointers. |
| Coalesced events | Uses `getCoalescedEvents()` when available. |
| Coordinate conversion | Scales browser client coordinates into Pixi screen coordinates. |
| Interpolation | Adds points every `18 px` along large pointer jumps. |
| Pending segments | Each interpolated step becomes a segment consumed by collision. |
| Trail cap | Keeps up to `48` recent trail points. |

Recommended Unity behavior:

Interpolate in world or screen space at a configurable distance step. Keep a reusable buffer to avoid allocations.

## Swipe End

Source behavior:

| Step | Behavior |
|---|---|
| Pointer ID check | Ignore end events from other pointers. |
| Capture release | Releases pointer capture if active. |
| Swipe state | Sets `isSwiping = false`. |
| Energy | Sets energy active to false. |
| Combo | Combo tracker resolves when swipe is no longer active. |

Recommended Unity behavior:

On end or cancel, flush pending segments, resolve combo, clear active pointer, and stop time-control energy drain.

## Slice Trail

Source behavior:

| Rule | Source behavior |
|---|---|
| Lifetime | Trail points live for `150 ms`. |
| Thickness | Base trail thickness is `18`. |
| Rendering | Draws white core and blue glow lines. |
| Fade | Older points fade out; trail clears when not swiping and less than two points remain. |
| Layer | Trail is rendered above fruit and VFX layers. |

Recommended Unity behavior:

Use LineRenderer, custom mesh, VFX Graph, or pooled sprites. Trail must be visually responsive, short-lived, and independent from hit detection.

## Collision Or Hit Detection Approach

Source behavior:

| Target | Collision radius |
|---|---|
| Fruit | `fruit.radius + 12` |
| Bomb | `bomb.radius - 4` |

Source hit test:

```txt
For each pending swipe segment:
  Check active fruit from end to start.
  If segment intersects fruit circle, slice and release fruit.
  Check active bombs from end to start.
  If segment intersects bomb circle, apply bomb penalty and release bomb.
  If bomb ends game, abort remaining processing.
```

Recommended Unity behavior:

Use either:

| Approach | Notes |
|---|---|
| Math line-to-circle | Most source-faithful, fast, deterministic, easy to unit-test. |
| Physics2D casts/overlaps | More Unity-native but must be checked for fast-swipe gaps and allocation behavior. |

For MVP, prefer math line-to-circle against pooled active objects because source behavior and tests already prove that model.

## Multi-Fruit Slicing Behavior

Source behavior:

| Rule | Source behavior |
|---|---|
| Multiple fruits per segment | Allowed. |
| Multiple segments per frame | Allowed through pending segment queue. |
| Combo grouping | Unique fruit IDs in a 250 ms combo window. |
| High-speed swipe | Source test verifies multiple fruit can be sliced across interpolated segments. |

Recommended Unity behavior:

Do not stop after first fruit hit. Process all fruit hits for a segment, then process hazards. Use unique IDs to prevent double scoring.

## Pause And Game-Over Input Blocking

Source behavior:

| State | Source behavior |
|---|---|
| Playing | Full gameplay frame runs. |
| Menu, paused, gameover | `runGameplayFramePhase` does not run gameplay phases. |
| Pointer events | `InputSystem` itself does not check game status; overlays and gameplay-frame gating prevent most effects. |

Recommended Unity behavior:

Add explicit input gating:

| State | Input behavior |
|---|---|
| Menu | Gameplay swipes blocked. UI buttons allowed. |
| Playing | Gameplay swipes allowed. UI buttons allowed where relevant. |
| Paused | Gameplay swipes blocked. Resume/restart/menu buttons allowed. |
| GameOver | Gameplay swipes blocked. Restart/menu buttons allowed. |
| Loading/Error | Gameplay swipes blocked. |

## Mobile Behavior

Source behavior:

| Behavior | Evidence |
|---|---|
| Touch maps to pointer events | Browser pointer event model. |
| Browser gestures suppressed | Canvas wrapper has `touch-none`, prevents `touchmove`, and disables tap highlight. |
| Single active touch | Active pointer ID locks to one pointer. |
| Bomb haptic | Browser vibration on bomb hit if available. |

Recommended Unity behavior:

Use safe areas, large touch targets, explicit pause/restart buttons, no hidden-only gestures, and platform checks for haptics. Test on device, not only editor simulation.

## Edge Cases

| Edge case | Source behavior | Recommended Unity behavior |
|---|---|---|
| Very short swipe | First point alone creates no segment. A zero-length segment is not safely handled by hit math. | Require a minimum segment length or handle point-in-circle explicitly. |
| Very fast swipe | Source interpolates every `18 px`; tests verify many segments are created. | Keep configurable interpolation and test long jumps across multiple fruit. |
| Swipe outside screen | Pointer capture and window pointerup/cancel end the swipe; coordinates can convert outside canvas bounds. | Continue tracking until release, clamp or allow outside points intentionally, and end cleanly on cancel/focus loss. |
| Multiple fruits sliced in one swipe | Source allows all fruit hits across all segments. | Preserve multi-hit behavior and combo grouping. |
| Bomb and fruit sliced in same swipe | Source processes fruit first, then bomb. If bomb ends game, fruit score may already be applied. | Decide and document whether fruit-before-bomb remains desired. Test it. |
| Input while paused | Gameplay phases do not run, but input system itself is not state-gated. | Block gameplay pointer capture and trail updates while paused. |
| Input after game over | Gameplay phases do not run, but input system itself is not state-gated. | Block gameplay pointer capture and trail updates after game over. |
| Multi-touch | Source ignores extra pointer IDs. | MVP should ignore extra touches or cancel previous touch by design. |
| Object released while iterating | Source iterates active pools backward. | Keep stable iteration or copy hit results before release. |
| Pool exhaustion | Source drops optional FX when capped pools are exhausted. | Gameplay-critical pools should fail visibly in QA; optional FX can drop gracefully. |

## Test Requirements

| Test | Owner |
|---|---|
| Mouse swipe slices a fruit. | QA Agent |
| Touch swipe slices a fruit. | QA Agent |
| Very fast swipe slices fruit between sparse input samples. | QA Agent |
| Very short swipe does not crash or produce invalid math. | QA Agent |
| One swipe slices multiple fruit and creates combo. | QA Agent |
| Hazard plus fruit in one swipe follows documented order. | QA Agent |
| Pause blocks slicing, scoring, timer, spawning, and energy drain. | QA Agent |
| Game over blocks slicing and scoring. | QA Agent |
| Pointer cancel clears active swipe and trail. | QA Agent |

