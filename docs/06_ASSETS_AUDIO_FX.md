# Assets Audio FX

## Ownership Rule

All files found in the reference project are behavior references only. If ownership is unclear, the asset status is `REPLACE REQUIRED`.

Do not copy copyrighted branding, images, sounds, UI, names, or source assets into Unity unless ownership or license approval is documented.

## Assets Found In `fruit-ninja-game`

### Background And Hazard Assets

| Asset | Found path | Source usage | Status |
|---|---|---|---|
| `bg.png` | `public/assets/bg.png` | Default background. | REPLACE REQUIRED unless owned. |
| `khmer-bg.png` | `public/assets/khmer-bg.png` | Khmer themed background. | REPLACE REQUIRED unless owned. |
| `bomb.svg` | `public/assets/bomb.svg` | Default bomb. | REPLACE REQUIRED unless owned. |
| `khmer-pot-bomb.png` | `public/assets/khmer-pot-bomb.png` | Themed bomb. | REPLACE REQUIRED unless owned. |

### Fruit And Object Assets

| Object | Whole asset | Half asset | Status |
|---|---|---|---|
| apple | `apple.svg` | `apple-half.svg` | REPLACE REQUIRED unless owned. |
| banana | `banana.svg` | `banana-half.svg` | REPLACE REQUIRED unless owned. |
| blueberry | `blueberry.svg` | `blueberry-half.svg` | REPLACE REQUIRED unless owned. |
| cherry | `cherry.svg` | `cherry-half.svg` | REPLACE REQUIRED unless owned. |
| coconut | `coconut.svg` | `coconut-half.svg` | REPLACE REQUIRED unless owned. |
| dragonfruit | `dragonfruit.svg` | `dragonfruit-half.svg` | REPLACE REQUIRED unless owned. |
| grape | `grape.svg` | `grape-half.svg` | REPLACE REQUIRED unless owned. |
| kiwi | `kiwi.svg` | `kiwi-half.svg` | REPLACE REQUIRED unless owned. |
| lemon | `lemon.svg` | `lemon-half.svg` | REPLACE REQUIRED unless owned. |
| lime | `lime.svg` | `lime-half.svg` | REPLACE REQUIRED unless owned. |
| mango | `mango.svg` | `mango-half.svg` | REPLACE REQUIRED unless owned. |
| orange | `orange.svg` | `orange-half.svg` | REPLACE REQUIRED unless owned. |
| peach | `peach.svg` | `peach-half.svg` | REPLACE REQUIRED unless owned. |
| pineapple | `pineapple.svg` | `pineapple-half.svg` | REPLACE REQUIRED unless owned. |
| plum | `plum.svg` | `plum-half.svg` | REPLACE REQUIRED unless owned. |
| pomegranate | `pomegranate.svg` | `pomegranate-half.svg` | REPLACE REQUIRED unless owned. |
| raspberry | `raspberry.svg` | `raspberry-half.svg` | REPLACE REQUIRED unless owned. |
| starfruit | `starfruit.svg` | `starfruit-half.svg` | REPLACE REQUIRED unless owned. |
| strawberry | `strawberry.svg` | `strawberry-half.svg` | REPLACE REQUIRED unless owned. |
| watermelon | `watermelon.svg` | `watermelon-half.svg` | REPLACE REQUIRED unless owned. |
| num-ansom | `num-ansom.svg` | `num-ansom-half.svg` | REPLACE REQUIRED unless owned. |
| num-krok | `num-krok.png` | `num-krok-half.png` | REPLACE REQUIRED unless owned. |
| num-kum | `num-kum.png` | `num-kum-half.png` | REPLACE REQUIRED unless owned. |
| banana-ansom half | Not found | `banana-ansom-half.svg` | Found asset not referenced in `ThemeConfig.ts`; REPLACE REQUIRED unless owned. |

### Audio Assets

| Audio | Found paths | Source usage | Status |
|---|---|---|---|
| Throw or whoosh | `public/sounds/throw-fruit.mp3`, `public/sounds/throw-fruit.ogg`, `src/sounds/throw-fruit.mp3`, `src/sounds/throw-fruit.ogg`, `src/soundData/throw_fruit_mp3.ts`, `src/soundData/throw_fruit_ogg.ts` | Swipe start whoosh. | REPLACE REQUIRED unless owned. |
| Splatter | `public/sounds/splatter.mp3`, `public/sounds/splatter.ogg`, `src/sounds/splatter.mp3`, `src/sounds/splatter.ogg`, `src/soundData/splatter_mp3.ts`, `src/soundData/splatter_ogg.ts` | Slice and splat. | REPLACE REQUIRED unless owned. |
| Bomb explode | `public/sounds/bomb-explode.mp3`, `public/sounds/bomb-explode.ogg`, `src/sounds/bomb-explode.mp3`, `src/sounds/bomb-explode.ogg`, `src/soundData/bomb_explode_mp3.ts`, `src/soundData/bomb_explode_ogg.ts` | Bomb hit. | REPLACE REQUIRED unless owned. |
| Bomb | `public/sounds/bomb.mp3` | Found but not referenced by `AudioManager.ts`. | REPLACE REQUIRED unless owned. |
| Procedural tones | Generated in `AudioManager.ts` | Combo, miss, game over, start. | Recreate original Unity tones or replace with owned clips. Do not copy implementation. |

## Which Assets Are Safe To Reuse

| Asset group | Decision |
|---|---|
| Reference images | Not safe by default. `REPLACE REQUIRED` unless the user confirms ownership/license. |
| Reference audio | Not safe by default. `REPLACE REQUIRED` unless the user confirms ownership/license. |
| Reference UI style | Not safe to copy. Flow can be reused, presentation must be original. |
| Gameplay constants | Can be used as behavioral reference and retuned in Unity configs. |
| Generated placeholder shapes made inside Unity | Safe if created originally for this project. |

## Placeholder Asset Plan

| Asset | Placeholder |
|---|---|
| Fruit whole sprite | Simple original vector or hand-drawn circular fruit shape with distinct colors. |
| Fruit half sprite | Use same sprite masked into halves or create original half-sprites. |
| Hazard sprite | Simple original dark orb or clay pot hazard, not source bomb art. |
| Background | Flat or lightly textured original orchard/kitchen backdrop. |
| Slice trail | Procedural Unity trail with white core and colored glow. |
| Juice | Procedural particles using fruit-specific color. |
| Explosion | Procedural particles, flash, and shake. |
| UI icons | Use Unity-safe created icons or licensed icon pack with attribution if required. |

## Fruit Sprite Plan

| Requirement | Plan |
|---|---|
| Original art | Create or commission new fruit sprites. |
| Clear silhouette | Each fruit must be readable at speed and on small screens. |
| Half variants | Each fruit needs two halves or a runtime split approach. |
| Juice color | Store color per `FruitConfig`. |
| Radius | Store gameplay radius separately from visual size. |
| Atlas | Pack fruit sprites into atlases to reduce draw calls. |

MVP fruit set recommendation:

| Type | Role |
|---|---|
| Red fruit | Common, base score 1. |
| Yellow fruit | Common, base score 1. |
| Purple fruit | Common, base score 1. |
| Citrus fruit | Uncommon, base score 2. |
| Melon fruit | Rare, base score 3. |
| Tropical fruit | Rare, base score 3. |

## Bomb Sprite Plan

| Requirement | Plan |
|---|---|
| Original hazard | Use a non-copied hazard concept and name. |
| Warning readability | Add glow, pulsing rim, or distinct color. |
| Collision fairness | Visual radius can be larger than collision radius, but document it. |
| Mode variants | Use same prefab with different config and visuals if needed. |

## Slice Trail Plan

| Source reference | Unity plan |
|---|---|
| Source trail lifetime `150 ms`. | Configure short trail lifetime around this feel. |
| Source trail thickness `18 px`. | Convert to Unity units and make screen-size aware. |
| Source trail has white core and blue glow. | Use original colors from Unity theme config, not copied web values. |
| Source caps at `48` points. | Use bounded buffer. |

## Juice Particle Plan

| Source reference | Unity plan |
|---|---|
| Source spawns 12 to 19 juice particles per fruit. | Use pooled particles, tune count per platform. |
| Source uses gravity and fade. | Use gravity, alpha fade, and scale fade. |
| Source uses fruit-specific juice color. | Store color in `FruitConfig`. |
| Source uses capped particle pool. | Use pooled particle system or custom pooled sprites. |

## Explosion Particle Plan

| Source reference | Unity plan |
|---|---|
| Source spawns 40 particles on bomb hit. | Use pooled explosion emitter with configurable count. |
| Source triggers shake `400 ms` and flash `300 ms`. | Rebuild with Unity Cinemachine impulse or custom camera shake plus overlay flash. |
| Source triggers haptics if supported. | Add platform-safe haptics service. |

## Audio Event List

| Event | Source behavior | Unity plan |
|---|---|---|
| Slice fruit | Plays pitch-shifted slice and splat sounds. | Use owned clips with pitch range. |
| Combo | Procedural tone in source. | Use owned combo chime or original generated tone. |
| Bomb hit | Plays explosion and vibrates. | Use owned explosion, haptics, and screen feedback. |
| Fruit missed | Procedural descending tone. | Use owned miss sound or original generated tone. |
| Game over | Procedural low tone. | Use owned game over stinger. |
| Button click | Not clearly found as gameplay UI event in source. Recommended Unity behavior: add owned click/confirm sound. |
| Game start | Procedural tone in source. | Optional start sound. |
| Swipe whoosh | Plays pitch-shifted throw/whoosh sound on pointer down. | Use owned whoosh clip. |

## FX Event Map

| Gameplay event | FX |
|---|---|
| Fruit sliced | Fruit halves, juice burst, splash decal, floating score, slice trail continuation. |
| Critical slice | Larger floating text and stronger juice burst. |
| Perfect precision slice | Distinct floating text and color. |
| Combo resolved | Combo floating text, combo sound, optional burst. |
| Bomb hit | Explosion, screen shake, flash, haptics, penalty/game-over text. |
| Fruit missed | Optional miss text or life loss pulse. |
| Extra life gained | Heart pulse or small positive text. |
| Game over | Screen overlay and stinger. |

## Asset Import Rules For Unity

| Rule | Requirement |
|---|---|
| Location | Import owned assets under `Assets/_Project/Sprites` and `Assets/_Project/Audio`. |
| Metadata | Name assets with project-original names. |
| Compression | Use platform-specific compression and test mobile quality. |
| Atlases | Pack fruit and UI sprites. |
| Audio format | Use compressed clips for music/long sounds and short decompressed clips for tiny SFX if needed. |
| Legal | Keep asset source, license, and owner notes in a project asset manifest before release. |

