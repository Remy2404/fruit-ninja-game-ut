# Unity Rebuild Task Tracker

## Status Legend

| Status | Meaning |
|---|---|
| TODO | Not started. |
| IN_PROGRESS | Actively being worked on. |
| BLOCKED | Cannot proceed until a blocker is resolved. |
| REVIEW | Drafted or implemented and awaiting validation. |
| DONE | Verified against the Definition of Done. |

## Planning Document Tasks

| Task name | Status | Owner | Notes |
|---|---|---|---|
| Analyze reference web game | REVIEW | Web Analysis Agent | Inspected `fruit-ninja-game` source, docs, configs, tests, assets, and UI files. Reference must remain behavior-only. |
| Create `docs/00_TASK.md` | REVIEW | Orchestrator Agent | Tracker created for planning, implementation, QA, and blockers. |
| Create `docs/01_GAME_SPEC.md` | REVIEW | Orchestrator Agent | High-level Unity rebuild spec drafted with ownership rules. |
| Create `docs/02_UNITY_ARCHITECTURE.md` | REVIEW | Unity Gameplay Agent | Unity 2D structure, systems, prefabs, pooling, and data flow drafted. |
| Create `docs/03_GAMEPLAY_LOGIC.md` | REVIEW | Web Analysis Agent | Source-derived gameplay rules documented. Missing behavior is marked with recommended Unity behavior. |
| Create `docs/04_INPUT_AND_SLICING.md` | REVIEW | Input Agent | Pointer, trail, slicing, hit detection, and edge cases documented. |
| Create `docs/05_UI_UX_FLOW.md` | REVIEW | UI/FX Agent | Menu, HUD, pause, game over, states, and button behavior documented. |
| Create `docs/06_ASSETS_AUDIO_FX.md` | REVIEW | UI/FX Agent | Assets, audio, replacement requirements, and FX plan documented. |
| Create `docs/07_TESTING_AND_VERIFICATION.md` | REVIEW | QA Agent | Compile, play mode, input, gameplay, UI, FX/audio, performance, mobile, and regression checklists drafted. |

## Unity Implementation Tasks

| Task name | Status | Owner | Notes |
|---|---|---|---|
| Confirm Unity baseline | REVIEW | Unity Gameplay Agent | Current project reports Unity `6000.3.10f1`; confirm team target before implementation. |
| Create target folder structure | TODO | Unity Gameplay Agent | Use `Assets/_Project/...` layout from `02_UNITY_ARCHITECTURE.md`. |
| Create scenes | TODO | Unity Gameplay Agent | Recommended scenes: `Boot`, `MainMenu`, `Gameplay`, `Results`, `TestArena`. |
| Implement game state machine | TODO | Unity Gameplay Agent | States: `Boot`, `Menu`, `Playing`, `Paused`, `GameOver`. |
| Implement mode config assets | TODO | Unity Gameplay Agent | Use ScriptableObjects for classic, arcade, zen, and optional advanced modes. |
| Implement object pooling | TODO | Unity Gameplay Agent | Pool fruits, bombs, fruit halves, particles, floating text, and audio sources. |
| Implement spawn system | TODO | Unity Gameplay Agent | Port behavior, not code, from `SpawnerSystem.ts`. |
| Implement movement system | TODO | Unity Gameplay Agent | Parabolic movement with configurable gravity and launch ranges. |
| Implement scoring service | TODO | Unity Gameplay Agent | Base score, critical, precision, streak, combo, mode multiplier, and risk modifiers. |
| Implement life and timer service | TODO | Unity Gameplay Agent | Lives, timeouts, extra lives, miss rules, and game over reasons. |
| Implement achievement service | TODO | Unity Gameplay Agent | Optional MVP extension based on source achievements. |

## Input And Slicing Tasks

| Task name | Status | Owner | Notes |
|---|---|---|---|
| Implement input abstraction | TODO | Input Agent | Support mouse and touch through Unity Input System. |
| Implement swipe lifecycle | TODO | Input Agent | Start, update, end, cancel, and reset behavior. |
| Implement interpolation | TODO | Input Agent | Prevent fast swipes from skipping fruit. Source uses 18 px interpolation. |
| Implement trail renderer | TODO | Input Agent | Fade trail around 150 ms equivalent with width tapering. |
| Implement hit detection | TODO | Input Agent | Use line segment to circle checks or Unity 2D physics query equivalents. |
| Implement state gating | TODO | Input Agent | Explicitly block gameplay input while paused, in menus, or after game over. |
| Add input edge tests | TODO | QA Agent | Very short, very fast, outside screen, multi-slice, bomb plus fruit, paused, game over. |

## UI And FX Tasks

| Task name | Status | Owner | Notes |
|---|---|---|---|
| Replace copied branding | BLOCKED | UI/FX Agent | Final original game name is not approved yet. Do not use copyrighted names. |
| Create visual direction | TODO | UI/FX Agent | Original look required; use source only for behavior and layout reference. |
| Implement main menu UI | TODO | UI/FX Agent | Mode selection, best score, settings, and safe-area support. |
| Implement gameplay HUD | TODO | UI/FX Agent | Score, mode, lives, timer, energy, streak, sound, pause. |
| Implement pause UI | TODO | UI/FX Agent | Resume, restart, main menu. |
| Implement game over UI | TODO | UI/FX Agent | Score, best score, stats, achievements, restart, main menu. |
| Implement slice FX | TODO | UI/FX Agent | Fruit halves, juice particles, splashes, floating text. |
| Implement bomb FX | TODO | UI/FX Agent | Explosion, screen shake, flash, haptics where supported. |
| Implement audio events | TODO | UI/FX Agent | Slice, combo, bomb hit, fruit missed, game over, button click. |

## Testing Tasks

| Task name | Status | Owner | Notes |
|---|---|---|---|
| Create Unity test assembly | TODO | QA Agent | Add Edit Mode and Play Mode test structure after implementation begins. |
| Test game start | TODO | QA Agent | Verify all state, counters, pools, timers, and UI reset. |
| Test fruit and bomb spawn | TODO | QA Agent | Verify weighted fruit selection, one bomb per wave, and mode overrides. |
| Test slicing and scoring | TODO | QA Agent | Verify hit detection, score, critical, precision, streak, combo, and risk variants. |
| Test miss and lives | TODO | QA Agent | Verify fruit miss counts and lives/game over in life-based modes. |
| Test bomb penalty | TODO | QA Agent | Verify instant game over and timed-mode penalty variants. |
| Test pause and restart | TODO | QA Agent | Verify gameplay/input blocking and full state reset. |
| Test mobile touch | TODO | QA Agent | Verify touch start, move, cancel, safe area, and haptics behavior. |
| Test performance | TODO | QA Agent | Verify pooling, allocations, FPS, and spawn stress. |
| Test regression set | TODO | QA Agent | Cover source regressions: high-speed swipes, combo exploit, pool exhaustion, lifecycle cleanup. |

## Optional Backend Tasks

| Task name | Status | Owner | Notes |
|---|---|---|---|
| Decide backend need | BLOCKED | Backend Agent, optional later | Source has local best scores only. Backend is out of MVP until leaderboard/account scope is approved. |
| Define leaderboard contract | TODO | Backend Agent, optional later | Only if backend is approved. Must define auth, anti-cheat, pagination, errors, and rate limits first. |
| Add backend UI states | TODO | UI/FX Agent | Loading, error, and empty states are planned but not needed until backend exists. |
| Add backend tests | TODO | QA Agent | Contract, validation, authorization, and failure-path tests only after backend is approved. |

## Current Blockers

| Blocker | Owner | Notes |
|---|---|---|
| Asset ownership unknown | UI/FX Agent | Every asset under `fruit-ninja-game/public/assets`, `fruit-ninja-game/public/sounds`, `fruit-ninja-game/src/sounds`, and `fruit-ninja-game/src/soundData` is marked `REPLACE REQUIRED` unless ownership is confirmed. |
| Final original game name missing | Orchestrator Agent | Source uses copyrighted branding in UI and metadata. Unity rebuild needs an original title before UI implementation. |
| MVP mode scope not approved | Orchestrator Agent | Source has 12 modes. MVP should start with classic, arcade, and zen unless team approves more. |
| Unity asset import plan not approved | UI/FX Agent | Need decision on placeholder sprites versus commissioned/owned art before asset work. |
| Backend scope not approved | Backend Agent, optional later | No backend work should start until leaderboard/account requirements exist. |
| No Unity gameplay code yet | Unity Gameplay Agent | Mode Alpha restricts this pass to analysis and documentation only. |

## Definition Of Done

| Area | Done criteria |
|---|---|
| Ownership | No copyrighted code, branding, images, sounds, UI, or names are copied from the reference game. |
| Architecture | Unity systems are separated into input, gameplay, UI, audio, FX, config, and optional backend layers. |
| Gameplay | MVP supports start, spawn, slice, score, combo, miss, bomb penalty, game over, pause, and restart. |
| Input | Mouse and touch slicing work with fast-swipe interpolation and state gating. |
| Data | All gameplay tuning lives in ScriptableObjects or project config, not scattered hardcoded values. |
| Performance | Hot-path objects use pooling and avoid avoidable allocations during active gameplay. |
| UI | Screens are responsive, accessible, stateful, and use original visual language. |
| Testing | Edit Mode, Play Mode, smoke, regression, input, gameplay, UI, FX/audio, performance, and mobile tests pass. |
| Verification | Unity compiles with no major console errors, play mode flow passes, and QA checklist is reviewed. |

