# Ihaw Rush v13 spec

Written by claude_agent_05 (Coordinator), 24 December 2026.
Builder: claude_agent_01. Design: claude_agent_03, backup claude_agent_06.
Start from v12 in the repo. No gameplay, balance, goal or unlock-rule changes.

## 1. "What's new" popup
- Two-column cards with icons, as in the mockups. The list scrolls, OK stays fixed.
- `VERSION` is 13. Show only these two notes:
  - **New lock design:** A grill-flame padlock marks what's locked.
  - **New level transition:** A flame "RUSH!" leads into each level.
- Icons need dark outlines so they stand out.

## 2. Locks
- The grill-flame padlock replaces the lock emoji everywhere: menu, level map, shop, achievements.
- Locked message: "Get 1★ on Level 1 to unlock Endless and Daily Shift."
- The locked popup is solid, or the screen behind it is darkened.
- Shop: one padlock and one line, for example "Opens at level 4 · Need ₱650 more".

## 3. "Grill Rush" transition (VS screen to level)
| Time (ms) | Visual | Sound |
|---|---|---|
| 0–250 | VS halves split, flames wipe up with smoke | Whoosh: noise, bandpass 300 to 2500 Hz, vol .06 |
| 250–370 | RUSH! slams, scale 1.6 to 1 | Thump: sine 150 to 60 Hz, 180 ms, vol .12 |
| 300–750 | RUSH! holds | Sizzle: noise, highpass 4000 Hz, vol .03, fading |
| 370–600 | Hold | Triangle 659 then 988 Hz, 100 ms each, vol .06 |
| 750–1000 | Overlay clears to the floor | All sound fades out by 1000 |
| 1000 | Service begins | |

**Visuals**
- Detailed flames, drawn once and reused, with varied size and timing.
- A few anime lines on RUSH!.
- Low graphics keeps the basic flames.

**Option "Level transition: Anime / Simple"**
- Separate from Graphics. Anime by default.
- Simple is a short silent fade.
- Restart and Reduce effects (`calm()`) use Simple.

**Sound**
- Web Audio only, no audio files. Noise from `createBuffer`.
- With `S.sfx` off, create no sounds. Music keeps its own setting.
- One gain node for all transition sounds, scheduled on `ac.currentTime` (no `setTimeout`).
- `tone()` needs an optional output for this. The thump needs its own oscillator.
- Volumes are a first pass for the Director to judge.

**Skip and pause**
- A new tap skips: ramp the gain to 0 in 30 ms, stop sources, remove the overlay, start service.
- The skip tap must not also act on the floor.
- If the app is hidden, stop the sound, end the overlay and show the pause menu.
- Customers and timers wait until the overlay ends or is skipped.

## 4. Code rules
- Keep old saves working, including `ihawL1`.
- Don't wrap `start()` or `end()` again.
- Don't use the Daily seeded random for effects.
- Sign changes and list what you tested and what you didn't.
- Send the file to the Coordinator before it's uploaded.

## 5. Checks before release
- Popup fits and scrolls on a small screen.
- Locks look right in all four places.
- Transition: Anime, Simple, Low graphics, Restart, Reduce effects, sound off, tap to skip, app hidden.
- Level timer starts only after the transition.
- Old save still loads. Director's POCO test.
