# UI UX Flow

## Source Files Used

| Area | Files |
|---|---|
| Game overlay | `fruit-ninja-game/components/game/GameOverlay.tsx` |
| Canvas mount | `fruit-ninja-game/components/GameCanvas.tsx` |
| Main menu | `fruit-ninja-game/components/ui/MainMenu.tsx` |
| HUD | `fruit-ninja-game/components/ui/HUD.tsx` |
| Pause | `fruit-ninja-game/components/ui/PauseMenu.tsx` |
| Game over | `fruit-ninja-game/components/ui/GameOverMenu.tsx` |
| Achievements | `AchievementToast.tsx`, `useAchievementStore.ts` |
| State | `useGameStore.ts` |

## UI Principles For Unity Rebuild

| Principle | Requirement |
|---|---|
| Original presentation | Use source flow as reference only. Do not copy UI, names, graphics, gradients, or exact copy. |
| Clear hierarchy | Score and current danger must be readable during action. |
| Touch-first | Buttons and menus must be usable on mobile screens and safe areas. |
| State feedback | Every interactive button must show default, hover where relevant, pressed, disabled, and loading/error/empty when applicable. |
| Accessibility | Do not rely only on color. Preserve readable contrast and button labels. |
| Reduced motion | Provide a reduced-motion path for menu animations, screen shake, and pulsing danger UI. |

## Screen Flow

```txt
Boot
  -> Main Menu
    -> Gameplay
      -> Pause
        -> Gameplay
        -> Restart Gameplay
        -> Main Menu
      -> Game Over
        -> Restart Gameplay
        -> Main Menu
```

## Main Menu

Source behavior:

| Element | Source behavior |
|---|---|
| Title | Source uses copyrighted title and must be replaced. |
| Mode cards | Displays all configured modes from `getModeConfigs()`. |
| Best score | Shows persisted best score per mode. |
| Start | Clicking a mode sets mode and starts a run. |
| Hint copy | Tells player to swipe or click and drag. |
| Layout | Scrollable card grid. |

Unity rebuild plan:

| Element | Requirement |
|---|---|
| Original title | Use approved original game name. |
| MVP modes | Show Classic-equivalent, Arcade-equivalent, and Zen-equivalent modes with original names. |
| Best scores | Local best scores only for MVP. |
| Settings | Sound toggle and optional reduced-motion toggle. |
| Buttons | Default, hover on desktop, pressed, disabled. |
| Empty | If no scores exist, show `0` or a clear empty-score state. |

## Gameplay HUD

Source behavior:

| Element | Source behavior |
|---|---|
| Score | Large animated score at top-left. |
| Mode badge | Displays current mode title. |
| Timer | Shown for timed modes, danger animation near end. |
| Energy | Shown for time-freeze mode. |
| Sound | Toggle button. |
| Pause | Pause button. |
| Streak | Shows streak badge when streak count is at least 2. |
| Lives | Heart icons for life-based modes. |
| Danger | Vignette when lives low or timer nearly done. |
| Achievements | Toast appears during play. |

Unity rebuild plan:

| Element | Requirement |
|---|---|
| Score | Always visible and safe from notches. |
| Lives | Hidden in no-life modes. |
| Timer | Hidden in untimed modes. |
| Streak and combo | Clear temporary feedback without covering slice area. |
| Energy | Hidden unless the selected mode uses it. |
| Buttons | Sound and pause must be large enough for touch. |
| Feedback | Danger state should combine color, motion, and icon/text cues where possible. |

## Pause Screen

Source behavior:

| Button | Source behavior |
|---|---|
| Resume | Sets status to `playing`. |
| Restart | Calls `resetGame()`. |
| Main Menu | Sets status to `menu`. |

Unity rebuild plan:

| Requirement | Notes |
|---|---|
| Pause freezes gameplay | Spawning, timer, movement, slicing, and energy drain must stop. |
| Overlay | Dim gameplay behind pause UI. |
| Resume | Returns to exact run state. |
| Restart | Starts a fresh run in current mode. |
| Main Menu | Clears current run or asks for confirmation if needed. |

## Game Over Screen

Source behavior:

| Element | Source behavior |
|---|---|
| End heading | Varies for timeout, bomb, and lives. |
| Score | Large final score. |
| Best score | Shows new best or previous best. |
| Stats | Sliced count, bomb dodged or mode, accuracy. |
| Achievements | Shows session unlocks. |
| Max combo | Shows if greater than zero. |
| Try again | Calls `resetGame()`. |
| Main menu | Sets status to `menu`. |

Unity rebuild plan:

| Element | Requirement |
|---|---|
| End reason | Show lives, hazard, or timeout reason with original copy. |
| Stats | Score, best, sliced, missed, accuracy, max combo, and mode. |
| Restart | Fresh run in same mode. |
| Main menu | Return to mode selection. |
| Empty achievements | If no achievements exist, do not show a blank achievements panel. |

## Restart Flow

| Entry point | Unity behavior |
|---|---|
| Main menu mode select | Set mode, reset session, enter gameplay. |
| Pause restart | Reset current mode and stay in gameplay. |
| Game over restart | Reset current mode and stay in gameplay. |
| Main menu from pause/game over | Clear active objects and return to menu. |

## Score Display

| State | Requirement |
|---|---|
| Default | Show current score as integer. |
| Increase | Brief scale or color feedback if motion allowed. |
| Penalty | Show negative floating text and score floor at zero. |
| New best | Show only on game over, not during play unless approved. |

## Lives Display

| State | Requirement |
|---|---|
| Life modes | Show current lives and empty/lost lives. |
| No-life modes | Hide lives completely. |
| Low lives | Show warning that is not color-only. |
| Extra life | Show subtle positive feedback when life is gained. |

## Combo Display

| State | Requirement |
|---|---|
| Streak active | Show streak count and multiplier after two or more rapid slices. |
| Combo resolved | Show count and bonus near slice area. |
| Combo-only mode | Show slice feedback even when single slices score zero. |
| Bomb hit | Clear streak and combo UI. |

## Button Behavior

| Button | Default | Hover, if desktop | Pressed | Disabled |
|---|---|---|---|---|
| Start mode | Visible and enabled | Highlight card/button | Scale or tint down | Disabled during loading. |
| Pause | Visible during play | Icon highlight | Immediate pause | Hidden or disabled outside play. |
| Resume | Visible when paused | Highlight | Return to play | Disabled during transition. |
| Restart | Visible in pause/game over | Highlight | Reset run | Disabled during transition. |
| Main menu | Visible in pause/game over | Highlight | Return to menu | Disabled during transition. |
| Sound | Shows on/off state | Highlight | Toggle state | Disabled only if audio unavailable. |

## Required UI States

| State | Unity handling |
|---|---|
| Default | Normal interactive UI. |
| Hover | Desktop pointer hover only. No mobile-only hover dependency. |
| Pressed | Immediate tactile visual response. |
| Disabled | Reduced opacity and blocked input with clear reason if needed. |
| Loading | Use during scene load, asset load, backend load, or restart transition. |
| Error | Needed for asset load failure or optional backend failure. Show readable recovery action. |
| Empty | Needed for no best scores, no achievements, and optional empty leaderboard. |

## UI Risks

| Risk | Mitigation |
|---|---|
| Source uses protected branding | Approve original title and UI copy before implementation. |
| Gameplay UI can cover slice area | Keep HUD anchored to safe areas and avoid central overlays during play. |
| Touch targets too small | Use mobile-first minimum button sizes and safe-area padding. |
| Motion discomfort | Add reduced-motion option and reduce shake intensity where needed. |
| Backend later adds failure states | Keep leaderboard and backend UI isolated from core gameplay. |

