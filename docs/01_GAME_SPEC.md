# Game Spec

## Game Summary

This project is a clean Unity 2D fruit-slicing arcade game inspired by the broad behavior of fruit-slicing arcade gameplay. The web project in `fruit-ninja-game` is a reference for mechanics, pacing, scoring, UI flow, and edge cases only.

The Unity rebuild must be original. Do not copy source code, copyrighted branding, copyrighted names, images, sounds, or UI presentation from the reference.

## Core Gameplay Loop

1. Player starts a run from the main menu.
2. Fruits and occasional hazards launch upward from below the screen.
3. Player swipes across the screen with mouse or touch.
4. Swipe segments intersect fruit hit areas and slice one or more fruits.
5. Sliced fruits award score, spawn feedback, and may contribute to streaks or combos.
6. Missed fruits may cost lives depending on mode.
7. Sliced hazards either end the game or apply a score penalty depending on mode.
8. Difficulty increases through shorter spawn intervals, larger fruit groups, and higher hazard chance.
9. Run ends from lives, hazard hit, or timer timeout.
10. Player sees results and can restart or return to menu.

## Target Platform

| Platform | Scope |
|---|---|
| Windows desktop | Primary development target. |
| Android and iOS touch | Required input design target. |
| WebGL | Optional later target, only after native Unity flow is stable. |

Current Unity project version found in `ProjectSettings/ProjectVersion.txt`: `6000.3.10f1`.

## Game States

| State | Behavior |
|---|---|
| Boot | Load config, assets, audio, and initial scene state. |
| Menu | Show mode selection and settings. Gameplay input is blocked. |
| Playing | Spawning, movement, slicing, scoring, timer, and miss rules run. |
| Paused | Gameplay, spawning, slicing, timers, and hazards are blocked. |
| GameOver | Results are shown. Gameplay input is blocked. Restart and menu actions remain available. |

## Main Features

| Feature | Source evidence | Unity behavior |
|---|---|---|
| Multiple modes | `game/config/ModeConfig.ts` defines classic, arcade, zen, and advanced variants. | MVP should start with a smaller approved subset, then add advanced modes. |
| Fruit waves | `SpawnerSystem.ts` spawns bottom-launched waves with weighted fruit selection. | Rebuild with Unity spawner and ScriptableObject tuning. |
| Hazards | `Bomb.ts`, `CollisionSystem.ts`, and `ModeConfig.ts` define bombs and penalties. | Use original hazard art/name, same broad penalty roles. |
| Swipe slicing | `InputSystem.ts`, `CollisionSystem.ts`, and `PhysicsMath.ts` use interpolated line segments against circles. | Use Unity input abstraction plus line-to-circle or physics overlap checks. |
| Score and combos | `scoring.ts`, `ComboTracker.ts`, and `useGameStore.ts` define scoring, streaks, and combos. | Preserve behavior in original Unity services. |
| Lives and timers | `useGameStore.ts` and `RoundTimerSystem.ts` define life and timed runs. | Rebuild as testable session services. |
| Effects and audio | `ParticleSystem.ts`, `JuiceSplashSystem.ts`, `ScreenFeedbackSystem.ts`, `AudioManager.ts`. | Replace assets and implement equivalent feedback in Unity. |
| UI screens | `MainMenu.tsx`, `HUD.tsx`, `PauseMenu.tsx`, `GameOverMenu.tsx`. | Use original Unity UI with equivalent state flow. |

## MVP Scope

| Item | MVP decision |
|---|---|
| Game modes | Classic, Arcade, Zen. |
| Fruit types | 5 to 8 original fruit sprites with configurable radius, score, and spawn weight. |
| Hazards | One original bomb-like hazard. |
| Input | Mouse and single-touch slicing with interpolation. |
| UI | Main menu, HUD, pause, game over, restart. |
| Scoring | Base score, streak multiplier, 3-plus-fruit combo bonus. |
| Lives | Classic-style miss penalties. |
| Timer | Arcade and Zen timers. |
| FX | Slice trail, fruit halves, juice particles, explosion, floating score text. |
| Audio | Slice, combo, hazard hit, fruit missed, game over, button click. |
| Persistence | Local best scores only. |

## Out Of Scope For MVP

| Item | Reason |
|---|---|
| Online leaderboard | Requires backend, auth, anti-cheat, and error states. |
| Accounts | Not present in source and not needed for MVP. |
| Monetization | Not requested. |
| Multiplayer | Not present in source and not aligned with MVP. |
| Exact web landing page | Unity game should start with the playable experience, not marketing content. |
| Copying source modes wholesale | Advanced modes can be rebuilt later after MVP validation. |
| Copying source art/audio/UI | Ownership is unclear and branding is not allowed. |

## Safe Ownership Rules

| Rule | Requirement |
|---|---|
| Code | Do not copy TypeScript, React, Pixi, or source comments into Unity scripts. Rebuild behavior in original C# later. |
| Branding | Do not use `Fruit Ninja`, `Ninja`, source metadata titles, source logo text, or similar protected branding. |
| Art | Do not reuse files from `fruit-ninja-game/public/assets` unless ownership is confirmed in writing. |
| Audio | Do not reuse files from `public/sounds`, `src/sounds`, or generated `src/soundData` unless ownership is confirmed in writing. |
| UI | Do not copy source layouts, card styling, gradients, typography, or exact screen composition. Use the flow only. |
| Names | Rename game, modes, hazards, achievements, and UI copy where needed to avoid direct copying. |

## Original Naming Suggestions

| Type | Suggestions |
|---|---|
| Game title | `Slice Orchard`, `Juice Rush`, `Harvest Slash`, `Arc Orchard` |
| Classic mode | `Survival Slice`, `Three Lives`, `Orchard Run` |
| Arcade mode | `Timed Rush`, `Score Sprint`, `Sixty Slice` |
| Zen mode | `Calm Cut`, `Free Slice`, `Quiet Orchard` |
| Hazard | `Crackle Pot`, `Burst Orb`, `Danger Pod` |

Final title is a blocker and must be approved before UI implementation.

## Unity Rebuild Goal

Create a production-ready Unity 2D project with clean architecture, testable gameplay logic, original assets, original naming, and behavior parity where useful. The rebuild should preserve the satisfying loop of launch, swipe, slice, feedback, score, risk, and restart without copying protected source content.

