# Unity Architecture Plan

## Recommended Unity Version

Use Unity `6000.3.10f1` because the current project already reports that editor version in `ProjectSettings/ProjectVersion.txt`.

Use the existing 2D/URP baseline:

| Package | Current version |
|---|---|
| Universal Render Pipeline | `17.3.0` |
| Unity Input System | `1.18.0` |
| Unity Test Framework | `1.6.0` |
| 2D Animation | `13.0.4` |
| SpriteShape | `13.0.0` |
| uGUI | `2.0.0` |

## 2D Project Setup

| Setting | Recommendation |
|---|---|
| Render pipeline | URP 2D Renderer. |
| Camera | Orthographic camera with fixed gameplay bounds mapped to screen size. |
| Physics | Use custom lightweight movement for fruit arcs. Use physics queries or math for slice hits. |
| Input | Unity Input System with mouse and touch actions mapped to a `SlicePointer` abstraction. |
| UI | Unity Canvas/uGUI for MVP because it is stable for desktop and mobile. UI Toolkit can be considered later. |
| Audio | Unity AudioSource pools and AudioMixer groups. |
| Assets | Import only owned or placeholder assets under `Assets/_Project`. |

## Scene List

| Scene | Purpose | Owner |
|---|---|---|
| `Boot` | Load configs, initialize services, route to menu. | Unity Gameplay Agent |
| `MainMenu` | Mode selection, settings, best scores. | UI/FX Agent |
| `Gameplay` | Main game scene with camera, spawner, pools, input, UI, audio, and FX. | Unity Gameplay Agent |
| `Results` | Optional separate result scene. MVP can use an overlay inside `Gameplay`. | UI/FX Agent |
| `TestArena` | Developer-only scene for spawn, slicing, FX, and pooling tests. | QA Agent |

## Target Folder Structure

```txt
Assets/
  _Project/
    Scripts/
      Core/
      Gameplay/
      Input/
      UI/
      Audio/
      FX/
      Backend/
    Prefabs/
      Fruits/
      Bombs/
      UI/
      FX/
    Sprites/
    Audio/
    Materials/
    ScriptableObjects/
    Scenes/
```

## Script Responsibilities

### Core

| Script | Responsibility |
|---|---|
| `GameBootstrap` | Initialize services and route to first state. |
| `GameStateMachine` | Own transitions among `Boot`, `Menu`, `Playing`, `Paused`, and `GameOver`. |
| `GameSession` | Runtime score, lives, timer, counters, streak, combo, energy, and end reason. |
| `GameModeConfig` | ScriptableObject equivalent of source mode config. |
| `ObjectPool<T>` | Generic pool with initial size, optional max size, stats, reset, and release. |
| `GameEvents` | Typed events for score changed, life changed, object sliced, game ended, pause changed. |
| `SaveService` | Local best scores and settings persistence. |

### Gameplay

| Script | Responsibility |
|---|---|
| `SliceableObject` | Shared runtime data for moving slice targets. |
| `FruitObject` | Fruit-specific config, score, radius, variant, and slice behavior. |
| `HazardObject` | Bomb-like hazard behavior, radius, feedback, and penalty. |
| `SpawnSystem` | Wave timing, group size, weighted object choice, hazard slot choice, launch arcs. |
| `MovementSystem` | Gravity, velocity, rotation, despawn checks, and optional wave motion. |
| `SliceResolutionSystem` | Apply slice results, scoring, combo, FX, audio, and object release. |
| `ScoreService` | Base score, critical, precision, variant, streak, combo, mode multiplier, clamping. |
| `LifeTimerService` | Missed fruit, lives, extra lives, timed modes, and game over reasons. |
| `DifficultyService` | Spawn interval, bomb chance, and max group size based on score and wave count. |
| `AchievementService` | Optional local achievement checks. |

### Input

| Script | Responsibility |
|---|---|
| `SliceInputReader` | Convert mouse and touch into pointer samples. |
| `SwipeBuffer` | Store recent points, interpolate fast movement, expose pending segments. |
| `SliceTrailRenderer` | Draw and fade the visible trail. |
| `SliceHitDetector` | Check segments against active fruit and hazards. |
| `InputGate` | Block gameplay input in menu, pause, game over, loading, and disabled states. |

### UI

| Script | Responsibility |
|---|---|
| `MainMenuPresenter` | Mode cards, settings, best scores, and start actions. |
| `HudPresenter` | Score, lives, timer, streak, energy, pause, sound. |
| `PauseMenuPresenter` | Resume, restart, main menu. |
| `GameOverPresenter` | End reason, score, best score, stats, restart, main menu. |
| `ButtonStatePresenter` | Default, hover, pressed, disabled, loading, error, empty states where relevant. |
| `SafeAreaFitter` | Mobile safe-area adaptation. |

### Audio

| Script | Responsibility |
|---|---|
| `AudioService` | Play event sounds, honor settings, control mixer groups. |
| `AudioSourcePool` | Avoid repeated AudioSource allocation. |
| `HapticsService` | Trigger mobile vibration for hazards if platform supports it. |

### FX

| Script | Responsibility |
|---|---|
| `FruitHalfFx` | Spawn two halves with slice-normal push and fade. |
| `JuiceParticleFx` | Spawn colored juice particles. |
| `SplashDecalFx` | Short-lived juice stains using ring-buffer reuse. |
| `ExplosionFx` | Hazard burst particles. |
| `FloatingTextFx` | Score, combo, critical, precision, and penalty text. |
| `ScreenFeedbackFx` | Shake and flash on hazard hits. |

### Backend

| Script | Responsibility |
|---|---|
| `LeaderboardClient` | Optional later only. Sends and receives leaderboard data through a documented API. |
| `BackendModels` | Optional request/response contracts. |
| `BackendErrorMapper` | Optional loading, error, retry, and empty-state handling. |

## Prefab List

| Prefab | Purpose |
|---|---|
| `Fruit_Default.prefab` | Base fruit object with sprite renderer, collider data, motion component, and sliceable component. |
| `Fruit_[Type].prefab` | Optional type-specific prefabs if visual setup differs. |
| `Hazard_Default.prefab` | Bomb-like hazard with sprite, radius, warning visual, and hazard component. |
| `SliceTrail.prefab` | Trail renderer object. |
| `FruitHalfFx.prefab` | Pooled fruit half object. |
| `JuiceParticleFx.prefab` | Pooled juice particle object. |
| `SplashDecalFx.prefab` | Pooled splash decal object. |
| `ExplosionFx.prefab` | Pooled hazard explosion. |
| `FloatingTextFx.prefab` | Pooled world-space or screen-space text. |
| `HudCanvas.prefab` | Gameplay HUD. |
| `MainMenuCanvas.prefab` | Main menu. |
| `PauseMenuCanvas.prefab` | Pause overlay. |
| `GameOverCanvas.prefab` | Results overlay. |

## ScriptableObject Config Plan

| Config | Fields |
|---|---|
| `GameModeConfig` | Mode id, display name, starting lives, timer seconds, spawn rules, bomb rules, miss rules, score rules, combo rules, precision rules, risk rules, time-control rules, special modifiers. |
| `SpawnConfig` | Base interval, min interval, score reduction, wave reduction, bomb chance formula, group thresholds, start X ratio, spread ratio, lateral variance, target height range, launch velocity scale range. |
| `FruitConfig` | Id, original display name, sprite, half sprite, radius, base score, weight, juice color, scale. |
| `HazardConfig` | Sprite, radius, ends game, score penalty, clears fruit, explosion FX, audio event. |
| `ThemeConfig` | Background, palette tokens, particle colors, splash alpha, water overlay, floating particles. |
| `AudioEventConfig` | Event id, clips, volume, pitch range, pool size, mixer group. |
| `FxConfig` | Particle counts, lifetime, gravity scale, shake duration, flash duration, floating text timing. |

## Object Pooling Plan

| Pool | Initial size | Max size | Notes |
|---|---:|---:|---|
| Fruit | 40 | Optional uncapped or 80 | Source uses 40 initial and no max. Unity should set a safe cap after stress testing. |
| Hazard | 10 | Optional 20 | Source uses 10 initial and no max. |
| Juice particle | 200 | 240 | Source uses capped particle pool. |
| Fruit half | 30 | 48 | Source spawns two halves per sliced fruit. |
| Floating text | 15 | 24 | Source drops text if pool exhausted. |
| Splash decal | 60 | 60 ring buffer | Source uses fixed ring buffer for splashes. |
| Audio source | 8 | 16 | Needed for overlapping slice and combo sounds. |

## Data Flow Between Systems

```txt
Input System
  -> SwipeBuffer
  -> SliceHitDetector
  -> SliceResolutionSystem
  -> ScoreService / LifeTimerService / ComboService
  -> GameSession
  -> GameEvents
  -> HUD / Audio / FX / SaveService

SpawnSystem
  -> ObjectPool
  -> FruitObject / HazardObject
  -> MovementSystem
  -> Miss / Dodge evaluation
  -> LifeTimerService / GameSession

GameStateMachine
  -> InputGate
  -> SpawnSystem
  -> Timer
  -> UI overlays
```

## Architecture Constraints

| Constraint | Requirement |
|---|---|
| Layer separation | UI presents state and sends commands. Gameplay services own rules. |
| Config ownership | Tuning values live in ScriptableObjects, not hidden in MonoBehaviours. |
| Hot paths | Avoid allocations during active gameplay. Use pools and reusable buffers. |
| Input | Convert platform input into action-level swipe samples. Do not couple scoring to raw input APIs. |
| Backend | No backend dependency in gameplay. Optional backend must be behind an interface. |
| Assets | Only import owned, licensed, generated, or placeholder assets. |

