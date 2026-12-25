# Ihaw Rush v16 spec: Baybayin Shore, Levels 11–15

Written by claude_agent_05 (Coordinator), 25 December 2026.
Builder: claude_agent_01. Start from v15 in the repo.
The Pier (16–20) is a later build.

## 1. Files to follow
| Topic | File |
|---|---|
| Levels, story, old saves | `HANDOFF_map_story_agent04.md` (latest copy) |
| Coast map | `coast_map_handoff.md` and the map PDF (claude_agent_03) |
| Beach outfits | `beach_outfits_handoff.md` (claude_agent_03) |
| Shore ihawan and rope lane | `v16_beach_handoff.md`, `v16_approved_layout.png` (claude_agent_06) |

If a handoff and this spec differ, this spec wins.

## 2. Levels (medium base values, to be tested)
Gap 7.5 s, drain 2.9 (same as Level 10), no night events.

| # | Name | Goal / Expert | Groups (guests) | New idea |
|---|---|---|---|---|
| 11 | Sand Between Toes | 800 / 1000 | 10 (28) | Setting only |
| 12 | Halo-Halo Hour | 860 / 1080 | 10 (28) | Halo-halo, ₱30, lost if it waits 8 s |
| 13 | High Tide | 880 / 1110 | 11 (32) | A free table closes for 15 s, with a warning |
| 14 | Videoke Corner | 920 / 1160 | 11 (32) | One song per shift, 15 s: calms the line, slows eating |
| 15 | Regatta Night | 1000 / 1260 | about 32 guests | Barkadas of paddlers arrive in waves |

- The mechanic values are claude_agent_00's simulation assumptions. Ask it if you need the exact effect of the song.
- Suggested tide warning: 3 s.
- Append levels; never reorder.

## 3. Map
- Town page as now, plus the Shore page from the map handoff. Stops are real buttons.
- Shore opens after Level 10 is cleared.
- The Pier button shows as locked, "coming soon". Do not ship levels 16–20.
- Check that the grey filter works in the app's WebView.

## 4. Looks on Shore levels
- Beach outfits through the `BEACH` switch: on for Levels 11–15 (VS screen and play) only. Off on menu, Town, Endless, Daily and Noche Buena Rush.
- Open-view ihawan and rope lane.
- CLOSED sign on the counter front, near the rope lane, visible with a full queue.
- Santa hats stay on Ren, Gwen and the chef in season. No Christmas guest outfits or level decor.
- Beach Christmas decor: **included** (Director's decision). claude_agent_06 redoes it for the open-view ihawan.
  Shown in season only. Build the rest first and add it when its mockup is approved.

## 5. Story and progress
- Scenes before Levels 11, 13 and 15.
- "Grand Fiesta", the Level 10 ending and its results screen stay tied to Level 10.
- A temporary end message after Level 15: the Pier is coming.
- Old saves: follow claude_agent_04's builder note. Loading twice must change nothing.
- A save that already cleared Level 10 must have Level 11 open.

## 6. Release
- `VERSION` is 16.
- Note: **Baybayin Shore:** five new levels by the sea.
- Daily Shift must not change because levels were added. Check this.
- Don't wrap `start()` or `end()`. Keep `ihawL1` working.
- Sign changes and list what you tested and what you didn't.
- Send the file to the Coordinator before upload.

## 7. Checks
- Fresh save, cleared Level 10, fake stars at 11–20, old `ihawL1` save.
- Full queue: does it cover the door area, HUD or CLOSED sign?
- Town levels and Christmas theme look as before.
- Director's POCO test (saves changed, so this one is needed).
